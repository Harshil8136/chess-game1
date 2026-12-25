---
title: "Restore Tests"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-25
verified_against: [code, owner-approval]
owner: harshil
related_code: [contract/jobs.ts, contract/restore.ts, contract/actions.ts, contract/capabilities.ts, agent/src/jobs/stage.ts, agent/src/jobs/run.ts, agent/src/jobs/view.ts, host/66-jobs/files/etc/vps/jobs/restore_test.toml, host/66-jobs/files/opt/vps/jobs/restore_test, host/65-actions/files/opt/vps/bin/vps-act-job, host/65-actions/files/opt/vps/bin/vps-act-jobstop, scripts/setup/lab-key.mjs, src/ui/screens/RestoreTests.tsx, test/restore-lab.test.ts, test/agent/restore-stage.test.ts]
related_docs: [JOBS.md, ACTIONS.md, CONSOLE.md, ../security/PERMISSIONS.md, ../security/AUDIT-PIPELINE.md, ../reference/API-ROUTES.md, ../operations/HOST-MODULES.md, ../reference/HOST-LAYOUT.md, ../records/2026-10-08-restore-test-rulings.md, ../records/2026-10-08-restore-tests.md]
tags: [feature, backups, restore, jobs, containers, age]
---

# Restore Tests

> **TL;DR (non-technical):** A restore test proves that a backup can be used. The server unlocks a chosen copy in a sealed container with no internet, rebuilds and checks it, and gives a score and plain verdict. Every unlocked byte is destroyed; only a report with no customer data is kept.

## What it proves, and what it cannot

A passing Full test proves that **this copy** opens with the key on record, rebuilds into
PostgreSQL and SQLite off production, holds every table and row in its manifest, is healthy,
equals what the backup saw and matches a random sample of live production, and how long that
took.

It never restores into production or a real Supabase
project or D1 database. Never checked, and listed in every report (`NOT_COVERED` in
`lab-lib.mjs`): Storage files, Vault secrets, role passwords, other auth tables, Workers KV,
other R2 contents, Worker secrets and settings, DNS and Access, other Supabase settings.
The full rehearsal (cf-backup `docs/RESTORE.md`) still applies.

A copy may be on the server only sealed or in memory, for one test (owner's ruling).

## Who may run one

Starting needs both consoles' permissions. Code defaults; the owner can change them.

| Where | Permission | Allows | Held by default |
|---|---|---|---|
| cf-backup | `restoretests.view` | see tests, reports, settings (read only); file a finished report | Owner, Vendor support, Admin |
| cf-backup | `restoretests.run` (floor) | prepare and start: unlock with the Vault key, take the live sample | Owner, Vendor support |
| cf-backup | `restoretests.configure` (floor) | change the Restore tests settings, pin the lab key | Owner, Vendor support |
| cf-vps | `restore.test` (floor) | stage (`restore/stage`), start (`restore.start`), cancel (`restore.cancel`) | Owner, Vendor support |
| cf-vps | `host.view` | the page, live progress, reports, fit check | Owner, Vendor support, Admin |
| cf-vps | `logs.view` | a run's output | Owner, Vendor support, Admin |
| cf-vps | `jobs.run` | Stop a test (`job.stop`) | Owner, Vendor support |
| cf-vps | `jobs.manage` | Block `restore_test` or change its base limits, within the ceilings | Owner, Vendor support |

- **Floors** cannot be granted, asked for or handed on; one person can be denied them. `jobs.run` and `jobs.manage` are not floors
  ([JOBS](JOBS.md#who-may-see-run-and-change-jobs)).
- **Recent sign-in (last 10 minutes) and a typed word.** cf-vps needs the sign-in to stage and
  start (checked by Worker and agent), and the word `restore` to start. cf-backup needs the
  sign-in to prepare, unlock, change settings and pin the lab key, and the word to prepare.
  Cancelling needs neither.
- A removed permission is refused at the next stage, start, cancel, run or settings step.
- Staging also needs Server page access, a non-Viewer account and the accepted server access
  notice (else `notice_required`).
- **Limits:** cf-backup allows a set number of tests a day for the platform (its Settings); the
  server runs one `restore_test` at a time.

See [PERMISSIONS](../security/PERMISSIONS.md) and cf-backup's plan of record (13, 15).

## The whole flow

The Workers are not linked; the person's phone carries the copy between them.

1. **Check:** `restore/info` and `jobs/fit`.
2. **Prepare** (cf-backup): checks copy, permission, daily limit and resources; records the test;
   sends one notice email.
3. **Stage:** `request.json`, the encrypted files from R2 (700 KiB chunks), `keys.age`,
   `live.json`, into a stage with a random 16-hex id.
4. **Unlock** (cf-backup Worker): the Vault key opens only each file's header. With **my recovery
   kit** the phone does this; a passing kit test is also recorded as cf-backup's Restore proof.
5. **Start:** `restore.start` with `restore_test:<stage>`. `vps-act-job` refuses no stage, a
   missing stage or `request.json`, a blocked job, and a second test while one waits or runs.
6. **Run:** resources checked, busy gate ([JOBS](JOBS.md)), container.
7. **File:** the page follows `jobs/progress`, reads `jobs/report` and files it in cf-backup. If
   the phone was closed, whoever opens cf-backup's Restore tests within two days files it.

## The staged files

`/var/lib/vps/jobs-stage/restore_test/<stage>/` (mode 0700): at most 512 MiB, 2 GiB left free. A stage never started is deleted two hours after its last change, checked when a new
upload begins. At start the runner moves it into the run's `in/`, which the agent cannot write.
It holds `request.json` (required: copy, options, resources), the copy's `manifest.json`,
`SHA256SUMS` and unchanged `<file>.sql.gz.age` files (`postgres-*`, `supabase-<ref>-*`,
`d1-<name>`), `keys.age` (each file's key, sealed to the lab key) and, optionally, `live.json`
(keyed row fingerprints with change times, settings, migrations).

## Resources: three checks, then hard limits

1. **Settings in cf-backup's Restore tests**: defaults, maximums, whether people may change
   resources, allowed key sources.
2. **The server's ceilings** in the root-owned `restore_test.toml`, changed only through
   `host/66-jobs`; no setting or request passes them:

   | Resource (manifest keys) | Default | Ceiling | Floor |
   |---|---|---|---|
   | Memory (`memory`, `memory_max`) | 2G | 2560M | 1024 MiB |
   | Processor (`cpus`, `cpus_max`) | 1 core | 1.2 cores | 0.25 |
   | Work space (`workspace`, `workspace_max`) | 1G | 2G, at most memory less 512 MiB | 256 MiB |
   | Time limit (`timeout`, `timeout_max`) | 30m | 1h | 1 minute |
   | Wait limit (`max_wait`, `max_wait_max`) | 2h | 4h | 1 minute |

   `resolveRunResources` (`contract/jobs.ts`) applies them to `request.json` before the run
   waits; a choice outside fails the run before anything is unlocked.
3. **`jobs/fit`, then the busy gate.** `jobs/fit` says before Start whether the choice is valid,
   would start or wait, could ever fit, and how much staging space is free; the page refuses a
   larger copy. The gate decides at the run.

Podman enforces the choice: `--memory` equals `--memory-swap` (nothing unlocked reaches disk),
`--cpus`, and a size-capped `--tmpfs` at `/work`. The work space estimate (three times the
unlocked size plus 512 MiB) is reported beside the measured peak; a peak above it warns.

## The container

`restore_test` is `heavy` and takes input. Its image (`localhost/vps-job-restore-test:<tag>`,
PostgreSQL 17, built on the server) runs as `postgres`, never root, with no network, a read-only
root, the stage at `/in` read-only, all unlocked data in `/work` (memory) and the report in
`/out`. The checker reads the credential `job-restore_test.LAB_KEY` once and removes it from its
environment.

## What is checked: groups A to J

`lab*.mjs`. A store is one database:
`postgres` and `postgres-auth` (the live Supabase project),
`supabase-<ref>` and `-auth` (another project), `d1-<name>`. A failed **gate** makes the verdict
FAIL whatever the score, and dependent groups do not run.

| Group | Checks | Gate | Fraction of its points |
|---|---|---|---|
| **A Copy intact** | request, checksums, manifest schema; every chosen store's files listed, staged, hashes matching, none missing from R2; over 26 h old or an unknown store (not tested) warns | yes | 1 if nothing failed |
| **B Unlocks** | `keys.age` opens; every file decrypts and unzips; key fingerprint matches (warning); copy not under half the median of recent ones (warning) | yes | 1, or 0.7 if small |
| **C Rebuilds** | PostgreSQL, one database per project: Supabase roles and a bootstrap (`extensions`, `auth.*` stand-ins), schema, data with `session_replication_role = replica` in one transaction, auth users and identities. D1 into SQLite in memory | yes | not scored |
| **D Complete** | row counts equal the manifest's; unlisted table warns; auth counts, every identity has a user | yes | tables matching |
| **E Healthy** | PostgreSQL: B-tree indexes valid (`amcheck`), pages (`verify_heapam`), foreign keys, sequences past highest id, `ANALYZE`. SQLite: integrity and full-text | index, page, integrity errors | 1 less 0.1 a warning, at least 0.5 |
| **F Same as saved** | each table's content fingerprint from the backup pipeline equals the rebuilt one. No fingerprints: warning, D's result at half marks | yes, if fingerprints exist | identical / compared |
| **G Matches live** | each sampled row is `same`, `changed` (proven changed since), `new` (added after), `differs` (different though proven unchanged), `missing` (older, not in the copy) or `unknown` (nothing shows when it changed). Changed-column tables counted apart; unreadable stores skipped | only `differs` | rows less `differs`, `missing`, half of `unknown` and column-changed |
| **H Settings match** | catalog (columns to grants in `public`, `supabase_migrations`) and migration ledger against live | no | 1; 0.8 if migrations since the copy explain all; else 1 less 1/20 a difference |
| **I Works** | a no-op update, rolled back, of one row per `public` table with a primary key; `anon` sees nothing where row security has no `anon` read policy; 50 rows by key read 20 times. SQLite: rolled-back writes, timed reads | yes | passed / checked |
| **J Speed** | lab time against 15 minutes, decrypt speed, copy age against 26 h, peak against estimate | no | 0.5 lab time, 0.5 fresh copy |

A **Quick** test runs A to D, gives no score: "Quick test passed" or FAIL.

**How G knows a row is unchanged** (a writer may not stamp `updated_at`; cf-backup's
`changeTime` in `src/restore-tests/live.ts`):

- **PostgreSQL with an export boundary** (manifest `xidBefore`, taken before `pg_dump`): the
  row's `xmin` (made whole with the epoch) below it means the copy must hold the row exactly; at
  or above, it changed since.
- **Without one** (older copy, or D1): any timestamp (D1: columns typed or named as a time, not
  in the future) at or after the copy began proves a change. All older proves nothing: `unknown`.
- **A row the copy lacks** is `new` if added after the copy began, else `missing`.

### Score and verdict

`score()`: fraction times weight; an area that did not run scores nothing.

| Area | AB (lower of A, B) | D | F | E | H | I | G | J |
|---|---|---|---|---|---|---|---|---|
| Points | 10 | 15 | 20 | 15 | 15 | 10 | 10 | 5 |

| Score | Verdict |
|---|---|
| any gate failed | **FAIL** |
| 95 to 100 | Ready to restore |
| 85 to 94 | Ready, with notes |
| 70 to 84 | Usable, fix soon |
| under 70 | Not trustworthy |

With live comparison off a Full test reaches at most 75 (65 without fingerprints too). The job
run succeeds when no gate failed.

The report (`RestoreReport`, `contract/restore.ts`) never holds a value from the data;
PostgreSQL errors are reduced to SQLSTATE.

## What is kept, and what is deleted

| Kept | Where and how long |
|---|---|
| Report | cf-backup R2 `ops/restore-tests/<year>/<test id>.json`, written once; `report.json` on the server (at most 256 KiB) |
| Run record, progress, usage, `output.log` (at most 5 MiB) | server, 30 days, applied at the job's next finished run ([JOBS](JOBS.md#how-a-run-works)) |
| Who did what | cf-admin's activity log (`vps_restore_test`, `backup_restore_test`, settings changes) and the agent's journal ([AUDIT-PIPELINE](../security/AUDIT-PIPELINE.md)) |

`output.log` lines shaped like an email address or phone number are replaced and counted.

Unlocked files are deleted once the databases are rebuilt, the container and `/work` on any exit,
and the stage (`in/`) however the run ends. The runner checks that both are gone (`cleanedUp`);
otherwise the run fails with `CLEANUP FAILED` and raises `job_failed`, even after a cancel.
Failed and missed runs alert like any job. cf-backup emails its alert recipients when a filed
verdict is not Ready to restore, Ready with notes or Quick test passed.

## The lab key

This pair opens only the staged copy.

- **Made** by `node scripts/setup/lab-key.mjs` (`new`, `replace`, `check`) from the owner's
  computer over SSH, after `66-jobs install` and `image`, in the job's image with no network.
- **Private half:** encrypted credential `job-restore_test.LAB_KEY` in
  `/etc/credstore.encrypted`; it never crosses SSH and is never printed.
- **Public half:** `/etc/vps/jobs/restore_test.labkey.pub`, shown on the cf-vps page and by
  `66-jobs status`.
- **Pinned** in cf-backup's Settings (`restoretests.configure`, recent sign-in). cf-backup seals
  only to the pinned key and refuses to start while the server's differs. After `replace`, pin
  the new public half before the next test.

## In the console

Tests start only from cf-backup ([CONSOLE](CONSOLE.md)). **Cancel test** or the Jobs page's Stop
ends one as `cancelled`, never alerted, with the same cleanup.

## Testing PostgreSQL by hand

Group F on PostgreSQL and the export boundary were not yet proven on a real copy (status:
`documentation/records/2026-12-25-handoff-log.md`, private). Run these whenever the image, the
PostgreSQL version or a fingerprint recipe changes:

1. **Quick** on the newest copy holding `postgres` and `postgres-auth`, key **Vault**, default
   resources. A pass proves A to D. A FAIL at C is a lab bug (bootstrap) until shown otherwise.
2. **Full, live comparison Off.** E errors are real damage or a bootstrap gap. If **every** table
   differs at F while D passed, compare `PG_SESSION` and `pgTableFingerprintSql` (`lab-lib.mjs`)
   with cf-backup's `scripts/secondary-pipeline/fingerprint.ts`, and the PostgreSQL versions.
   At I, `anon` able to read a table is a real schema finding.
3. **Full, live comparison Small.** At G, mostly `same` and `changed` is right. Many `differs`
   and no `same` means the two row texts disagree: fix the recipe first. A few `differs` with an
   export boundary is a real finding or a boundary bug. H differences may come from the
   bootstrap.
4. **Record** result and test id in a dated record (`documentation/records/`, private).

## Updating the lab

Code is in `host/66-jobs/files/opt/vps/jobs/restore_test/`; the server runs the old image until
rebuilt. Bump the tag in `restore_test.toml` with each change, so a half-done update fails as "no
such image". From a checkout of `main` on the owner's computer (needs `bash`):

1. `bash host/push.sh`
2. On the server: `sudo bash /tmp/vps-host/66-jobs/apply.sh install`, then `... image`, then
   `... status` (also shows the lab key is still installed). Start no test between `install` and
   `image`.

**From a phone only:** the console's Terminal as `vps-admin` (floor `terminal.admin`, sign-in in
the last 10 minutes, at most 6 opens an hour per person, each alerts):

1. Save the commit's `host/66-jobs/files` diff to a file.
2. `sudo patch --dry-run -p4 -d /` with it, then apply the same way.
3. Restore the manifest's owner and mode (`root:vps-agent`, `0640`).
4. Compare each file's SHA-256 with the commit's.
5. `systemd-run --wait --pipe --collect -p Slice=vps-tools.slice podman build -t <image> /opt/vps/jobs/restore_test </dev/null`

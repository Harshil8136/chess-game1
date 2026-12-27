---
title: "@oltrem/backup: using it, a run, routes, health, the drill"
status: living
owner: vendor
last_verified: 2026-12-26
sources: [modules/backup/src/backup.ts, cloudflare.ts]
---

# @oltrem/backup: using it, a run, routes, health, the drill

> Part of [the @oltrem/backup README](../README.md).

## Using it

```ts
import { createConfig } from '@oltrem/core-config';
import { createFlows } from '@oltrem/core-jobs';
import { createBackup } from '@oltrem/backup';

const backup = createBackup<Env>({
  bindings: (env) => ({ db: env.DB, files: env.FILES, jobs: env.JOBS }),
  target: async (env) => {
    const config = await settingsFor(env); // the client's createConfig, ensured
    return {
      accountId: config.get<string>('backup.account_id'),
      databaseId: config.get<string>('backup.database_id'),
    };
  },
  // May be async: the client template reads the key the portal made from oltrem_meta.
  secrets: (env) => ({ opsToken: env.KIT_OPS_TOKEN, publicKey: env.BACKUP_PUBLIC_KEY }),
  // Where POST /key keeps the public half it makes; without it the route is not offered.
  keyStore: { put: (env, publicKey) => saveBackupKey(env, publicKey) },
  choice: backupChoice, // what a run copies when not told: the template reads the two settings
});

// The Workflow class hands every instance to the flows of the mounted modules.
const flows = createFlows({ modules: [iam.module, backup.module] });
```

Mount `backup.module` beside IAM. The tick starts due flows (`flows.startDue`), `backup.export` at
`DEFAULT_SCHEDULE` (`0 3 * * *`) unless `schedule` says otherwise. The age format needs the
`nodejs_compat` flag.

## What a run does

| Step | What happens |
|---|---|
| `choose` | The parts it was started with (`POST /runs`), else `choice(env)`, else the database |
| `claim` | A `running` row for the instance; another export under `RUNNING_MS` (30 minutes) old makes it `skipped` with `KIT-E-1603`; a replayed instance finds its row |
| `export and copy` | The export asked with `KIT_OPS_TOKEN`, polled each second up to 300 times for a signed address; the dump downloaded without the token and encrypted to `BACKUP_PUBLIC_KEY`, streamed when its length is known, else held in memory. Tried three times, within fifteen minutes each |
| `verify` | The bucket's size and MD5 must equal what the run sent, else `KIT-E-1605`; opening is the drill's job |
| `copy outside` | Only with a second copy chosen: read back and kept, still encrypted, in that storage connection, checked by size; a failure is reported (an alert) but never fails the run |
| `archived records 1`, … | Each run that copies the database: the files under `archive/`, below |
| `files start`, `files 1`, … | Only with files: from where the last run stopped (`files_after`), `FILES_PAGE` (100) files a step, at most `FILE_STEPS` (100) steps; out of steps, it records where it stopped |
| `record` | `ok` with the key, sizes before and after encryption, bookmark, recipient, the check, files copied |
| `record the failure` | `failed` with code, detail and what was copied; the error goes on to the flow runner, which reports it once |
| `clear the alerts` | After an ok database copy, `cleared(env, parts)` resolves the alerts failed runs opened (the template's: errors of `flow backup.export`, unless files are ticked and this run skipped them); a failing clear never fails the run |

While running, `step` says where it is in words and `beat` when; the page refreshes every five
seconds. A beat older than 30 minutes is closed as failed by the next run. Only a run that copied
the database counts as a copy (for `backup.fresh`, Home, Get started, the drill).

**A search index.** Cloudflare refuses a database with a virtual table (Mail's FTS5 `mail_search`)
unless asked for the SQLite tool's format. The run reads `sqlite_master` first; with one, it asks
`dump_options.compatibility: 'sqlite3_cli_only'` and marks the copy `dump: sqlite3_cli_only`, which
`oltrem backup drill` prepares before loading.

The key is the run's start, `backups/d1/2026-10-21T03-00-00Z.sql.age`, never overwritten, with the
run id, bookmark and format as metadata. No error carries the token or the signed address.

AI's own database (`AI_DB`, round 16) and email's (`MAIL_DB`, 2026-12-21) are copied in the same
run, same key and encryption, each as its own file under `backups/d1-ai/` or `backups/d1-mail/`
(own export and database id; the `ai` and `mail` options of `createBackup`), never mixed into the
main file; the drill and restore read them. One not there, or not migrated
yet (no `ai_meter` or `mail_store`), is skipped with no error, and `verified` says so.

Old rows moved to `archive/` (the room guard, the log archive) and `logs/audit/` are in no export, so each database
backup also copies those folders, whatever the choice about files, the way files are copied: as they
are, only new or changed ones, into `backups/files/`. The second copy outside does not hold them.

## The files

A file is copied as it is (already in the bucket) to `backups/files/<key>~<etag>`, so a changed file
is a new copy. Only what is not copied whole yet is copied; each read pins the etag and each copy is
checked by size and checksum (by size for a multipart upload, counted). A file changed mid-run is
left for later. Nothing under `backups/` or the data module's `data/changes/` and
`data/counts/` (`NOT_COPIED`) is
copied. File copies share the lock (35 days) and lifecycle (90 days) and take room in the same
bucket, which is why files start unticked.

## A second copy outside Cloudflare

Every copy above lives in the client's one account. With `outside` (the template passes Files'
storage connections, an S3 service of the client's own), an Owner picks one and each database copy
is kept there too (`backup.outside_store`, empty for none): the same encrypted bytes, opened only
with the Vendor's key. Files are not copied there.

## The nightly backup is an extra

`backup.nightly` starts off on a new portal, with the drill reminder (`backup.drill`). While off,
the schedule starts nothing, `backup.first` waits and `backup.fresh` is not run; a copy by hand,
the drill and restores work, and `nightly(env)` tells Home. Switched on, `backup.first` (hourly,
idle six hours) starts the first copy once settings and keys exist, as the instance
`FIRST_COPY` (`backup-first-copy`), so it never starts twice; any other refused start fails the run. Get started shows "Make the first
backup copy" (with Make it now) or, while off with no copy, "Switch on backups"; the drill step
appears once a copy exists.

## Routes

Under `/api/backup`.

| Route | Needs | What it does |
|---|---|---|
| `GET /runs` | `backup.read` | The newest sixty, or `limit` (200 at most): when, who, outcome, copy and size, parts, step, check, a failure's fix |
| `GET /runs/:id/copy` | `backup.restore.run` at the company | One night's copy, locked (`?part=ai` or `mail`: that database's); audited `backup.download` |
| `POST /runs/:id/tested` | `backup.restore.run` at the company | What Test a copy found: `{ copies: [{ part, opened, bytes, tables, rows }] }`, kept as a `drill` run, audited `backup.tested`. Not for an AI assistant |
| `GET /target` | `backup.run`, the Vendor | This portal's account and database, found with its Cloudflare key |
| `GET /status` | `backup.read` | `ready` and what is missing, nightly on and its schedule, `choice`, the run now |
| `GET /outside` | `backup.run` | With `outside`: `chosen` and the connections to pick |
| `POST /runs` | `backup.run` at the company | `{ parts }` or the ticked choice: none `KIT-E-1606`, database without its setup `KIT-E-1601` (files alone need nothing), running `KIT-E-1603`; else `202 { id }`, audited `backup.run` |
| `POST /key` | `backup.run`, a Vendor | Only while no key is set (else `KIT-E-1607`; not a Vendor `KIT-E-1608`): makes an age key pair, keeps the public half through `keyStore`, audited `backup.key`, and answers `{ publicKey, file }`, the file holding the private key, `no-store`. Never offered to an AI assistant |
| `GET /restore` | `backup.restore.run` | `last`, the last restore of the seven days; `open`, how far back one may go; with `day` and `time` (company clock) `plan`: what it would undo |
| `POST /restore` | `backup.restore.run`, a fresh sign-in | `{ day, time }` or `{ undo: true }`: every database taken back, audited `backup.restore`; a closed moment `KIT-E-1609`, not completed `KIT-E-1610`. Never offered to an AI assistant |
| `GET /time-travel` | `backup.read` | The bookmark now |

Home's card says how long ago the newest copy started and how it ended, or a quiet Off while the
nightly backup is off. `GET /report` (`backup.read`) gives Reports and the monthly
report "Backed up": copies made and failed, drills passed, days since one.

## Health

| Check (lane `backup`) | OK | Warn | Fail |
|---|---|---|---|
| `backup.fresh` | Newest copy within `FRESH_HOURS` (26) | To `STALE_HOURS` (50), no copy yet, or fresh after a failure | Past 50 hours, or no copy and the last run failed |
| `backup.drill` | The last drill passed, or none was run (said) | Never | The last failed |

`backup.fresh` carries the fix Back up now (`POST /api/backup/runs`), offered in Needs you.

Run records past `RUNS_KEPT_DAYS` (365) go to the log archive, but running ones and
the newest of each kind and outcome. Copies go after 90 days by the bucket's rule.

## Restoring the portal

An Owner or the Vendor picks a moment on the Backups page's line (seven days to the minute, a bar a
night for ninety; on a phone the card has one button and More) or types it (`restore.ts`). The first press
only says what it would undo: changes, people, those to access. The second, after a typed word:

1. reads in one batch what must survive it: `restore.rules.keep`
   (papers a client has, payments, form and survey answers, sent mail and campaigns, who
   unsubscribed, services)
   and `rules.ended` (blocked people, stopped or renewed keys, links and sign-ins, how the Vendor
   may enter; what is off or gone today comes back off; an answered deletion request opens again;
   hours billed and days to repeat stay), at most `KEEP_MAX` rows each, and the audit entries since,
   in `logs/restores/`;
2. takes each database back with Cloudflare's Time Travel, email's and AI's first, the main last;
3. puts the kept rows back, stops what was waiting to go (`rules.hold`), ends again what had ended,
   and runs SQLite's check.

A failure takes back whatever had moved: it ends whole or not at all. The bookmarks before stand in
`oltrem_meta` `last_restore` from before anything moves, so one cut off halfway has its Undo too,
for seven days. The moment is open from
seven days ago, the last migration or email's move into its own database, whichever is later.
Files are not touched. For older days: the encrypted copy, by the drill's steps.

## Testing a copy

The page asks **What happened?** (`?for=change|file|portal|test`): steps and a tool for each. **Test a copy**, its fourth case, opens the newest copies in the browser with the key file,
which never leaves it (`/ui/backup-open.js`), checks each piece and counts tables and rows.

`oltrem backup drill --key <file>`, from a signed-in wrangler, also loads them into a scratch
database, finds every table and row there and deletes it. Both record a `drill` row.

---
title: "Server Jobs"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-25
verified_against: [code]
owner: harshil
related_code: [contract/jobs.ts, contract/actions.ts, contract/capabilities.ts, agent/src/jobs, agent/src/cli/jobs.ts, host/65-actions, host/66-jobs, src/ui/screens/Jobs.tsx, src/ui/components/jobs.tsx, src/ui/jobs.ts, scripts/setup/job-secret.mjs, agent/src/jobs/stage.ts]
related_docs: [RESTORE-TESTS.md, ACTIONS.md, CONSOLE.md, ../security/PERMISSIONS.md, ../security/AUDIT-PIPELINE.md, ../operations/HOST-MODULES.md, ../reference/HOST-LAYOUT.md]
tags: [feature, jobs, queue, containers, podman, systemd]
---

# Server Jobs

> **TL;DR (non-technical):** A job is a small piece of work the server does in a sealed container, which starts, does the work, records what it found and disappears. If the server is busy, the job waits its turn, so it never slows the website down. The Jobs page shows whether each job is healthy, what is waiting and why, and every result. People with permission can run, stop, pause or block jobs and change their limits; everyone else only looks.

## Scope

Jobs run to completion and leave nothing behind. Long-running services are **apps** (`vps app`,
[CONSOLE](CONSOLE.md)), not jobs.

| Platform job | What it does |
|---|---|
| `selftest` | daily proof that the runner works ([below](#the-self-test-selftest)) |
| `restore_test` | `heavy`, takes input: proves a backup copy restores ([RESTORE-TESTS](RESTORE-TESTS.md)) |
| `code_tests` | tests code for hours every night, in its own slice at the lowest weight (CODE-TESTS.md, private) |
| `tools_canary` | weekly, light: tries new scanner releases with no keys and passes good ones to the code tests |
| `sales` | three times a day, light: prepares the owner's sales tasks and sends nothing (SALES-BOT.md, private) |

## The busy gate: the rule every job follows

The owner's rule: **when the server is busy for more than ten seconds, the job queues and goes
next in line; never overload the server.** It is `gateDecision` in `contract/jobs.ts`. A job
waits while any of these is true:

| Reading | Waits when |
|---|---|
| Processor | above `cpu_pct` (60%) in **every** one-second sample of the last `window_seconds` (10) |
| Disk | `/proc/pressure/io` `some avg10` above `io_pressure_pct` (60%) |
| Memory pressure | `/proc/pressure/memory` above `mem_pressure_pct` (10%) |
| Memory headroom | memory in use **plus this run's own limit** would pass `mem_ceiling_pct` (75%) of the total |
| Jobs running | `max_parallel` (2) already run |
| Heavy jobs | the job is `heavy` and another `heavy` one runs |
| Its place in line | another run is ahead: light jobs first, then oldest first |

It **fails safe**: a reading it cannot take, or a window not yet measured, means wait. The
numbers, with `retention_days` (30), are in `/etc/vps/jobs.conf`. An unknown key or a value
outside `CONF_LIMITS` is ignored, the default is kept and the page shows the problem. A job
waiting longer than its `max_wait` is marked **missed**, not run late, and that alerts.

## What a job is

A root-owned manifest, `/etc/vps/jobs/<name>.toml` (`parseJobManifest` in
`agent/src/jobs/manifest.ts`):

| Key | Meaning, default and bounds |
|---|---|
| `name` | lower-case letters, digits, `_` (no `-`); must match the file name |
| `description` | one line, shown on the page |
| `image` | built on the server (`localhost/…`) or from a named registry, always with a tag or digest |
| `class` | `light` (default, first in line) or `heavy` (one at a time) |
| `memory` | 16M to 20G. The container's hard limit. Jobs in `vps-jobs.slice` share its 3G; only `code_tests` has a larger slice |
| `gate_memory` | at most `memory`: what the gate counts instead, for a job whose cap is far above its use (`code_tests`: 20G cap, 8G counted) |
| `cpus` | cores, default 0.5, at most 4. The slice also caps all jobs together at 60% of the machine |
| `timeout` | 10s to 4h; then the container is stopped and the run fails |
| `max_wait` | 30s to 4h |
| `retry`, `retry_delay` | 0 to 2 extra attempts, 10s to 1h apart |
| `network` | internet access; default `false` |
| `input` | `true`: runs only with staged input, never by Run now or a timer; default `false` |
| `scratch` | disk folder at `/scratch`, 1G to 16G, none by default. Emptied before each attempt and deleted after, proven (`cleanedUp`); a run starts only with this much free plus 4 GiB |
| `pids` | 64 to 4096; default 256 |
| `workspace` | memory-only folder at `/work`, counted inside `memory`, which must leave 512M beside it |
| `memory_max`, `cpus_max`, `workspace_max`, `timeout_max`, `max_wait_max` | ceilings one run may ask for; without one the value is fixed. Each at least its base; times 1m to 4h |
| `secrets` | names of keys the Jobs page's Set key may add |
| `quiet_after` | 10m to 7d: a scheduled job with no success for this long alerts once (`job_quiet`) |
| `promotes` | another job's name; only `tools_canary` uses it (`promotes = "code_tests"`). After a successful run, `out/pins.json` is checked (`parsePins`, `contract/tool-pins.ts`) and written to `/etc/vps/jobs/<that job>.config/pins.json`. A refused file fails the run and changes nothing |

`limitProblems` in `contract/jobs.ts` bounds these everywhere. A single run takes at most
26 hours, under the unit's 27-hour backstop.

**Secrets are never in the manifest.** Each is a systemd credential `job-<name>.<ENV_NAME>`,
encrypted with the host key in `/etc/credstore.encrypted`, passed to the container by name
(`--env=NAME`), so no value reaches a command line, log or run record. Ways one gets there:

- `node scripts/setup/job-secret.mjs <job> <NAME>` (hidden prompt).
- `restore_test`'s lab key: only `scripts/setup/lab-key.mjs`
  ([RESTORE-TESTS](RESTORE-TESTS.md#the-lab-key)).
- The code tests' GitHub keys: the console's Code tests page (`tests.token`, [ACTIONS](ACTIONS.md)).
- Any key listed in a manifest's `secrets`: the Jobs page's Set key (`jobs.secret`,
  [ACTIONS](ACTIONS.md)), stored once as `jobs-shared.<NAME>` for every job that lists it,
  replacing any older per-job copy.

**Console settings** are the JSON files in `/etc/vps/jobs/<name>.config/` (root-owned,
agent-readable), passed as the variable `JOB_CONFIG` (`{ "<file>": <JSON> }`, at most 64 KiB).
Only the code tests have them.

## How a run works

1. **The unit starts**, from `vps-job-<name>.timer`, **Run now** (`job.run`), a start with input
   (`restore.start`) or an operator. The run records `trigger`: `console`, `timer` (fired in the
   last two minutes) or `server`. A timer start of a paused job ends with one `SKIPPED (paused)`
   line. A start while the job already waits or runs merges into that run.
2. **It takes a place in line** (`agent/src/jobs/run.ts`, as root) under
   `/var/lib/vps/jobs/queue`, changed only under a `mkdir` lock. An entry whose process is gone
   is dropped.
3. **It waits on the gate**, sampling each second and recording why it waits.
4. **The container runs** in the unit's cgroup (`podman --cgroups=split`, `Delegate=yes`), so
   stopping the unit stops it. Hardening: own user namespace (`--userns=auto`), read-only root,
   no capabilities, `no-new-privileges`, process limit, memory and processor caps (no swap), no
   network unless asked, one writable folder `out/`, plus `/in` (read-only) and `/work` for a job
   with input.
5. **The job reports** in `/out/result.json`: `{ ok, summary, steps: [{ name, ok, detail }] }`.
   It succeeds only if the container exits 0 **and** the report says `ok` with at least one step,
   all passed (`parseReport`). No report means failed.
6. **The result is kept and alerted.** `record.json` (limits, image, secret names),
   `output.log` (up to 5 MiB) and `out/`; one line in the day's `runs.jsonl`. At the job's next
   finished run, run folders older than `retention_days` keep only `record.json` and
   `digest.json` (the code tests' summary), and day folders older than 90 days (or
   `retention_days` if longer) are deleted.

A run ends `succeeded`, `failed`, `missed` or `cancelled`. **Cancelled** means a person stopped
it (the mark `/run/vps-jobs/cancel-<name>`, ignored once two minutes old): never alerted or
retried. A stop nobody asked for (reboot, unit killed) is `failed` and alerts.

**Live progress.** `@@step {…}` lines feed `progress.json` (`parseProgressLine`, at most 150
steps); `usage.json` holds resource readings every 10 s (at most 240, older ones thinned). A
valid `/out/report.json` of at most 256 KiB is kept for `jobs/report`; `result.json` still
decides.

## Jobs with input

Today only `restore_test`: [RESTORE-TESTS](RESTORE-TESTS.md) owns staging, the start refusals,
resources, personal-data lines and cancel. The runner moves the stage out of the agent's reach
and uses that run's own limits. However the run ends, the stage and container are deleted and
checked (`cleanedUp`); a failed check fails the run with `CLEANUP FAILED`, which alerts.

## Where a run is kept

`/var/lib/vps/jobs` (`root:vps-agent`, mode 2750: the agent reads, never writes) holds `queue/`,
`control/<job>.json` (paused) and `runs/<job>/<YYYY-MM-DD>/`: `runs.jsonl` and a folder per run.
Staged input waits in `/var/lib/vps/jobs-stage/`. Console limits are
`/etc/vps/jobs/overrides/<job>.toml`; a console schedule is
`/etc/systemd/system/vps-job-<job>.timer.d/50-console.conf`.

## Controls

Every control is an action with a signed ticket ([ACTIONS](ACTIONS.md)). On the server
`vps job <verb>` runs as root and checks the job, its state and the bounds again. Run now uses
`vps-act-job@`, Cancel test `vps-act-jobstop@`; the rest share `vps-act-jobctl@<verb>:<target>`,
one at a time under one lock.

| Control | Shown when | Needs | On the server (journal line) |
|---|---|---|---|
| Run now | nothing waits or runs, not blocked, no input | `jobs.run` | unit starts and waits its turn (`QUEUED`) |
| Stop | a run waits or runs | `jobs.run` | cancel mark, unit stops, 10 s for the container (`CANCELLED`) |
| Restart | a run waits or runs, no input | `jobs.run` | Stop then Run now |
| Pause | it has a schedule | `jobs.run` | control file says paused; timer disabled and stopped (`PAUSED`) |
| Resume | paused | `jobs.run` | control file removed; timer on again, not while blocked (`RESUMED`) |
| Block | not blocked | `jobs.manage`, job name typed | cancel mark, `systemctl mask --now` on the run unit, timer off (`BLOCKED`) |
| Unblock | blocked | `jobs.manage` | unmask; timer starts unless paused (`UNBLOCKED`) |
| Change limits | manifest parses | `jobs.manage` | override written after the merged manifest is checked; used from the next run; Reset removes it (`LIMITS`) |
| Change schedule | it has a schedule | `jobs.manage` | `systemd-analyze calendar` check, drop-in written, timer restarted; Reset restores the repository's (`SCHEDULE`) |

- **Pause stops the schedule only**: a run in flight finishes and Run now works. **Block stops
  everything**, across re-installs and reboots. Applying `66-jobs` again undoes neither.
- The console never edits the repository's manifest. An override that no longer fits is
  ignored, named on the job's card, and the repository's values apply.
- **Schedules are patterns, never free text, at least 5 minutes apart**: every 5, 10, 15, 20 or
  30 minutes; hourly at a minute; every 2, 3, 4, 6, 8 or 12 hours at a minute; daily or weekly at
  a time (UTC).

Standings: **scheduled**, **Run now only** (no timer), **paused**, **blocked**, **schedule off**
(timer stopped with no pause or block: `66-jobs enable`, or Pause then Resume), and **waiting for
setup** (off until set up, healthy, never quiet; the code tests before their first GitHub key).

## Who may see, run and change jobs

Code defaults; the owner can change a role's list or one person's
([PERMISSIONS](../security/PERMISSIONS.md)).

| To | Capability | Held by default |
|---|---|---|
| Open the Jobs page: jobs, line, busy rule, history, steps, progress, report | `host.view` | Owner, Vendor support, Admin |
| Read a run's output | `logs.view` | Owner, Vendor support, Admin |
| Run now, Stop, Restart, Pause, Resume | `jobs.run` | Owner, Vendor support |
| Block, Unblock, Change limits, Change schedule | `jobs.manage` | Owner, Vendor support |

- `jobs.run` and `jobs.manage` are **not floors**: they can be granted, asked for for a while or
  handed down.
- No job control needs a recent sign-in.
- Every control reads the stored access policy fresh, so a removed capability is refused on the
  next press; page reading stops within 30 seconds.
- cf-admin's gateway requires page access to the Server page and the accepted server access
  notice (for any change), and refuses every change from a read-only account (Viewer).
- The Worker, the agent and the root unit each check again ([ACTIONS](ACTIONS.md#enforcement-chain)).
- Restore tests also use the floor `restore.test`
  ([RESTORE-TESTS](RESTORE-TESTS.md#who-may-run-one)).

## In the console

The Jobs page is described in [CONSOLE](CONSOLE.md). A run record never holds who started it:
that is in cf-admin's activity log (`vps_job_run`, `vps_job_control`, `vps_job_manage`) and the
journal.

## Alerts

Runner lines carry `SyslogIdentifier=vps-jobrun`; quiet lines come from `vps-agent`. Vector
classes them as `probe` ([AUDIT-PIPELINE](../security/AUDIT-PIPELINE.md)).

| Line | Alert (keyed `job:<name>`) | Sentry level |
|---|---|---|
| `job <name> FAILED run <id>: …` | `job_failed` | error |
| `job <name> MISSED run <id>: …` | `job_missed` | warning |
| `job <name> QUIET: …` | `job_quiet` | warning |

A retried attempt logs `RETRY`; only the end of a run alerts. All other lines are recorded only.

**Quiet jobs.** Every 5 minutes the agent flags a scheduled job whose schedule is off though
nobody paused or blocked it, or with no success for `quiet_after` (counted from the last success
or the switch-on): one `QUIET` line, and one "no longer quiet" line on recovery. Paused, blocked, Run-now-only and waiting-for-setup jobs are never quiet.

## The self-test: `selftest`

Daily 04:30 UTC (up to 5 minutes later), `light`, no network or secret, `quiet_after = "50h"`.
Works 20 seconds (long enough to press Stop) and reports one step. `66-jobs test` and the phone test use it to prove every control without
touching a real job.

## Adding a job

1. Write `host/66-jobs/files/etc/vps/jobs/<name>.toml` and, for an image built here,
   `host/66-jobs/files/opt/vps/jobs/<name>/Containerfile` beside its script.
2. Add `host/66-jobs/files/etc/systemd/system/vps-job-<name>.timer` with
   `Unit=vps-job@<name>.service` (no timer: Run now only).
3. Write `/out/result.json` with a step per check; exit non-zero on any failure.
4. `bash host/push.sh`, then `install`, `image`, each job's secrets, `enable`
   ([HOST-MODULES](../operations/HOST-MODULES.md)). `test/host-units.test.ts` checks the files.

To retire one, add it to `RETIRED` in `host/66-jobs/apply.sh`: `66-jobs retire` removes it and
keeps its run records (as for `astro_heartbeat`).

## Operations

- **Controls without the console:** `sudo vps job` lists them and the schedule patterns;
  `sudo vps job list`, `sudo vps job run|stop|restart|pause|resume|block|unblock <name>`,
  `sudo vps job limits <name>:<memory>:<cpus>:<timeout>:<max_wait>:<retry>` (or `<name>:reset`),
  `sudo vps job schedule <name>:<pattern>` (or `<name>:repo`).
- **Nothing runs:** `systemctl list-timers 'vps-job-*'` and
  `sudo bash /tmp/vps-host/66-jobs/apply.sh status`. A paused or blocked job is so on purpose.
- **A run waits long:** read `WAITING` in the journal; find the load before raising limits.
- **`66-jobs test` skips a job with input:** test it from its page.
- **Gate numbers:** edit `jobs.conf` in `host/66-jobs` and apply the module, not by hand.

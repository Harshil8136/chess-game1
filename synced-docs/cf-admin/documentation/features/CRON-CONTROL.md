---

title: "Cron Control Plane"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-04
verified_against: [code, infra]
owner: harshil
related_code: [src/lib/jobs/dispatch.ts, src/workers/job-runner.ts, src/lib/jobs/control.ts, src/lib/jobs/job-log.ts, src/lib/jobs/tiers.ts, src/lib/jobs/registry.ts, src/lib/jobs/runJob.ts, src/lib/jobs/read-model.ts, src/lib/jobs/cron-expr.ts, src/lib/jobs/schedule.ts, src/lib/jobs/check.ts, src/lib/jobs/health.ts, src/lib/jobs/history.ts, src/lib/dal/CronControlRepository.ts, src/workers/scheduled-usage-probe.ts, src/lib/auth/surface-guards.ts, src/lib/auth/guard.ts, src/pages/api/cron/index.ts, src/pages/api/cron/state.ts, src/pages/api/cron/config.ts, src/pages/api/cron/sync.ts, src/pages/api/cron/jobs/[id]/check.ts, src/pages/api/cron/jobs/[id]/history.ts, src/pages/api/cron/jobs/[id]/stream.ts, src/components/admin/cron/CronDashboard.tsx, src/components/admin/cron/Overview.tsx, src/components/admin/cron/JobRow.tsx, src/components/admin/cron/JobDrawer.tsx, src/components/admin/cron/JobHistory.tsx, src/components/admin/cron/ManageForm.tsx, src/components/admin/cron/RunPrecheck.tsx, src/components/admin/cron/AccessSummary.tsx, src/components/admin/cron/JobFilter.tsx, src/components/admin/cron/RunConsole.tsx, src/components/admin/cron/status.ts, src/components/admin/cron/run-log.ts, src/components/admin/cron/DrawerOverview.tsx, src/components/admin/cron/DrawerHow.tsx, src/components/admin/cron/RunTrace.tsx, src/components/admin/cron/CheckResult.tsx, src/lib/jobs/run-steps.ts, src/lib/jobs/telemetry.ts, src/pages/dashboard/cron/index.astro, migrations/0056_cron_action_roles.sql, src/workers/scheduled-backup-tick.ts, src/workers/scheduled-heartbeat-watchdog.ts, src/workers/scheduled-email-api-sweep.ts, src/workers/scheduled-access-summary.ts, src/workers/scheduled-health-checks.ts, src/workers/scheduled-log-scan.ts, src/workers/scheduled-bot-flags.ts, src/workers/scheduled-bot-weekly.ts, src/workers/scheduled-lab-update.ts, src/workers/scheduled-account-watch.ts, src/lib/blog/publish-scheduled.ts]
related_docs: [../records/reports/2026-11-19-scheduled-jobs-details-and-run-log.md, ../records/reports/2026-10-09-scheduled-jobs-page-rebuild.md, ../operations/OPERATIONS.md, ../operations/incidents/2026-09-26-cron-exceeded-cpu.md, ../architecture/PERMISSIONS-SYSTEM.md, ../MAINTENANCE.md, ../specs/2026-09-16-cron-control-plane-design.md, ../specs/2026-09-20-cron-control-improvement-plan.md, ../records/reports/2026-10-04-resource-usage-optimisation.md, ../records/reports/2026-10-07-heartbeat-watchdog.md]
tags: [cron, jobs, control-plane, plac, operations]
---

# Cron Control Plane

> **TL;DR (non-technical):** The portal runs a set of background jobs on a timer.
> This page is where you stop one, slow one down, check whether it has work
> without running it, run one by hand to see what it does, and see how each has
> done hour by hour. It also stands non-essential jobs down by itself if the free
> database allowance ever comes under pressure, and puts them back when it
> passes. Since 2026-10-09 everything it says about a job (its name, what it
> does, when it next runs) is read from the code that is deployed, so a new or
> changed job shows correctly on the deploy that brings it.

**Where:** `/dashboard/cron`, titled **Scheduled Jobs**. It appears in the sidebar for
anyone who can open it.

This document owns the job list, the tiers and the permission matrix.
[`../operations/OPERATIONS.md`](../operations/OPERATIONS.md) links here rather than
restating them — one fact, one home.

## 1. What can be controlled

| Control | What it does | Permission |
|---|---|---|
| **Check** | Asks, without running anything, what would happen if the job ran now, and answers step by step in the order the dispatcher takes them: **Schedule** (its next run), **Switches** (paused, halted, throttled, asleep or held for the database), **Its own check** (whether its check finds work, or, for a job with no check, the registry's sentence on how it finds work inside its run, `about.decides`), **Lock**, and **Settings** (how many stored settings it reads, and how many are not stored so a default applies). `GET /api/cron/jobs/[id]/check`. It only reads (the control document, the job's settings, its own check, its lock row) and writes nothing, not even an audit row. *Added 2026-10-09; steps, the job's own sentence and the settings line 2026-11-19.* | *page access only* |
| **Activity** | The job's last seven days, day by day, and its newest runs one by one, with the one-line error of a failed run (scheduled or by hand, kept in Analytics Engine `blob4` since 2026-11-19). `GET /api/cron/jobs/[id]/history`: two Analytics Engine statements, fetched only when the tab is opened. *Added 2026-10-09 as History.* | *page access only* |
| **Manage** (pause, resume, throttle) | The Settings tab of a job's details, with one **Save**. The throttle runs a job at most every N minutes: presets from "every time" (the reset) to 24 hours, or a typed number of minutes from 1 to 1,440. A pause needs a reason (quick reasons offered) and ends after 1 hour, 4 hours, 1 day, 1 week, at a picked date up to 30 days ahead, or never; a paused job can keep its end or be given a new one. The panel lists what Save will change, and pausing an essential job asks for confirmation first. The route refuses a throttle outside 0 to 1,440 and a pause end outside 1 minute to 30 days. *Typed throttle, dates, change list and confirmation 2026-11-19.* | `#pause` |
| **Run on the next tick** | For a job asleep because its last run said nothing is due yet: clears that sleep so the next tick runs it under its usual rules. `POST /api/cron/state` with `action: "wake"` (`CronControlRepository` `wakeJob`); it bumps `clockRev`, not `rev`, so an open page stays valid. *Added 2026-11-19.* | `#trigger` |
| **Run** | Opens the run console, which checks the job first (the same read-only Check, with the job's own sentence) and lists what the job touches. **Start run** executes and streams a log of the run: each step the dispatcher takes (its check, its lock, the work starting and ending), every D1 statement (its shape, never its values), every line the job logs, every call it makes to `ASTRO_SERVICE`, `BACKUP`, `VPS` or `EMAIL_CONSOLE` (path and status, never the query or body), and, when the work throws, the error with up to three causes and eight stack lines, scrubbed of emails, query strings and token-shaped values. Each line carries its time since the start; the log filters to steps, database or problems, and copies as plain text. It takes an optional reason, and bypasses the control document but not the job's own gate. *Steps, errors, timing, filters and Copy 2026-11-19 (`src/lib/jobs/run-steps.ts`).* | `#trigger` |
| **Measure now** | Forces a live probe of Cloudflare's D1 analytics instead of waiting for the hourly one. Refused within 60 s of the last reading. Called **Sync telemetry** until 2026-10-09. | `#trigger` |
| **Refresh** and **Live** | Refresh re-reads this page's own data: one D1 row and one Analytics Engine query, side by side (a second query only if the first is refused, §7); it probes nothing. Until 2026-10-09 it read a second D1 row, the job catalog. Live, on by default since 2026-10-09 and remembered per browser, does the same once just after each tick, only while the tab is in view and not while a run is being watched: about 12 times an hour. | *page access only* |
| **Limits and halt**: thresholds | The D1 usage figures above which deferrable jobs stand down. | `#configure` |
| **Limits and halt**: halt | Stops every job, essential ones included. Requires a reason, may be given an expiry, and since 2026-11-19 asks for confirmation with HALT typed. | `#configure` |

> **The throttle is a first-class control as of 2026-09-20.** Each row has a
> **Throttle** button behind `#pause`, and `POST /api/cron/state` accepts an
> interval-only body — no `state` means "leave the switch where it is", so
> throttling a paused job does not require the browser to restate a pause reason
> it did not author. An interval-only change audits as `config_change`, never as
> `cron_pause`: "who stopped this job" has to stay answerable from the action
> alone. *Updated 2026-10-04:* this said only `cron-usage-probe` carried one.
> The live document (read-only D1 query, rev 459) now throttles seven jobs: 15
> minutes for `cf-access-audit-poll`, `booking-email-retry`,
> `booking-outbox-poke` and `blog-scheduled-publish`; 60 minutes for
> `cf-access-reconcile`, `cron-usage-probe` and `storage-notifications`. Each
> carries its reason in the document.
>
> *Two things about it were wrong before that.* There was no UI at all
> (*corrected 2026-09-19*), and the route rebuilt each control entry from the
> request body while carrying over only `lastRunAt` — so one pause and resume
> through the page silently dropped any interval set through the API or the seed
> script. It merges into the stored entry now, pinned by `test/cron-api.test.ts`.
> *Fixed 2026-09-20.*

> **Sync telemetry costs a Cloudflare call, and is now floored and audited.**
> The header button calls `POST /api/cron/sync`, which runs the usage probe with
> `force=true` — one Cloudflare GraphQL call plus a control-row read and a
> compare-and-swap write. Added by `a9dd974` (2026-09-17). *Added 2026-09-19.*
>
> *Corrected and fixed 2026-09-20.* As shipped it had no rate limit, wrote no
> audit row, stamped `updated_by: cron-usage-probe-manual` rather than the
> actor, and rendered its button for everyone while the route required
> `#trigger` — so a canonical Admin met "Sync failed (403)", with no plain
> refresh left because `a9dd974` had replaced it. Today the button is gated on
> `#trigger` with a permission-free **Refresh** beside it; a second forced probe
> within 60 s of the last reading is refused and the page says so rather than
> calling Cloudflare again; the write records the actor's email; and a probe
> that actually happens writes a `cron_sync` audit row. A throttled click
> writes nothing and is deliberately not audited. This note also claimed the
> defect was "logged for triage in `MAINTENANCE.md`" — no such row was ever
> written, and
> [`../specs/2026-09-20-cron-control-improvement-plan.md`](../specs/2026-09-20-cron-control-improvement-plan.md)
> is the triage record.

## 2. Permissions

Four `admin_pages` rows (migrations `0054` and `0055`). Stored role values are
shown, because the database still holds the pre-rename vocabulary.

| Path | Stored role | vendor_support | owner | admin | manager | staff |
|---|---|---|---|---|---|---|
| `/dashboard/cron` | `super_admin` | bypass | bypass | **allow** | deny | deny |
| `/dashboard/cron#pause` | `owner` | bypass | bypass | deny | deny | deny |
| `/dashboard/cron#trigger` | `owner` | bypass | bypass | deny | deny | deny |
| `/dashboard/cron#configure` | `owner` | bypass | bypass | deny | deny | deny |

> **`#trigger` and `#configure` moved from `dev` to `owner` in migration
> `0056` (2026-09-20), and no role's access changed.** Gate D in
> The page gates (`src/lib/access-center/page-gates.ts`) refuse a grant when
> `ROLE_LEVEL[actor] > ROLE_LEVEL[page.required_role]`. `dev` normalises to
> `vendor_support`, level 0, and the owner is level 1 — so while those rows
> stored `dev`, `1 > 0` refused **every grant the owner attempted**, and only
> vendor support could delegate either action. The baseline comparison
> `userLevel <= requiredLevel` denies an admin (level 2) against both values
> alike, so the change grants nobody anything; it only lets the owner delegate,
> which is what the next paragraph has always claimed.

Three things about this are easy to get wrong and are worth stating plainly.

**The owner cannot be restricted here.** `requirePageAccess()` returns
immediately for `vendor_support` and `owner`, so these baselines bind admin and
below. That is ADR-0002 answer 2 — a self-inflicted lockout of the customer's top
tier is judged the worse failure — not a gap.

**Any tier below owner can be granted one action without the others.** An
individual admin can be given `#pause` through `admin_page_overrides` while still
being refused `#trigger`. Deny always beats grant. This is what makes the model
multi-level rather than a fixed ladder. *True of `#pause` since it shipped and of
all three since migration `0056` — see the note above.*

**A missing registry row now refuses the action instead of opening it.**
`resolveAccess` answers `unknown` for a key `admin_pages` does not define, and
`requirePageAccess` refuses an explicit deny only, so a fragment whose row is
absent or `is_active = 0` used to permit every role that could open the page —
the state migration `0054` actually shipped. `denyCron` goes through
`placRequireGrant` (`src/lib/auth/guard.ts`), which requires an explicit
**allow** on the action key, and the page's capability flags resolve the same
way. The four rows are asserted in `test/migrations-replay.test.ts`, so losing
one is a failing build rather than a silent opening. *Added 2026-09-20.*

**A deny on the page does not automatically deny the actions.** Ancestor matching
in `resolveAccess` is `startsWith(key + '/')`, and `#pause` supplies no `/`. Every
cron API route therefore checks the page key *and* its action key, through
`src/lib/auth/surface-guards.ts`. Gap **D-5** in
`../MAINTENANCE.md` (private) is this same mistake made once already
elsewhere — in the sessions routes, three of whose four sub-permissions were fixed
alongside this doc and now share that module (`#export` has no server route and is
left unmapped). *Corrected 2026-09-19: this said "D-4 in PERMISSIONS-SYSTEM.md";
D-4 is the separate "two page keys for one route family" gap, and both live in
MAINTENANCE.md.*

Every mutation writes a Ghost Audit row naming the actor:

| Action | Written by | Carries |
|---|---|---|
| `cron_pause` / `cron_resume` | `POST /api/cron/state` with a `state` | the reason (required on a pause) and the expiry |
| `config_change` | `POST /api/cron/config`, and `POST /api/cron/state` for a throttle-only change | the mode, the halt expiry and the thresholds, or the new interval |
| `cron_trigger` | `POST /api/cron/jobs/:id/stream` | an optional free-text reason, since 2026-09-20 |
| `cron_wake` | `POST /api/cron/state` with `action: "wake"` (2026-11-19) | what the wake did: `woken` or `no-document` |
| `cron_sync` | `POST /api/cron/sync`, only when a probe actually happened | the previous and new `checkedAt` |

*Corrected 2026-09-19, and again 2026-09-20.* Two gaps named here are closed:
`cron_trigger` had no reason field (the run dialog now asks, and does not
require — a mandatory field on an urgent action is a field that gets filled with
"x"), and `POST /api/cron/sync` wrote **no audit row at all** while mutating the
control document. A click that the 60-second floor refuses changes nothing and is
deliberately not audited.

One gap remains, and it is historical: the two jobs paused in production were
switched off by `scripts/seed_cron_control.mjs`, so **no `cron_pause` row exists
for either of them** and the audit table cannot say who stopped `gsc-sync`. The
script now stamps `--actor=` onto the settings row, which is the provenance it
was missing. It deliberately does not write an audit row: `admin_audit_log`
requires `user_id`, `user_email` and `user_role` NOT NULL, a script has no
session to resolve them from, and a fabricated actor in the audit trail is worse
than a gap in it.

## 3. Tiers

There are **22 registered jobs** (`src/lib/jobs/registry.ts`): 20 on the
`*/5 * * * *` tick and 2 more on the Sunday `0 2 * * SUN` tick (`asset-cleanup`
and `staff-storage-reconcile`, both dispatched through the same `dispatchCronJobs`,
each due job in its own invocation — §5). `redis-ttl-hygiene`, the third Sunday
job, was removed on 2026-10-04 when cf-admin stopped using Upstash
([`../operations/OPERATIONS.md`](../operations/OPERATIONS.md) §3.6).
`heartbeat-watchdog`, the eleventh five-minute job, was added on 2026-10-07 (§3a);
`email-api-sweep`, the twelfth, on 2026-10-10 (§3b); `access-change-summary`, the
thirteenth, on 2026-10-15 (§3c); `audit-seal`, the fourteenth, on 2026-10-16 (§3d);
`health-checks`, the fifteenth, on 2026-10-17 (§3e); `log-scan`, the sixteenth, on
2026-10-24 (§3f); `bot-flags`, the seventeenth, on 2026-11-06 (§3g); `bot-weekly`, the
eighteenth, the same day (§3h); `lab-update`, the nineteenth, on 2026-11-07 (§3i);
`account-watch`, the twentieth, on 2026-12-04 (§3j).

Tiers live in **code** (`src/lib/jobs/tiers.ts`), not in the control document, so
a corrupt or hand-edited row cannot mark a security job as sheddable.

| Tier | Jobs | Automatic shedding |
|---|---|---|
| `essential` | `cf-access-audit-poll`, `cf-access-reconcile`, `booking-email-retry`, `booking-outbox-poke`, `cron-usage-probe`, `backup-tick`, `heartbeat-watchdog`, `email-api-sweep`, `health-checks`, `bot-flags`, `account-watch` | never |
| `deferrable` | `storage-notifications`, `access-change-summary`, `audit-seal`, `log-scan`, `bot-weekly`, `lab-update`, `blog-scheduled-publish`, `asset-cleanup`, `staff-storage-reconcile` | yes |
| `idle` | `gsc-sync`, `pagespeed-sync` | yes |

> **A missing tier is not a compile error.** `JobDefinition.id` is typed `string`,
> so `JobId` widens to `string` and `Record<JobId, JobTier>` demands nothing. A job
> added to the registry without a `JOB_TIERS` entry compiles, and its tier reads
> `undefined` at runtime. Keeping the two lists in step is a review duty, not a
> guarantee the type system makes. *Corrected 2026-09-19.*

The two Cloudflare Access jobs are security controls; the two booking jobs are
the customer money path, and a traffic surge is exactly when bookings are most
likely to be happening. `cron-usage-probe` is essential for a mechanical reason:
if shedding could stop the probe, the usage reading would go stale, staleness
would lift the shed, the probe would run, and shedding would re-engage.

`backup-tick` (added 2026-09-23, chunk CB-2) is essential for a different
reason: it costs this Worker no D1 rows, so shedding it relieves nothing, and a
shed tick silently skips a scheduled backup and holds back failure alerts. It
is also the one job whose work happens in another Worker — see
[`BACKUP-CONSOLE.md`](BACKUP-CONSOLE.md).

`heartbeat-watchdog` (added 2026-10-07) is essential for the same kind of
reason: its idle cost here is the two settings rows its gate reads, so shedding
it relieves nothing, and it only ever works when the usual heartbeat runners
have already failed — a shed watchdog then means a stranded booking or a broken
consent write path goes unnoticed. §3a describes it.

`email-api-sweep` (added 2026-10-10) is essential like `backup-tick`: it costs
this Worker no D1 rows, so shedding it relieves nothing, and a shed tick leaves a
message the email API accepted waiting in its database. §3b describes it.

`access-change-summary` (added 2026-10-15) is deferrable: a summary that arrives
an hour late says everything it would have said, every change it lists is already
in the activity log, and a shed run is caught up by the next one. §3c describes it.

`audit-seal` (added 2026-10-16) is deferrable: a day sealed an hour late gets the
same seal, since nothing writes to a day that has ended, and a shed run is caught up
by the next one, which seals every day it missed. §3d describes it.

`health-checks` (added 2026-10-17) is essential because it is the watcher: under D1
pressure is exactly when a failing database or website should still be found and
reported, and its usual run reads and writes one row, so shedding it would relieve
little. §3e describes it.

`account-watch` (added 2026-12-04) is essential because it is a watcher too: a stolen
Cloudflare login is most likely to be used when something else is already going wrong, and
its run is one question to Cloudflare and one row written every 15 minutes, so shedding it
would relieve almost nothing. §3j describes it.

**A human pause can stop anything, including an essential job.** That is a
deliberate, audited act. Automatic shedding is not, so it never touches them.

## 3a. The heartbeat job (2026-10-07; the one runner since 2026-11-29)

**Why it exists.** cf-astro has an hourly consent & booking heartbeat: one call,
`GET /api/health/?probe=heartbeat`, proves the consent write path with a
rolled-back insert and audits the consent and booking outboxes, and the runner
then drains both replay outboxes. It ran on GitHub Actions, whose hourly
schedule skipped most runs, then (2026-10-08 to 2026-11-29) on the VPS job
platform (cf-vps `astro_heartbeat`), with this job as the fallback. Since
2026-11-29 `heartbeat-watchdog` ("Booking and consent check") is the **one
runner**: it runs the heartbeat every hour on the portal's own Cloudflare Cron
Trigger, like every other job here, and the server job and cf-astro's GitHub
workflow are gone
(change record (private)).
The id is kept so its history and settings carry over. It rides the five-minute
tick because every account cron slot is taken, and it adds no trigger, variable,
table or secret.

**How it knows.** cf-astro records every heartbeat run, whoever asked for it, in
the `admin_portal_settings` row `heartbeat-last-run` (global, JSON
`{ at, runner, verdict }`, `updated_by` `cf-astro:heartbeat`; the runner is
`cf-admin` or `manual`, and older records may still say `vps` or `github`). The
job's gate (`heartbeatDue`, `src/workers/scheduled-heartbeat-watchdog.ts`) runs
it when that row is missing, unreadable, more than a minute in the future, or an
interval old, less the same minute of slack every Cron Control gate allows
(§4a). A run by hand resets the clock, so it is not repeated straight after.
Both rows are the job's gate keys, so the decision costs the one small
gate-key query the job's invocation already makes (§5) and nothing else.

**Its setting.** `heartbeat-watchdog-stale-minutes` (global) is the interval:
default **60** (hourly; 70 before 2026-11-29, when it was a fallback's
threshold), clamped to **30..1440**; a value that is not a number reads as 60.
System health calls the heartbeat late ten minutes after a run was due
(`HEARTBEAT_LATE_GRACE_MINUTES`). Like the other gate bounds it is a code
default, not a stored row, so changing it is an `INSERT`, not an `UPDATE`
([`../operations/OPERATIONS.md`](../operations/OPERATIONS.md) §1, the idle-tick
gates). It has no screen, like the other job bounds.

**What it does when it runs**, in the GitHub workflow's order, through the
`ASTRO_SERVICE` binding (or `PUBLIC_ASTRO_URL` where the binding is absent) with
the shared `REVALIDATION_SECRET` (`HEALTH_CHECK_SECRET` as fallback), exactly as
`booking-outbox-poke` calls cf-astro:

1. `GET /api/health/?probe=heartbeat&runner=cf-admin`. An answer other than 200
   or 207, one without a `heartbeat` object, or no answer at all is a failed run;
2. `POST /api/consent/replay/` and `POST /api/booking/replay/` with
   `{"limit":200}`, **even when step 1 failed** — stranded records are exactly
   when a drain matters.

**What it reports**, through `reportOnceCooled` (every occurrence reaches
Workers Observability; Sentry is cooled per key):

| Signal | Cooldown key | Cooldown | When |
|---|---|---|---|
| A human is needed | `heartbeat-watchdog:failure` | 1 hour | a `fail` verdict (with the heartbeat's own error text), a failed run, a failed drain, or a drain reporting `permanent` or `exhausted` records |

A clean run reports nothing (until 2026-11-29 every run was also a "the fallback
ran" warning, `heartbeat-watchdog:fallback`, cooled 6 hours). A `warn` verdict is
logged, not reported, as the workflow treated its warnings.
The handler never throws: a failure is logged and reported, and the job still
counts as `ran`.

**It sleeps after a run.** The handler reports the interval from its start as
its next due time, which the dispatcher caps at an hour (§4a). While cf-astro
records each run that changes nothing, because the gate holds for the threshold
anyway. It matters when a run is *not* recorded — a cf-astro without the
heartbeat mode, a failed write, an outage — which would otherwise run the
heartbeat, and its audit queries in cf-astro, on every five-minute tick. So the
job runs at most hourly, like the workflow it replaces.

**Release order.** cf-astro's heartbeat mode must be live first: against a
cf-astro without it, every run is a failed run (no `heartbeat` object) and is
reported hourly.

## 3b. The email API safety net (2026-10-10)

The email API (cf-email-consumer, Worker `cf-email-api`) answers `202` once it
has stored a message, then hands the message to the email queue. If the queue
refuses at that moment, the message stays `queued` in the email API's own
database instead of being lost. `email-api-sweep`
(`src/workers/scheduled-email-api-sweep.ts`) calls the email API's Console,
`POST /admin/sweep`, over the `EMAIL_CONSOLE` binding as the system actor
`{ v: 1, kind: "system", job: "email-api-sweep" }`. That actor carries no
person and no permission, and the Console lets it call the sweep and nothing
else. The sweep hands over every message still `queued` 10 minutes after its
last hand-over; the queue consumer's lease keeps a message that did go out from
being sent twice. The rules live in cf-email-consumer `docs/features/EMAIL-API.md`.

A sweep that finds nothing returns a next due time 15 minutes away
(`QUIET_SLEEP_MS`), so a quiet day costs about 96 calls; after a sweep that
handed messages over, or one that failed, it runs on the next tick. It never
throws: an unbound binding and a Console older than the sweep (`404`) are logged
and skipped, and any other failure is logged every time and reported to Sentry
only once the sweep has failed for half an hour on end, then at most once an hour
(`reportIfPersistent` in `src/lib/observability.ts`, 2026-10-23). One failed run is
not worth a person's attention: the next tick sweeps again, and its calls time out
for a few minutes at a time (`MAINTENANCE.md` (private) SH-10). So the
job's log line is a warning, and an error only on the run that reports it (since
2026-10-24: Cloudflare's logs counted each passing timeout as an error). A failure
costs one statement, the streak row `job-alert:email-api-sweep:failure:since`, and
the cooldown claim once it is reported; a success costs nothing.

## 3c. The daily access summary (2026-10-15)

The sign-in alert policy can email access changes one at a time, once a day, or
not at all ([`../architecture/PERMISSIONS-SYSTEM.md`](../architecture/PERMISSIONS-SYSTEM.md)
§10.4 says which changes). On "one summary a day" each change is kept as a
`notify` row in `admin_audit_log` (target `access_change`/`daily`), and
`access-change-summary` (`src/workers/scheduled-access-summary.ts`) sends them.

At 14:00 UTC, 08:00 in Aguascalientes, it gathers the rows kept since the last
summary (never more than seven days back; the first ever covers one day), sends one
email to the alert list with up to 50 of them and a count of the rest, and writes a
`notify` row (target `access_change_summary`/`daily`, labelled with the 14:00 it
covered) that marks the summary sent. Later runs that day find the mark and stop.
A send the queue refuses leaves no mark, so the next run, within the hour, tries
again. "Off" sends nothing; rows kept before a switch to "each change" still go
out in the next summary. It reports the next 14:00 as its due time, so it runs at
most hourly (`MAX_SLEEP_MS`). It never throws.

Two runs at once (a manual run during a scheduled one) could both send before
either marks; the job takes no lease (§7), so that duplicate is accepted.

*Added 2026-10-16 (permissions item #31).* The same job clears ended personal page
settings once a month (`clearEndedSettings`, run before the summary). In the first
seven days of a month, until it has run, it deletes the `admin_page_overrides` rows
whose end date passed more than 30 days ago and writes one `prune` row (module
`plac`, target `admin_page_overrides`/`ended-cleanup`, labelled with the month)
naming up to 50 of them; that row marks the month done, so it is written even when
nothing was deleted. After the first week it makes no query. An ended setting already
does nothing (`computeAccessMap` ignores it), so the deletion changes nobody's access
and writes no `authz-changed` mark. Two runs at once would both delete the same rows,
the second finding none, and could write two marks; nothing else differs. A failure
is reported and tried again on the next run.

*Added 2026-10-16 (permissions item #17).* The same job checks for accounts nobody
uses (`checkUnusedAccounts` in `src/workers/scheduled-unused-accounts.ts`, run before
the summary), only in the hour after 14:00 UTC: in any other hour, and with the alert
policy's "Accounts nobody uses" set to off, it makes no query. Since the job sleeps
until the next 14:00, capped at an hour, one run a day lands in that hour. It reads
the active accounts (one Supabase read) and each one's last successful sign-in (one
probe of `idx_login_logs_email_created` per account,
`LoginLogRepository.getLastSuccessForEmails`, since 2026-10-23; the grouped read of
the whole log, which the Users page still makes, read 912 rows a run), suspends the accounts
due at 90 days and emails the alert list once about the rest; the rule and what a
suspension does are in [`USER-MANAGEMENT.md`](USER-MANAGEMENT.md) §5.5. A `notify` row
per account (target `unused_account`, labelled with the date its count starts) keeps
the same stretch from being emailed twice, so a second run that hour, or a manual one,
sends nothing new. A run the dispatcher defers past the hour skips that day, and the
next day catches up. A failure is reported and the check runs again the next day.

*Added 2026-10-16 (permissions item #24).* The same job reminds about the quarterly
access review (`remindAccessReview` in `src/workers/scheduled-access-review.ts`, run
after the check of unused accounts), only in the hour after 14:00 UTC. It reads the
last sign-off and the last reminder (two indexed reads through the
`(target_type, target_id, created_at)` index, targets `access_review`/`quarterly` and
`access_review`/`reminder`). When the review is due and no reminder went out in the
last seven days for it, it emails the alert list and writes one `notify` row (target
`access_review`/`reminder`, labelled with the due date), which keeps a second run that
hour, or a manual one, from sending again. A failed send leaves no row and is tried
the next day. What the review is: [`USER-MANAGEMENT.md`](USER-MANAGEMENT.md) §6.2.

## 3d. The audit log seal (2026-10-16)

`audit-seal` (`src/workers/scheduled-audit-seal.ts`, permissions item #21) seals the
activity log once a day. What a seal is, where its copies go and what the check
compares are owned by
[`../architecture/plac-and-audit.md`](../architecture/plac-and-audit.md) §3.6; this
section says how the job runs.

At 14:00 UTC, 08:00 in Aguascalientes, it seals every hotel day that has ended since
the newest seal, a window at a time, writing each window's copy to R2 before its seal
row. It then reads the past week's seals back, saves again a copy missing from R2,
and emails the alert list as the alert policy's *Audit log seal* setting says. It
reports the next 14:00 as its due time, so it runs at most hourly (`MAX_SLEEP_MS`);
the other hours find the day sealed after one indexed read and stop.

A run stops at 256 KB of rows hashed or 40 windows, and seals no more once it has
hashed 128 KB. When a run stops before it has caught up, it reports no due time, so
the next tick seals on, and the email goes when it has caught up. A window whose R2
copy differs from the new seal also stops the run, and the email goes at once.

Two runs at once (a manual run during a scheduled one) compute the same seals and
write each once (`auditLogOnce`); the run that finds its window already sealed stops.
The job takes no lease (§7). It never throws on a problem it finds: a changed day, a
copy that differs, an unreadable newest seal or a failed email is logged and reported
to Sentry (`cron.audit_seal.*`). Pinned by `test/audit-seal.test.ts`.

## 3e. System health's checks (2026-10-17)

`health-checks` (`src/workers/scheduled-health-checks.ts`) runs System health's checks
on their own, each at its own interval: the website's pages, the email queue, the
database and Supabase every five minutes, the rest every 15 minutes, hourly or daily (27
checks since part 2B, 2026-10-17). What the checks are, and what a problem does, are owned
by [`SYSTEM-HEALTH.md`](SYSTEM-HEALTH.md) §3; this section says how the job runs.

What System health remembers between runs is one JSON row, `health-state` in
`admin_portal_settings`, and its settings another, `health-config` (paused checks, quiet
windows, thresholds; since 2026-10-17). Both are the job's gate keys, so the dispatcher's
gate-key query hands them over in its one query. A paused check is left out of the run
until its pause ends, and the job wakes for that end. The first run writes the row, with each check's first run placed so
that no run makes more than eight (`placeNew` in `src/lib/health/state.ts`), and runs
nothing. A run that finds a check the row does not know, one a release added, places it
the same way around the checks already running and writes that first, compare-and-swap.
Every run then runs the checks that are due, at most eight (the five-minute checks
first, then the most overdue), and writes the row back by compare-and-swap, so a Test
again pressed during the run keeps its results too. Each run moves a check's next due
time on by whole intervals, so a check that waited a run keeps its place. Every run also
deletes the check results that have turned 30 days old since the last run, a few rows (until
2026-11-18 only the first run after 03:00 UTC did, about 700 rows at once, which overran the
job's D1 budget: Sentry CF-ADMIN-2Z).

It reports when the next check is due. With the five-minute checks that is always the
next tick, which the dispatcher treats as "every tick" (§4a), so it never sleeps. It
takes no lease (§7): two runs at once each run their checks, and the second write of
the row re-reads and applies its results on top of the first. A check that fails, a
network call that hangs or a lost race is reported and the run still counts; the
next run tries again.



`cron-usage-probe` reads Cloudflare's own account-wide D1 analytics once an hour
and caches the figure into the control document. Every tick then compares against
an already-cached number at no extra cost.

It is account-wide on purpose: the D1 daily limit is enforced per account and
shared with cf-astro, so metering only cf-admin's own queries would watch a slice
and miss what actually exhausts the quota.

A reading older than **three hours is treated as unknown, and unknown is not
pressure** — shedding switches off rather than standing jobs down on evidence
nobody can confirm. Shedding also self-restores as soon as a later reading falls
below the threshold, and the allowance resets at UTC midnight.

Since `a9dd974` (2026-09-17) the probe also stores the **raw** `rowsRead` /
`rowsWritten` alongside the percentages, plus per-database `dbRowsRead` /
`dbRowsWritten`, so the usage cards show real row counts rather than figures
derived back from a percentage, with a "Portal DB: N rows" footer when the
portal's own share differs from the account total. The same commit made
`src/lib/jobs/metered-d1.ts` meter `.first()` calls, which it previously did not —
so per-job rows-read history recorded **before 2026-09-17 undercounts** every
`.first()` query. *Added 2026-09-19.*

**Current headroom, measured 2026-09-16:** 0.18% of the daily read allowance and
0.18% of writes. The 70% default thresholds have never been approached; treat
shedding as insurance, not as something that fires routinely.

## 3f. The Cloudflare log scan (2026-10-24)

`log-scan` (`src/workers/scheduled-log-scan.ts`) counts our Workers' errors and warnings
in Cloudflare's Workers Logs for System health → Logs. What it reads and keeps is owned by
[`SYSTEM-HEALTH.md`](SYSTEM-HEALTH.md) §3a; this section says how the job runs.

Its gate keys are its state row, `log-scan-state` in `admin_portal_settings`, and System
health's settings row `health-config`, whose `logScanMinutes` says how often (15, 60, 240
or 360 minutes, or never; hourly by default, changed on System health → Settings). A run
whose scan is not due returns the next scan as its due time, so the dispatcher lets it
sleep until then. A due run asks Cloudflare at most six questions, from where the last
scan ended to two minutes ago, and writes the row once, compare-and-swap. With the scan off
or no Cloudflare token it writes nothing. While a scan is still more than six hours
behind (the first scans after a pause) it asks to run again at the next tick.

It is deferrable: a scan an hour late reads the same logs, since it starts where the last
one ended, and Cloudflare keeps them three days. It takes no lease: two scans at once ask
the same questions and the second write of the row loses its compare-and-swap.

## 3g. The WhatsApp bot's urgent flags by email (2026-11-06)

`bot-flags` (`src/workers/scheduled-bot-flags.ts`) emails the WhatsApp bot's new urgent flags.
What it reads and sends is owned by [`CHATBOT.md`](CHATBOT.md) §0.2; this section says how the
job runs.

Its gate keys are its settings row, `chatbot-urgent-email` in `admin_portal_settings`, and its
state row, `chatbot-urgent-email-sent`. Its gate is the settings row's mode: with no row, or
`off`, the dispatcher skips it, so an off tick costs the gate-key query it already makes. On, a
run reads the server once, as its own system actor (`vpsSystemRead`, job `bot-flags`), and with
nothing new writes nothing; a run that emails writes the state row once, compare-and-swap, after
the email is queued, so an email that could not be queued is tried again at the next tick. Until
the record has answered once (no state row for it), a run first reads the server's list of apps
(`apps`, the job's second read) and sleeps half an hour without asking the record when the list
lacks it (2026-11-14). When the record does not answer because it is not installed yet, or has no
database, it sleeps half an hour; with no connection to the server console at all, an hour. Any other failed read writes its
streak row (`reportIfPersistent`, key `bot-flags:read`) and reaches Sentry once it has lasted half
an hour, then at most once an hour.

It is essential: a customer who says they paid, or waits for an answer, should not wait for D1
to recover, and it reads no D1 rows beyond its gate keys. It takes no lease: two runs at once
read the same flags, and the second write of the state row loses its compare-and-swap, so at
worst the same email is sent twice.

## 3h. The WhatsApp bot's weekly report by email (2026-11-06)

`bot-weekly` (`src/workers/scheduled-bot-weekly.ts`) emails the WhatsApp bot's week in numbers.
What it reads and sends is owned by [`CHATBOT.md`](CHATBOT.md) §0.6; this section says how the
job runs.

Its gate keys are its settings row, `chatbot-weekly-email` in `admin_portal_settings`, and its
state row, `chatbot-weekly-email-sent`. Its gate is the settings row's mode, as `bot-flags`'s: with
no row, or `off`, the dispatcher skips it. On, a run whose week was already sent reads nothing
and reports the next Monday at 15:00 UTC as its due time, so it sleeps the hour cap until then. A
due run reads the server once, as its own system actor (`vpsSystemRead`, job `bot-weekly`),
queues one email, and then writes the state row once, compare-and-swap, so an email that could
not be queued is tried again an hour later. Since 2026-11-14 a due run reads the server's list of
apps first and sleeps six hours without asking the record when the list lacks it. When the record
does not answer because it is not installed yet, or has no database, it sleeps six hours; with no connection to the server console
at all, an hour. Any other failed read is tried again within an hour, writes its streak row
(`reportIfPersistent`, key `bot-weekly:read`) and reaches Sentry once it has lasted two hours,
then at most every six.

It is deferrable: a Monday summary that arrives an hour late loses nothing, and the week it sends
is the record's last 7 days whenever it reads them. It takes no lease: two runs at once would
both send the week, and the second write of the state row loses its compare-and-swap.

## 3i. The WhatsApp lab's updates install by themselves (2026-11-07)

`lab-update` (`src/workers/scheduled-lab-update.ts`) installs a new WhatsApp lab version without
anyone pressing Install, as the owner chose on 7 November. The install itself is cf-vps's Install
button, step for step ([`VPS-CONSOLE.md`](VPS-CONSOLE.md) §3): the server console's own package,
never an older version, a health check, and the version before put back when the new one is not
healthy. The live bot is never installed this way.

It has no gate: it is on by default, and paused on this page like any job. Its one gate key is its
state row, `vps-lab-update` in `admin_portal_settings`: the package last tried (version and
sum), its status and the server's last line about it. Each tick, as its own system actor:

1. With an install under way, it reads the run (`actions/job`) and, once it has ended, writes the
   result to the state row and one activity-log row (`vps_app_deploy`, by the system). A failed
   or unknown result also reaches Sentry. An install it cannot read for two hours is recorded as
   unknown.
2. Otherwise it reads the packages the console carries (`releases`). A package already tried is
   never tried again, whatever became of it, so an idle tick is this one read and no D1.
3. For a new one it reads which version the lab runs (`apps`). The lab already on that version or
   a newer one is noted in the state row, and nothing more.
4. Otherwise it writes the state row as `starting` (compare-and-swap), then POSTs `app.release`
   with a new stage id (`vpsSystemPost`), and on the answer writes `running` with the run's unit
   and id, and one activity-log row. A start whose answer is lost is never asked again: the next
   tick records it as unknown. A refusal that started nothing is asked again an hour later; an
   agent older than the job refuses for want of a sign-in, which it logs as waiting for the agent.

It is deferrable: a test lab's version that installs an hour late loses nothing. It takes no lease:
the compare-and-swap on `starting` lets only one of two runs at once start an install. A failed
read is tried again on the next tick, writes its streak row (`reportIfPersistent`, key
`lab-update:read`) and reaches Sentry once it has lasted two hours, then at most every six.

**First live install (2026-11-07).** Its first tick after the server's new agent went in (05:45 UTC)
found the lab already on 1.24.2 and wrote `skipped`. Lab 1.24.3 reached the console with cf-vps
`e5cbe0e`; the job started it at 06:00:41, the server installed it in 18 seconds ("whatsapp-lab runs
1.24.3 and phone is healthy (it was 1.24.2)"), and the next tick, at 06:05:40, wrote `succeeded`
and the second activity-log row. Read back through the Cloudflare D1 connector: the state row and
the two `vps_app_deploy` rows by `system`.

## 3j. The Cloudflare account watch (2026-12-04)

`account-watch` (`src/workers/scheduled-account-watch.ts`) reads Cloudflare's account log every
15 minutes and emails the alert list about a new member or API token, or a change to Access,
DNS, firewall rules, Worker secrets or a Worker outside a build. What it keeps, what it emails
and why is owned by [`SENTRY.md`](SENTRY.md) §16a; this section says how the job runs.

Its one gate key is its state row, `account-watch-state` in `admin_portal_settings`: where the
log is read to, when it last asked, how the last read went and the 30 newest changes. A run
whose read is not due (15 minutes after the last) returns that time as its due time, so the
dispatcher lets it sleep. A due run asks Cloudflare at most two questions, from ten minutes
before where the last read ended to now, writes the row once, compare-and-swap, and queues
one email only when that write won and it found something new. Without the log-reading key or
the account id it writes nothing and sleeps an hour. While it is still more than five minutes
behind it asks to run again at the next tick.

It is essential (§3). It takes no lease: two reads at once ask the same question, and the
second write of the row loses its compare-and-swap, so it emails nothing. A failed read keeps
the row's place in the log, says why on the Security page, and reaches Sentry at most every six
hours (`reportOnceCooled`, key `account-watch:read`); Cloudflare refusing the key (401 or 403)
is a setup step, shown on the page and never sent to Sentry.

## 4a. When a job runs: intervals, next due times and wakes (2026-10-04)

Being on the five-minute tick does not mean running every five minutes. After
halt, pause and shedding (§4), `decideJobRun` (`src/lib/jobs/control.ts`) holds a
job back for two more reasons, and the page shows each:

| Reason | Where it comes from | Shown as |
|---|---|---|
| `interval` | The throttle (§1): at most every N minutes, measured from `lastRunAt` | **Throttled** (**Standby** until 2026-10-09) |
| `sleeping` | The job itself said when it next has work (`nextDueAt`), and that time has not come | **Sleeping until HH:MM** |

**Which jobs sleep.** A job's handler may return `{ nextDueAt }`; six do.
`backup-tick` passes on cf-backup's `nextTickAt` (Contract A in
[`../program/cf-backup/02-admin-integration-contract.md`](../program/cf-backup/02-admin-integration-contract.md)):
every five minutes while a backup is running, otherwise the next slot, chore or
hour. `blog-scheduled-publish` reports the earliest scheduled post, or an hour
from now when none is scheduled. `heartbeat-watchdog` (2026-10-07) reports its
interval from the start of a run, so it sleeps an hour after each run (§3a).
`email-api-sweep` (2026-10-10) sleeps 15 minutes after a sweep that found nothing (§3b).
`access-change-summary` (2026-10-15) reports the next 14:00 UTC, so it sleeps the hour cap (§3c).
`audit-seal` (2026-10-16) does the same once it has caught up (§3d). `health-checks`
(2026-10-17) also reports a due time, but with its five-minute checks it is always the
next tick, so it runs on every tick (§3e). `log-scan` (2026-10-24) reports its next scan,
an hour after the last by default (§3f). `bot-flags` (2026-11-06) runs on every tick while it
is on, and sleeps half an hour while the bot's record is not installed (§3g). `bot-weekly`
(2026-11-06) reports the next Monday at 15:00 UTC once its week is sent, so it sleeps the hour
cap until then, and six hours while the bot's record is not installed (§3h). `lab-update`
(2026-11-07) runs on every tick, sleeps an hour after a refusal and six hours while the lab is not
installed (§3i). `account-watch` (2026-12-04) reports 15 minutes after its last read, five
minutes while it is still catching up, and an hour without a key or account id (§3j). The page shows a
sleeping job as **Sleeping until HH:MM**, and gives the time it wakes as its next run (§7).
Until 2026-10-09 a seeded catalog row (`scripts/lib/cron-catalog.mjs`, now deleted) said this
in prose, which had to be re-seeded whenever it changed.

**The rules, all in `control.ts`:**

- **A sleep never lasts more than an hour** (`MAX_SLEEP_MS`) after the run that
  reported it, whatever the job said. A due time no more than five minutes away
  (`MIN_SLEEP_MS`) is not stored at all: the next tick runs the job anyway.
- **A minute early counts as due** (`DUE_EARLY_MS`), for sleeps and intervals
  alike. Ticks fire some seconds into their minute, so two ticks are never
  exactly N minutes apart. Without the slack a 15-minute throttle ran every 20
  minutes, which the live document showed on 2026-10-04.
- **The clock is the moment the tick began**, not the moment it wrote. The next
  tick compares its own start against it.
- **`skipped` stamps the clock too.** A job whose own gate found nothing to do
  has still looked. Until 2026-10-04 only `ran` was stamped, so a job that
  usually skips (`booking-outbox-poke`, `storage-notifications`) was invoked on
  every tick whatever its interval said; the live document showed
  `booking-outbox-poke` with an interval and no `lastRunAt` at all.
  `failed`, a held lease and a held-back job leave the clocks alone, so the job
  is tried on the next tick.
- **A job's own time gate measures the same way.** `storage-notifications`'
  gate (`storageNotifyDue`) and `cron-usage-probe`'s backstop
  (`USAGE_PROBE_INTERVAL_MIN`) allow the same minute of slack, and
  `storage-notify-last-run` holds the run's start, not its end. Cron Control
  holds both jobs to 60 minutes too, and stamps a `skipped` outcome, so an own
  gate even a second stricter than Cron Control turns every hourly invocation
  away and the job works every two hours (found in review on 2026-10-07, before
  release). Likewise `blog-scheduled-publish` reports its next post's time
  plus `DUE_EARLY_MS`, so the slack cannot wake it a tick before the post is
  ready. Pinned by a day of simulated ticks in `test/jobs-gates.test.ts`.
- **A wake.** `wakeJob` (`src/lib/dal/CronControlRepository.ts`) clears a job's
  sleep, sets `wokenAt` and moves `clockRev`, so the next tick runs it (subject to
  its interval) and a tick already in flight cannot put it back to sleep with
  an answer computed before the change. It leaves `rev` alone, so a pause or
  halt from a Cron Control page loaded before the wake still lands (§5). The backup console gateway wakes
  `backup-tick` after every change (any method but `GET` and `HEAD`); the blog
  API wakes `blog-scheduled-publish` when a post is scheduled, moved,
  unscheduled or deleted. A wake that cannot land is logged and changes nothing
  else: the job still runs within its hour.

A job held back for either reason costs no invocation and is recorded as
`disabled` in the 24-hour figures, like a paused one.

Every doubt means "run": no document, an unreadable due time, a last run in the
future, a failed read of the next post, or a backup tick that left an alert
unsettled. Pinned by `test/cron-next-due.test.ts`,
`test/cron-control-decide.test.ts`, `test/backup-tick.test.ts`,
`test/backup-gateway.test.ts` and `test/cron-blog-publish.test.ts`.

## 5. What it costs

The control document is one JSON row in `admin_portal_settings`. No new table, no
new environment variable.

*Corrected 2026-09-19 — this section previously claimed the document was read as
"the 13th key of a batched settings query the tick already makes: +1 row read per
tick, no extra query". It is not. `readControl` issues its own `SELECT`
(`src/lib/dal/CronControlRepository.ts`), separate from the batched gate-key read.
The real per-tick cost is:*

- **one single-row read per tick** from `dispatchCronJobs`
  (`src/lib/jobs/dispatch.ts`), plus one from `cron-usage-probe` on each tick it
  is invoked, where it re-reads the document before checking its own 60-minute
  clock (hourly with the live interval; on every tick only if the document is
  unreadable). *Corrected 2026-10-07: this said the probe re-read on every tick,
  which stopped once its 60-minute throttle held;*
- **one write per hour** from the probe, plus one write per tick in which a
  clock moved (`stampIntervalClocks`, a single write for the whole tick): a
  throttled job ran or was skipped by its own gate, or a job reported a new
  sleep. With the live intervals of 2026-10-04 that is **at least 96 a day**,
  if every throttled job runs on the same ticks, and at most one a tick (288)
  plus a retry after each of the probe's 24 writes. Nothing keeps the jobs on
  the same ticks: each keeps the phase of its own last run, and the sleeping
  jobs wake at their own times, so the real figure lies between; `MAINTENANCE.md` (private)
  RU-9 measures it. Each is one row. A conflict (another writer moved `rev` or
  `clockRev` in between) is re-read and retried once. *Corrected 2026-10-07:
  this gave "about 96" as the figure.*

*The same false claim was repeated in code comments at `src/lib/jobs/runJob.ts`
and `src/lib/jobs/control.ts`; both were corrected on 2026-09-20.*

**The clock write does not consume a revision.** `stampIntervalClocks` writes the
document back with `rev` unchanged, comparing-and-swapping against the current
value. `rev` is the token the dashboard captures on load and returns with a pause
or a configuration change, and while the stamp bumped it, an hourly machine write
invalidated every open tab — the live document had reached **rev 179** by
2026-09-20, every increment written by `cron-tick`. A human write landing between
a tick's read and its stamp still wins; a human write landing just after
overwrites a clock the next tick re-stamps, which is the tolerance this path
already had. *Added 2026-09-20.*

**`clockRev`, the machine writes' own revision.** The clock stamp moves
`clockRev` instead of `rev`, and so does a wake (§4a). Both compare `clockRev`
as well as `rev`, so a wake landing while a tick is in flight makes that tick's
stamp conflict, re-read and see the wake, and a stamp landing while a wake is
being written makes the wake re-read and keep the stamp. Operator writes and the
usage probe compare `rev` alone, as before, so neither machine write can turn an
open tab's next pause into a 409. The one window left: a wake landing in the
milliseconds between an operator save's (or the probe's) read and its write is
overwritten, and the job then wakes at its own due time or the hour cap. An
absent `clockRev` counts as 0, so older documents need no change. *Added
2026-10-07, in review before release: the first version of the wake moved
`rev`, which every backup console action and blog schedule change would have
turned into exactly that 409.*

A paused job still costs those reads, but nothing more: the gate runs before the
job's own logic, so the job itself never reaches D1.

**Each due job is its own invocation (2026-09-27).** `dispatchCronJobs` runs
`decideJobRun` for every job in the scheduled invocation. A job it holds back
(paused, off, shed, throttled) is recorded as `disabled` or `shed` right there,
with no invocation and no query of its own. Every other job is called through
the Worker's own `JobRunner` entrypoint (`src/workers/job-runner.ts`, reached
through `ctx.exports`), with the control document the tick already read passed
along. Each job gets a binding of its own, carrying its id as `ctx.props`.
Props belong to one invocation, so no two jobs can share one budget. So a job gets its own 10 ms of Workers Free CPU, and a job that still
overruns fails alone. Inside that invocation `runOneJob` reads only that job's
`gateKeys` and then calls `runJob`, so the gate, lease, meter and telemetry
are unchanged. Two costs moved:

- **Gate keys are read per job.** The batched read of all jobs' keys became one
  small `SELECT` per job that declares keys. The rows read stay the same,
  because no two running jobs share a key (`gsc-sync` and `pagespeed-sync` do,
  but both are off). D1 Free meters rows, not queries.
- **Invocations per tick** are 1 plus the number of due jobs. With the live
  document on 2026-09-27 (rev 303: `gsc-sync` and `pagespeed-sync` off,
  `cron-usage-probe` throttled to 60 minutes), that is 8 on most five-minute
  ticks, 9 once an hour, and 3 on Sunday. Service Binding calls are not billed
  as requests, and one invocation may make up to 32 of them.

**A job may run last (2026-10-21).** A job marked `runLast` in the registry is
called only once every other due job of the tick has finished; today that is
`health-checks` alone. Cloudflare counts the six requests that may wait for an
answer at once from the top-level request, and every Worker reached through a
service binding shares them, so the whole tick shares six, and a job that
times how fast our own Workers answer should not share them with the rest. It
did not, alone, stop System health's false "keeps failing and recovering"
problems: those came from the private connections timing out for minutes at a
time ([SYSTEM-HEALTH.md](./SYSTEM-HEALTH.md) §3, the cross-check).

*Updated 2026-10-04.* With the live intervals and the two sleeping jobs, a
quiet day costs about 410 job invocations instead of about 2,040 (seven jobs
on all 288 ticks plus the hourly probe): 96 each for the three 15-minute jobs,
24 each for the three hourly ones, and about 24 each for `backup-tick` and
`blog-scheduled-publish` while nothing is due. A running backup adds a
`backup-tick` call every five minutes for its duration. The scheduled
invocation itself still fires 288 times a day. These are estimates from the
rules above, not a measurement; the change record names how to read the real
figure after a week.

*Added 2026-10-07.* `heartbeat-watchdog` adds about **288 invocations a day**
while it only checks: it has no interval, and its gate decides inside its own
invocation, after one gate-key query of at most two rows (at most about 576
rows read a day). It writes nothing while it skips. A run adds one clock write
for its sleep (since 2026-11-29, 24 runs a day; a failed run also a cooldown
claim). It is deliberately left without a Cron
Control interval: a throttle would cut the invocations, but a throttled job's
clock moves on every `skipped` outcome (§4a), trading cheap reads for writes,
the scarcer resource. These are figures from the rules above, not a
measurement.

*Added 2026-10-10.* `email-api-sweep` adds about **96 invocations a day** while
the sweep finds nothing (one every 15 minutes), and each makes one call to the
email API, so the account's daily request count rises by about 192. It reads
and writes no D1 rows here on success; the sweep's reads happen in
`madagascar-email-db`. These are figures from the rules above, not a
measurement.

*Added 2026-10-15.* `access-change-summary` adds about **24 invocations a day**
(its sleep is capped at an hour). A run reads the policy row and, unless access
changes are off, the last summary mark and the kept rows, both through the
`(target_type, target_id, created_at)` index: measured at 3 queries and 1 row read
on an idle run (`budgets.ts`). Its sleep is stored with the other jobs' clocks, at
most one control-document write per tick it runs in. The day's one send reads at
most 51 kept rows and writes one mark. The monthly clean-up (2026-10-16) adds, in a
month's first week only, one indexed read per run until it has run, then once a
DELETE over `admin_page_overrides` (4 rows on 2026-10-16) and one activity-log row:
measured at 6 queries, 4 rows read and 8 written for that run (`budgets.ts`). The check of
accounts nobody uses (2026-10-16) adds, once a day in the hour after 14:00 UTC, the
policy row, one Supabase read of the active accounts, the grouped read of
`admin_login_logs` (a scan of the table: 442 rows on 2026-10-16, read through the D1
connector; the log keeps a year), one indexed read per flagged account (2 on
2026-10-16), and one activity-log row per account suspended or emailed. These are
counts from the code, not a measurement; outside that hour it adds nothing. The
access review reminder (2026-10-16) adds, in that hour, two indexed reads, and on a
day it sends, the policy row and one activity-log row; outside that hour it adds
nothing.

*Added 2026-10-16.* `audit-seal` adds about **24 invocations a day** (its sleep is
capped at an hour). An hour that finds the day sealed reads the newest seal through
the `(target_type, target_id, created_at)` index and stops: measured at 2 queries and
1 row read on an idle run against an empty log (`budgets.ts`). The morning run reads
each new window's rows twice (where the window ends, then its rows), writes one R2
object and one activity-log row per window, reads the past week back (a count and
the rows for each seal, and a `head` of each R2 copy), and queues one email: for a
usual day a few dozen rows read and one row written. Its CPU is bounded by bytes
hashed, about 20 µs a KB, at most 256 KB a run (about 5 ms). These are counts from
the code, not a measurement of a live run.

*Updated 2026-11-07.* Since 2026-11-04 a hotel day holds 157 to 210 activity-log rows,
more than one window's 64 KB, so the morning run seals two windows (Sentry
CF-ADMIN-25). Each seal is one activity-log row, 8 rows written with its index
entries; a run starts no window past 128 KB hashed, so it seals at most three (24
written, the budget). Each window reads at most 164 rows ahead to place its end
(`WINDOW_LOOKAHEAD_ROWS`), not 501: a day of 400 rows sealed in three windows read
1,618 rows instead of 2,409 (`test/jobs-budget.test.ts`, "audit-seal on a busy
morning"). The windows themselves are unchanged.

*Added 2026-10-17.* `health-checks` adds **288 invocations a day**, through the
`JobRunner` binding, which is not billed as a request. A usual run (the four
five-minute checks, nothing changed) makes 2 queries and reads and writes the state
row: measured at 1 row read and 1 written (`budgets.ts`). A result is kept only when a
check's state changes, when someone ran it, or as its first result of the hour: with
the 29 checks of part 3D about 630 result rows a day, each about 4 rows written with
its indexes, so with the state row about 2,800 rows written a day, and the daily
clean-up deletes about as many. That is about 6% of the free plan's 100,000. The checks
that read most run hourly or daily: the table check reads the database schema (135 rows
on 2026-10-17, through the D1 connector), the activity-log check up to 101 rows, and the
seal check, once a day, the newest sealed window twice (at most 500 rows each); the
costliest run, the nine that touch D1 most due at once with every result kept and a
problem filed, measured 422 rows read and 42 written. Its checks call the website (four
pages, and its health answer, which reads its own D1, one KV key and the booking
outbox), Supabase, the chat assistant, the email service, the server console, the
portal's own address through Cloudflare Access, Brevo, Resend, Sentry, Analytics
Engine, Cloudflare's analytics, five providers' public status pages hourly and, once a
day, Cloudflare's DNS resolver: about 2,400 calls a day, more when a failure is tried
again, at most 24 in one run (43 with second tries; the status pages are never tried
twice, as that check never fails), under the 50 a Worker invocation may make. The CPU is the answers' JSON, the pages read until their
markers are found, and the state row's (about 27 KB) inside its own invocation's 10 ms;
the time is spent waiting on the network, which is not CPU. The written and outbound
figures are counts from the code, not a measurement of a live day.

*Added 2026-10-24.* `log-scan` adds **24 invocations a day** at its hourly default (96
at every 15 minutes), each one question to Cloudflare's Workers Observability API (at
most six while it catches up) and one write of its state row: measured at 2 rows read
and 3 written with the row's indexes (`budgets.ts`), so about 72 rows written a day.
Cloudflare's API allows 1,200 requests every five minutes per token. The CPU is
Cloudflare's grouped answer (at most 200 rows) and the state row (at most 60 groups),
inside its own invocation's 10 ms. Counts from the code and the test, not a live day.

*Added 2026-12-04.* `account-watch` adds **96 invocations a day** that read (one every 15
minutes; the ticks between are held back by its sleep and cost nothing here), each one
question to Cloudflare's account log (two at most while it catches up) and one write of its
state row: measured at 2 rows read and 3 written with the row's indexes (`budgets.ts`), so
about 290 rows written a day, plus one queued email when it found a change. The CPU is at
most 1,000 log entries sorted into at most 30 kept changes, inside its own invocation's
10 ms. Counts from the code and the test, not a live day.

Why: until 2026-09-26 all ten jobs shared the scheduled invocation's 10 ms. The
tick measured 22 ms on 2026-09-16, and from 22:45 UTC on 2026-09-26 Cloudflare
ended every run at the limit — see
[`../operations/incidents/2026-09-26-cron-exceeded-cpu.md`](../operations/incidents/2026-09-26-cron-exceeded-cpu.md).

**What the page itself costs (2026-10-09).** None of it touches the tick, and
each figure is per open tab:

- **Opening the page, Refresh and each Live reload:** one D1 row (the control
  document) and one Analytics Engine query for every job's last 24 hours, made
  side by side. Live reloads once just after each tick, only while the tab is in
  view: about 12 times an hour, so about 12 D1 rows an hour for a tab left open.
  Until 2026-10-09 each load also read the catalog row.
- **Check:** one control-document row, the job's gate keys (one small query, for
  the jobs that declare any) and, for `booking-outbox-poke`, its one-row probe;
  the lease row for the two jobs that take one. No write of any kind.
- **History:** two Analytics Engine statements for one job, each time its
  History tab is opened, and at no other time.
- **Run** and **Measure now** cost what they did before (§1).

These are counts from the code, not measurements.

## 6. Failure behaviour

**Everything fails open.** A missing control row, malformed JSON, an unknown
schema version, or a failed read all mean *every job runs*, exactly as before the
control plane existed. The jobs being gated include the Access whitelist sync and
the booking email retrier, so a configuration bug must never become a silent
outage of a security control.

The dashboard says so explicitly when no document is stored, rather than showing
an empty table.

## 7. Reading the page

*Rebuilt 2026-10-09.* The page was redesigned as cards with a details panel, and
everything it says about a job is now worked out from the deployed code and live
data. The change record,
`../records/reports/2026-10-09-scheduled-jobs-page-rebuild.md` (private),
has the before and after. The bullets below describe the page as it is; the
older layouts they replaced (the grid row of 2026-09-21, the catalog prose, the
"Standby" and "Paused (Quota)" labels) are in this section's history in git.
*Reworked 2026-11-19* (the details panel's four tabs, Check as steps, the run
log, the settings, the halt confirmation):
`../records/reports/2026-11-19-scheduled-jobs-details-and-run-log.md` (private).
Later the same day the job cards became a list, one row per job, because the
owner saw little change on the page itself, and on 2026-11-20 a plain table,
with no capsules or boxes, when he still saw cards (that record's §9 and §10).

- **Every job is one row of one table** (`src/components/admin/cron/JobRow.tsx`,
  *since 2026-11-20*; a card of six or seven blocks until 2026-11-19, so the 21
  jobs filled about ten phone screens). The columns are Job (its name and area,
  or "Paused:" with the reason and end), Status (a dot and a word), Last run
  ("Worked 3m ago", "Failed 2h ago" in red, "Looked 4m ago"), Next run ("in
  5m", or what it waits for) and Last 24 hours (the strip), then Check, Run
  (only with `#trigger`) and Details. A thin heading row names each schedule in
  words with its job count and a countdown. Tapping a row anywhere opens
  Details. When the table is narrower than about 54rem (a phone, or a computer
  with the sidebar open on a small screen) the headings go, status, last run
  and next run become one line under the name, and the strip, Check and Run
  are left to Details, so a row is two lines. Holding the pointer on
  a cell shows the full sentence. `lastCell` and `nextCell` (`status.ts`) word
  the cells; `test/cron-job-row.test.ts` and `test/cron-status-view.test.ts`
  pin them.

- **Nothing about a job is stored as prose any more.** Its name, what it does,
  what happens if it is switched off, its area and what it touches (sends
  email, deletes, publishes, changes access, calls outside services) are
  the job's `about` in `src/lib/jobs/registry.ts`, beside its handler, and the
  type makes them required. `test/cron-contract.test.ts` holds every job to
  plain words (no "cron", "D1", "lease", "tick" and the like) and unique titles,
  and checks that the jobs that delete, send email, change access or publish say
  so. A new job appears described on the
  deploy that adds it; nothing needs re-seeding. Until 2026-10-09 the words came
  from the `cron-job-catalog` row, written by `scripts/seed_cron_control.mjs`,
  so a job added since the last seed showed as a bare id.
- **The schedules are read from the code, in words.** `TRIGGERS`
  (`src/lib/jobs/registry.ts`) lists each trigger with its jobs, and
  `test/worker-entry-contract.test.ts` pins it to `wrangler.toml`.
  `src/lib/jobs/cron-expr.ts` reads any five-field expression (lists, ranges,
  steps, day and month names, both day fields as cron ORs them) and says it in
  words ("Every 5 minutes", "Sundays at 02:00 UTC"). It replaced `nextTickAt`,
  which understood only the two expressions this Worker declared.
- **"Next" is when the dispatcher will really invoke the job**, not the next
  tick. `nextInvocation` (`src/lib/jobs/schedule.ts`) walks the job's trigger
  forward through the same `decideJobRun` the dispatcher uses, so a throttled
  job gives the tick after its interval, a sleeping job the tick it wakes on,
  and a timed pause the tick after it lifts. When no time can be given, it says
  what the job waits for instead: someone resuming it, database use falling, or
  no trigger in this build. A job with its own check reads "Looks for work in
  …", because an invocation of it is not work. `test/cron-schedule.test.ts`
  checks the projection against `decideJobRun` itself.
- **"Last" keeps work apart from looking.** Analytics Engine's last time of each
  outcome is kept separately (`lastAt` in `src/lib/jobs/health.ts`), so a row
  reads "Last did its work 2h ago, looked 3m ago". Until 2026-10-09 one "last
  seen" covered every outcome, and the dispatcher records a held job on every
  tick, so a paused or sleeping five-minute job always read "last 3m ago".
  Times also used to leave the server as Analytics Engine's
  `YYYY-MM-DD HH:MM:SS`, which is UTC and which a browser reads as local time;
  they now leave as epoch milliseconds, and the page shows them in the viewer's
  clock.
- **Each job has an hour-by-hour strip of its last 24 hours.** One cell per
  UTC hour, coloured by the most important thing in it: a failure, then work
  done, then a look that found nothing, then a held tick. Beside it the day in
  words ("12 worked", "276 looked", "1 failed"). The strip comes from the same
  single query as the totals, grouped by hour as well. Should that form ever be
  refused, the page falls back to the 24-hour totals it read before (reported
  once to Sentry) and leaves the strip out rather than drawing it empty.
- **When the history cannot be read, the page says so.** The row reads "History
  could not be read" and the overview says unavailable; it
  never shows a zero, because a zero reads as "this job has stopped" (RULE
  #0.5). `runBreakdown` (`src/components/admin/cron/status.ts`) still separates
  what ran from what the control plane stopped, so a paused job no longer
  advertises about 288 "runs" a day (*fixed 2026-09-20*).
- **The status pill says why a job is idle, in this order:** **Halted**,
  **Paused** (with when it resumes, or "until someone resumes it"),
  **Failing** (its latest work failed; an older failure followed by a good run
  does not count), **Held back** (stood down because the database is busy),
  **Throttled** (at most once every N minutes), **Sleeping until HH:MM**, and
  **Active**. `jobStatus` decides it and `test/cron-status-view.test.ts` pins
  the order.
- **The overview** is one flat strip of four figures (four tinted tiles until
  2026-11-20; on a phone two by two, without the last line of each): how many jobs are active (will run on their
  schedule; the tile and the filter said "running" until 2026-11-19, which read
  as "running right now"), paused or need a look; the last 24 hours across all jobs (work done, looks, failures, runs by
  hand); the next tick with a live countdown; and database use today against the
  account's free daily allowance, with the shedding limits in words. **Measure
  now** sits in that last tile for those with `#trigger`.
- **Needs a look** (one of four filter words with an underline under the chosen
  one, capsules until 2026-11-20) filters to the jobs that failed in the last 24 hours, are
  held back for the database or are halted; a job a person paused is not flagged. **Paused**
  and **Active** filter the rest, and a search box matches names, ids,
  descriptions and areas.
- **Check** asks what would happen if the job ran now. The row shows the
  headline and the one step that decides it, with **Every step** opening the
  details; the details and the run console show every step (§1), each with a
  pass, stop, warning or note mark, and end "Checked at HH:MM. Nothing was run
  or changed." (`src/lib/jobs/check.ts`, `checkVerdict` in `status.ts`). Before
  2026-11-19 a job with no check of its own, most of them, could only be told
  "Ready to run": the step now quotes the job's own sentence on how it finds
  work (`about.decides`). It is offered to anyone who can open the page, because it only
  reads; `test/cron-api.test.ts` shows a check on a paused job writes no audit
  row and leaves the document's revision unchanged.
- **Details** opens a side panel with four tabs (*reworked 2026-11-19*; it had
  About, History and Settings). The tabs are words with an underline under the
  open one, run the panel's full width and fit a phone without scrolling;
  opening the panel focuses the open tab. The panel's sections, Settings
  included, are divided by a line rather than boxed, and Settings' choices are
  square-cornered buttons (*2026-11-20*; the shared capsule tabs, boxed
  sections and capsule choices before). The header shows the status, as a dot
  and a word, and why.
  **Overview**: a paused note when paused, six figures (next run, last work or
  last failure, runs in 24 hours, failures, average time, database rows), the
  hour-by-hour strip with a key, a Check, and what happens if it is switched
  off. **Activity**: the last seven days as a stacked bar per day, and the
  newest runs that did something (work, a failure, a held lock or a run by
  hand), each failure with its error, fetched only when the tab is opened.
  **Settings**: throttle, pause and its end, and **Run on the next tick** for a
  sleeping job (§1). **How it works**: what it does, how it decides there is
  work with a link to its own settings page where it has one
  (`about.settingsAt`), what a run can do, and the facts (schedule, throttle,
  whether it looks first, whether it runs one at a time, priority, quiet-tick
  budget, and its id with **Copy a link to this job**). `?job=<id>` opens the
  panel on that job and highlights its row; `&tab=overview|activity|settings|how`
  opens a tab (the old `about` and `history` still work).
- **What you may not do is said in words, once**, naming the key that would
  grant it, rather than rendered as a row of disabled buttons on every job. The
  header line appears only when something **is** missing — four ticks shown to
  someone who holds all four is a line that says nothing. The principle is
  unchanged from 2026-09-20: a capability that is simply absent teaches nobody
  it exists, and an access review cannot be run against a page that silently
  omits what it is hiding. *Reworded 2026-09-21.* Without `#pause`, the
  Settings tab says which key it needs.
- **Pause and throttle are one form with one Save**, in the Settings tab. They
  are the same decision from an operator's side and share one PLAC key, and one
  request carries the switch, the reason, the expiry and the throttle, so they
  cannot disagree half way through and one save writes one audit row. *Changed
  2026-09-21.* Pausing an essential job warns that the automatic hold for a busy
  database never stops it, but a pause by hand does.
- **Live** is on by default (*changed 2026-10-09; it was an opt-in
  auto-refresh*). It reloads the page once just after each tick, only while the
  tab is in view, and never while a run console is open; a tab that comes back
  into view after a minute or more catches up at once. Each reload costs what
  Refresh costs (§5). The page allows for the viewer's clock being off by
  using the server's time from each load.
- **The run console shows a log only once there is a run.** Before that it is
  the confirm panel and nothing else. *Fixed 2026-09-21: the trace section
  rendered unconditionally and its "streaming" state keyed off the absence of
  data, so an open dialog claimed to be streaming from the worker indefinitely,
  before any request had been made. Found from a screenshot; no test would have
  caught it, because the component was never rendered in one.* Since
  2026-10-09 the confirm panel runs a Check by itself, lists what the job
  touches, and warns when an essential job with no lock could overlap a
  scheduled run.
- **Run** opens the console; **Start run** executes. The dialog used to run
  the job the instant it opened, so a misclick ran production work — a bucket
  cleaner, in one case — with nowhere to record intent; both `cron_trigger` rows
  in production are unexplained. The reason it asks for is optional and rides
  into the audit row. *Changed 2026-09-20; the confirm was renamed 2026-09-21,
  because "Run now" opening a dialog whose button said "Run it now" is two
  buttons with one verb and two meanings.* It bypasses the control document deliberately, so
  you can test a job you have just paused, and it does **not** bypass the job's
  own gate: Run now on `gsc-sync` still does nothing while `gsc-sync-enabled` is
  `false`.
- **Only `asset-cleanup` and `staff-storage-reconcile` take a lease.** Both
  declare `leaseSeconds: 900`, because both delete and
  a manual run bypasses the control document by design — two deleters walking the
  same bucket is the one overlap worth a D1 write. (`redis-ttl-hygiene`, which
  took none, was removed on 2026-10-04: `../MAINTENANCE.md` (private)
  R-1, RU-2, RU-8.) The twenty five-minute jobs
  declare none: a lease is a write, writes are the scarcer resource, and 288
  writes a day each to protect idempotent work is the wrong trade. So a manual
  trigger *can* still overlap a scheduled tick for those twenty. The Run-now route
  is an SSE stream: it returns 200 and reports `leaseHeld` in its `done` event —
  there is no 409 path. *Corrected 2026-09-19: this section previously promised
  that Run now "still honours the lease … you get a 409 rather than a duplicate
  run", and the code comment in `src/pages/api/cron/jobs/[id]/stream.ts` made the
  same claim. Leases added and that comment corrected 2026-09-20.*

> **The run dialog shows what the job said, as well as what it read.** A
> handler's own output is streamed into the log, interleaved with the D1
> statements in the order they happened, and labelled `INFO` / `WARN` / `ERROR`
> in text as well as colour. *Added 2026-09-21, closing the gap this section
> recorded from 2026-09-19.*
>
> **Since 2026-11-19 it is a log of the whole run** (§1 Run): the dispatcher's
> steps are in it as `STEP` lines, every line has its time since the start, a
> statement opens to its shape, a failed run puts what it threw above the log
> (name, message, causes) with the stack under the step, and **Copy log** gives
> the same lines as text. The outcome card takes the outcome's colour; it
> looked for tone names no outcome had, so a failed run's card stayed green.
> The steps are built only when someone watches (`onStep`); a scheduled tick
> builds none and its traced bindings are not wrapped.
>
> Jobs narrate through `JobContext.log` (`src/lib/jobs/job-log.ts`), never
> `console.*`. That is a security boundary, not a style preference: patching the
> global `console` for the duration of a run — the obvious way to do this — would
> capture whatever else is running in the same Workers isolate, so another
> request's output would render into this dialog and into any screenshot of it.
> A sink passed down the call stack can only carry this job's own lines. Every
> line still reaches Workers Observability exactly as before, whether or not
> anyone is watching.
>
> **Known limitations.** The trigger expressions cannot be changed from this
> page: they live in `wrangler.toml` and changing one is a deploy. A handler that
> still calls `console.*` directly is invisible here — the six scheduled job
> files carry none, and ratchet metric **A4** holds the line at the count they
> left behind. The run log times calls to our own four Workers only; a call to
> an outside service (Cloudflare's API, Google, PostHog), KV or R2 shows only if
> the job logs it. A failed run's error is in Activity only for runs since
> 2026-11-19, when `blob4` began to carry it.

## 8. Verification log

| Date | Checked by | Method | Result |
|---|---|---|---|
| 2026-12-04 | claude | `account-watch` added: `src/workers/scheduled-account-watch.ts`, `src/lib/security/account-log.ts`, `src/lib/jobs/registry.ts` (its about), `tiers.ts`, `budgets.ts`; `test/account-watch.test.ts`, `test/jobs-budget.test.ts` (idle 0 queries; a quiet read 1 query, 2 read, 3 written; a read that emails 2 queries, 1 read, 1 written) and `test/cron-contract.test.ts` pass; jobs counted in `registry.ts` (22) | §3's count, tier table and reason, §3j (new), §4a's sleeping jobs, §5's line and §7's lease note (its count, stale at sixteen, now twenty). Not re-checked: the rest of the document; `last_verified` left as it was |
| 2026-12-04 | claude | 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written); all 21 job ids in `src/lib/jobs/registry.ts` are described | Passed. Behaviour on the live site, live data and counts not tied to a path, symbol or address not checked |
| 2026-11-20 | claude | **Drawn and looked at, with Harshil's yes (01:52Z) to a local headless browser:** the real components bundled with sample data built from the registry, the production stylesheets from `npm run build`, at 390 px and 1280 px, dark and light, main page, Details' Overview, How it works and Settings | Found and fixed: phone rows four lines tall with the strip and three buttons crowding the name (now two lines), Details' fourth tab cut off on a phone and a focus ring drawn round the whole tab row on opening (the browser focused the scrolling row; it now focuses the open tab), a gap under the overview figures, Settings still boxed with capsule choices. Not checked: Activity and Check against live answers (the harness has none) |
| 2026-11-20 | claude | The job list made a plain table after Harshil still saw cards and called the Details tabs capsules: `src/components/admin/cron/JobRow.tsx`, `CronDashboard.tsx`, `JobFilter.tsx`, `JobDrawer.tsx` (own tabs, the shared `Tabs` list no longer used here), `status.ts` (`lastCell`, `nextCell`), `src/styles/pages/cron.css`; `test/cron-job-row.test.ts` and `test/cron-status-view.test.ts` pass; deploy of `d92cec4` confirmed live through the Cloudflare API (version of 15:19 UTC, 2026-11-19); `npm run verify` | §7: the table bullet, the overview, the filter and the Details look. Not checked: the page in a browser. Not re-checked: the rest of the document |
| 2026-11-19 | claude | The job cards replaced by a list after Harshil saw little change: `src/components/admin/cron/JobRow.tsx` (was `JobCard.tsx`), `CronDashboard.tsx`, `DrawerOverview.tsx` (the shared `cron-note`), `src/styles/pages/cron.css`; `test/cron-job-row.test.ts` (new) passes; `npm run verify` | §7: the new first bullet and "card" read "row" where it meant the job. Not checked: the page in a browser (the owner checks on his phone). Not re-checked: the rest of the document |
| 2026-11-19 | claude | The page reworked at Harshil's ask: §1 (Check, Activity, Manage, Run on the next tick, Run, halt) and §2's audit table against `src/pages/api/cron/state.ts`, `src/lib/jobs/check.ts`, `runJob.ts`, `run-steps.ts`, `telemetry.ts`, `history.ts`, `registry.ts` and the components under `src/components/admin/cron/`; §7's overview, filter, Check, Details and run-console bullets against the same; `test/cron-run-log.test.ts` (new), `test/cron-api.test.ts`, `test/jobs-run-job.test.ts`, `test/cron-status-view.test.ts` and `test/jobs-telemetry.test.ts` pass. Live: Analytics Engine read for job failures over three days (none), the `cron-control` row read through the Cloudflare D1 connector | §1, §2's audit table and §7; `last_verified` left as it was, because §3 to §6 were not re-read. Not checked: the page in a browser, which Harshil checks on his phone |
| 2026-11-18 | claude | `health-checks` (Sentry CF-ADMIN-2Z: over its D1 budget on the 03:00 UTC run of 16, 17 and 18 November, the once-a-day clean-up of about 700 results): the clean-up now runs every run, measured by `test/jobs-budget.test.ts` (costliest run with ten results to delete: read 437, written 53, inside 612 and 57) and `test/health-checks-job.test.ts` | The health-checks paragraph of §3; `last_verified` left as it was |
| 2026-11-14 | claude | `bot-flags` and `bot-weekly` (Cloudflare logs: a 404 from cf-vps on each try while the real bot's recorder is not installed): both rows read through the Cloudflare D1 connector (both `on` for the real bot, no state rows); the new app-list check in `src/workers/scheduled-bot-flags.ts` (`recordInstalled`) proved by `test/bot-flags-email.test.ts` and `test/bot-weekly-email.test.ts`; no D1 query added, so the budgets stand | §3g's and §3h's not-installed lines; `last_verified` left as it was |
| 2026-11-07 | claude | `audit-seal` (Sentry CF-ADMIN-25, written 16 against 13 on 2026-11-05): live seals and the day counts read through the Cloudflare D1 connector (two windows a day since 2026-11-04, 8 rows written a seal from `admin_audit_log`'s indexes in `sqlite_master`); `WINDOW_LOOKAHEAD_ROWS` in `src/lib/audit-seal/seal.ts` pinned by `test/audit-seal.test.ts` (every window placed the same as from 501 rows); the budget in `budgets.ts` measured by `test/jobs-budget.test.ts` | §5's audit-seal paragraph; `last_verified` left as it was |
| 2026-11-07 | claude | `lab-update` added: `src/workers/scheduled-lab-update.ts`, `src/lib/jobs/registry.ts` (its about), `tiers.ts`, `budgets.ts`; `test/lab-update.test.ts` passes | §3's count and tier table, §3i (new) and §4a's sleeping jobs; `last_verified` left as it was |
| 2026-11-07 | claude | `lab-update`'s first live install: the `vps-lab-update` row (`skipped` at 05:45, `running` at 06:00, `succeeded` at 06:05 UTC) and its two `vps_app_deploy` rows by `system`, read through the Cloudflare D1 connector; the server's own log of the install read by the server session. The rest of §3i not re-read | §3i, "First live install"; `last_verified` left as it was |
| 2026-11-29 | claude | `heartbeat-watchdog` became the one runner of cf-astro's heartbeat (§3a): `src/workers/scheduled-heartbeat-watchdog.ts` (interval 60, no fallback report), `registry.ts` (about), `tiers.ts`, `budgets.ts` (re-measured); `test/heartbeat-watchdog.test.ts`, `test/jobs-budget.test.ts`, `test/cron-contract.test.ts` pass | The job's first hourly runs in production after the server job is retired; `last_verified` left as it was |
| 2026-11-06 | claude | `bot-weekly` added: `src/workers/scheduled-bot-weekly.ts`, `src/lib/jobs/registry.ts` (its about and gate), `tiers.ts`, `budgets.ts`; `test/bot-weekly-email.test.ts` and `test/jobs-budget.test.ts` pass | §3's count and tier table, §3h (new) and §4a's sleeping jobs; `last_verified` left as it was |
| 2026-11-06 | claude | `bot-flags` added: `src/workers/scheduled-bot-flags.ts`, `src/lib/jobs/registry.ts` (its about and gate), `tiers.ts`, `budgets.ts`; `test/bot-flags-email.test.ts` and `test/jobs-budget.test.ts` pass (off: skipped, no query; a run that emails 1 query, 1 read, 1 written); jobs counted in `registry.ts` (19) | §3's count and tier table, §3g (new), §4a's sleeping jobs. Not re-checked: the rest of the document; not checked live (not deployed when written, and switched off) |
| 2026-10-24 | claude | `log-scan` added: `src/workers/scheduled-log-scan.ts`, `src/lib/health/logscan.ts`, `src/lib/jobs/registry.ts` (its about), `tiers.ts`, `budgets.ts`; `test/log-scan.test.ts` and `test/jobs-budget.test.ts` pass (idle 0 queries; a scan 1 query, 2 read, 3 written); jobs counted in `registry.ts` (18) | §3's count and tier table, §3f (new), §4a's sleeping jobs, §5's line and §7's lease note. Not re-checked: the rest of the document; not checked live (not deployed when written, and Cloudflare refuses the scan until the token has its permission) |
| 2026-10-24 | claude | §3b's log level against `src/workers/scheduled-email-api-sweep.ts`; `test/email-api-sweep.test.ts` passes (a passing failure logs a warning, the reporting run an error) | The one sentence. Not checked live (not deployed when written) |
| 2026-10-23 | claude | §3b's failure reporting against `src/workers/scheduled-email-api-sweep.ts` and `reportIfPersistent` in `src/lib/observability.ts`; §3c's last sign-in read against `src/workers/scheduled-unused-accounts.ts` and `src/lib/dal/LoginLogRepository.ts`; `test/email-api-sweep.test.ts`, `test/observability-cooldown.test.ts` and `test/hot-query-plans.test.ts` pass; the query plan and its 7 rows for 7 accounts read through the D1 connector | The two paragraphs. The rest of the document not re-read; not checked live (not deployed when written) |
| 2026-10-22 | claude | §5's `runLast` paragraph corrected: the 21:00 UTC run of 2026-10-21 after it still timed out (system_test_results, D1 connector) | The paragraph only |
| 2026-10-21 | claude | §5's `runLast` paragraph against `src/lib/jobs/dispatch.ts` and `src/lib/jobs/registry.ts`; `test/jobs-cron-dispatch.test.ts` passes (a `runLast` job starts after the others finish; only `health-checks` carries it) | The paragraph. The rest of the document not re-read; the live tick after the push read from System health's results |
| 2026-10-17 | claude | Part 3D: §5's `health-checks` note against `src/lib/health/catalog.ts` (29 checks, two of them new), `src/lib/health/state.ts` (`MAX_PER_TICK` nine) and `src/lib/jobs/budgets.ts`; `test/jobs-budget.test.ts` passes (first run 30 queries, 60 read, 3 written; usual run 2 queries, 1 read, 1 written; costliest, nine checks, 31 queries, 422 read, 42 written, inside the budget of 612 and 57, kept); the calls a run and a day counted from the code | The note. The rest of the document not re-read; not checked live (not deployed when written) |
| 2026-10-17 | claude | Part 3 settings: `HEALTH_CHECKS_KEYS` and `nextAt` in `src/workers/scheduled-health-checks.ts`, `isPaused` in `src/lib/health/config.ts`; `test/system-health-settings.test.ts` passes | §3e's gate-key paragraph matches the code; the rest of the document not re-read |
| 2026-10-17 | claude | Part 2B: `src/workers/scheduled-health-checks.ts`, `src/lib/health/state.ts` (`placeNew`, `advanceDue`, the run order), `src/lib/health/catalog.ts`, `src/lib/jobs/budgets.ts`; `test/system-health-state.test.ts` (placing from the live state's last runs, pauses), `test/health-checks-job.test.ts` and `test/jobs-budget.test.ts` pass (first run 28 queries, 56 read, 3 written; usual run 2 queries, 1 read, 1 written; costliest 23 queries, 408 read, 38 written); `backup_runs` (48 rows) and `sync_outbox` (empty) counted in production through the D1 connector | §3e and §5's `health-checks` note. Not re-checked: the rest of the document; not checked live (not deployed when written) |
| 2026-10-17 | claude | `health-checks` added: `src/workers/scheduled-health-checks.ts`, `src/lib/health/state.ts`, `src/lib/health/run.ts`, `src/lib/jobs/registry.ts` (its about), `tiers.ts`, `budgets.ts`; `test/health-checks-job.test.ts`, `test/system-health-state.test.ts` and `test/jobs-budget.test.ts` pass (first run 16 queries, 32 read, 3 written; usual run 2 queries, 1 read, 1 written; costliest 13 queries, 249 read, 30 written); the two heavy queries run read-only in production through the D1 connector (135 and 101 rows read); jobs counted in `registry.ts` (17) | §3's count, tier table and reason, §3e (new), §4a's note, §5's line and §7's lease note. Not re-checked: the rest of the document; not checked live (not deployed when written) |
| 2026-10-16 | claude | `audit-seal` added: `src/workers/scheduled-audit-seal.ts`, `src/lib/audit-seal/`, `src/lib/jobs/registry.ts` (its about), `tiers.ts`, `budgets.ts`; `test/audit-seal.test.ts` and `test/jobs-budget.test.ts` pass; jobs counted in `registry.ts` (16) | §3's count, tier table and reason, §3d (new), §4a's sleeping jobs, §5's line and §7's lease note. Not re-checked: the rest of the document; not checked live (not deployed when written) |
| 2026-10-16 | claude | The access review reminder added to `access-change-summary`: `src/workers/scheduled-access-review.ts`, `src/lib/access-review/store.ts`, `AuditLogRepository.getLatestTargetRow`, `src/lib/jobs/registry.ts` (its about), `budgets.ts`; `test/access-review.test.ts` (the window, a week later, after a sign-off) and `test/jobs-budget.test.ts` pass | §3c's new paragraph and §5's line. Not re-checked: the rest of the document; not checked live (not deployed when written) |
| 2026-10-16 | claude | The check of accounts nobody uses added to `access-change-summary`: `src/workers/scheduled-unused-accounts.ts`, `src/lib/unused-accounts.ts`, `src/lib/jobs/registry.ts` (its about), `budgets.ts`; `test/unused-accounts.test.ts` (the window, off, a repeat run, a failed send) and `test/jobs-budget.test.ts` pass; the live `admin_login_logs` row count and each account's last sign-in read through the D1 connector | §3c's new paragraph and §5's line. Not re-checked: the rest of the document; not checked live (not deployed when written) |
| 2026-10-16 | claude | The monthly clean-up added to `access-change-summary`: `src/workers/scheduled-access-summary.ts` (`clearEndedSettings`), `PageRegistryRepository.deleteEndedBefore`, `src/lib/jobs/registry.ts` (its about now says it deletes), `budgets.ts`; `test/ended-settings-cleanup.test.ts` and `test/jobs-budget.test.ts` pass; a first-week run measured with a fixed date; the live row count read through the D1 connector | §3c's new paragraph and §5's line. Not re-checked: the rest of the document; not checked live (not deployed when written) |
| 2026-10-15 | claude | `access-change-summary` added: `src/workers/scheduled-access-summary.ts`, `src/lib/access-changes/notify.ts`, `src/lib/jobs/registry.ts`, `tiers.ts`, `budgets.ts`; `test/jobs-budget.test.ts` measured 3 queries, 1 row read, 0 written on an idle run; `test/access-changes.test.ts` (the window, the mark, the 50-row limit, a refused send) | §3: 15 jobs (13+2), the tier table and why it is deferrable; §3c added; §4a: five jobs sleep; §5: its cost; §7: thirteen five-minute jobs without a lease. Not re-checked: §1, §2, §4, §6, the rest of §7; not checked live (not deployed when written) |
| 2026-10-10 | claude | `email-api-sweep` added: `src/workers/scheduled-email-api-sweep.ts`, `src/lib/email-console.ts` (`sweepEmailApi`, the system actor), `src/lib/jobs/registry.ts`, `tiers.ts`, `budgets.ts`; cf-email-consumer's Console sweep route read; `test/email-api-sweep.test.ts` (0 D1 queries on the configured path); `npm run verify` | §3: 14 jobs (12+2), the tier table and why it is essential; §3b added; §4a: four jobs sleep; §5: its invocation cost; §7: twelve five-minute jobs without a lease. Not re-checked: §1, §2, §4, §6, the rest of §7; not checked live (not deployed when written) |
| 2026-10-10 | claude | §3a only: cf-astro's `consent-heartbeat.yml` (schedule removed, by hand only) and its run history through the GitHub API (runs 595 to 604 failed on Cloudflare's challenge) | §3a: GitHub is no longer a scheduled runner. Not re-checked: everything else |
| 2026-10-09 | claude | Page rebuilt: `src/lib/jobs/registry.ts` (`about`, `TRIGGERS`), `cron-expr.ts`, `schedule.ts`, `check.ts`, `health.ts`, `history.ts`, `read-model.ts`, the two new routes and `src/components/admin/cron/`; Cloudflare's Analytics Engine SQL reference read for `toStartOfInterval` and `_sample_interval`; `test/cron-expr.test.ts`, `cron-schedule.test.ts`, `cron-health-history.test.ts`, `cron-status-view.test.ts`, `cron-api.test.ts`, `cron-contract.test.ts`; `npm run verify` | §1: Check, History, Live, Measure now, Refresh's cost. §4a: Throttled, the catalog sentence. §5: the page's own cost. §7 rewritten for the cards, the details panel, the hour strip, next from `decideJobRun`, last per outcome, UTC times. Not checked: the new hourly and seven-day Analytics Engine statements against the live dataset (no token in this session; the hourly one falls back to the old query if refused), and the page in a browser. Not re-checked: §2, §3, §3a, §4, §6 |
| 2026-10-07 | claude | `heartbeat-watchdog` added: `src/workers/scheduled-heartbeat-watchdog.ts`, `src/lib/jobs/registry.ts`, `tiers.ts`, `budgets.ts`, `scripts/lib/cron-catalog.mjs` (deleted 2026-10-09); cf-astro's heartbeat module read (its src/lib/heartbeat.ts, uncommitted, built in parallel) for the `heartbeat-last-run` row it writes; `test/heartbeat-watchdog.test.ts`, `test/jobs-budget.test.ts`; `npm run verify` | §3: 13 jobs (11+2), the tier table and the reason it is essential; §3a added; §4a: three jobs sleep; §5: its invocation and read cost; §7: eleven five-minute jobs without a lease. The catalog entry reaches the page only after a re-seed (`node scripts/seed_cron_control.mjs --apply --remote`). Not re-checked: §1, §2, §4, §6, the rest of §7; not checked live (nothing deployed) |
| 2026-10-07 | claude | Review of the unreleased 2026-10-04 change: `src/lib/jobs/control.ts`, `runJob.ts`, `CronControlRepository.ts`, `src/workers/scheduled-storage-notifications.ts`, `scheduled-usage-probe.ts`, `src/lib/blog/publish-scheduled.ts`, `src/pages/api/cron/state.ts` and `config.ts`; `npm run verify` | §4a: the own-gate bullet and the wake's `clockRev`. §5: the read and write figures corrected (writes a range, not "about 96"), the `clockRev` paragraph added. §7's lease note no longer describes `redis-ttl-hygiene` as current. Not re-checked: §1 to §4, §6, the rest of §7 |
| 2026-10-04 | claude | Read-only D1 query of the live `cron-control` row (rev 459 and earlier rev 455); `src/lib/jobs/control.ts`, `runJob.ts`, `dispatch.ts`, `registry.ts`; `npm run verify` | §4a added (next due times, sleeps, wakes, the minute of slack, the tick-start stamp, `skipped` stamped). §1's live-throttle note, §3's job count (12) and tier table, and §5's write and invocation figures updated. Found live: `lastRunAt` stamped 47 s into the minute and a 15-minute throttle running every 20 minutes; `booking-outbox-poke` throttled with no `lastRunAt`. Not re-checked: §2, §4, §6, §7 |
| 2026-09-27 | claude | Trigger events pasted by the owner (`*/5` and Sunday both `exceededCpu`, `cpuTimeMs` 10); live `cron-control` row (rev 303) and `cf-audit-last-synced` / `backup:status.lastTickAt`, both stopped at 2026-09-26 22:45 UTC; `npm run verify` | Each due job now runs in its own invocation through `JobRunner` (§5); held-back jobs cost no invocation. `runCronBatch` removed; the §3 and §5 references now name `dispatchCronJobs`. Not re-checked: §1, §2, §4, §7 |
| 2026-09-23 | claude | Chunk CB-2: `backup-tick` registered (`src/lib/jobs/registry.ts`), tier `essential`, budget 10/10 measured 0 queries on the configured path (`test/jobs-budget.test.ts`); catalog entry added to `scripts/lib/cron-catalog.mjs` — **reaches the page only after the owner re-seeds** (`node scripts/seed_cron_control.mjs --apply --remote`) | 12 jobs (10+2). Until the re-seed, the row shows the job by id |
| 2026-09-21 | claude | **First pass made against the page as it actually renders.** The components were mounted in headless Chromium with a fixture payload and the real stylesheet, and read at 1440px and 390px | Found what three rounds of source review had not: ~1200px of dead space in every row, a red 82%-full bar on a healthy system, a card headlining its own configuration, section descriptions stranded at the far right, a status pill stretched to the width of a text input, and failure counts invisible on mobile. All fixed. Note for anyone repeating this: the page needs no server — a Vite build with `@tailwindcss/vite`, an alias for `@`, and a stubbed `fetch` on `/api/cron` renders the real components faithfully |
| 2026-09-21 | claude | Run-console defects found from an owner's screenshot, verified by `npm run verify` (1075/1075) | The trace panel rendered before any run existed, so the dialog sat permanently at "Streaming execution trace from worker…" — a request that had not been made. It now appears only once a run starts, and its empty states key off running/finished. The catalog title **Failed sign-in monitor** was ambiguous (it reads as a monitor that has failed) and is now **Rejected sign-in monitor** — a re-seed is needed for that to reach production |
| 2026-09-21 | claude | UI and interaction pass after the owner reported the page confusing **on screen**, verified by `npm run verify` (1075/1075) | Row collapses to name/status/failures with detail behind a disclosure; pause and throttle merge into one Manage panel with one Save; three per-row buttons become one, with what the viewer lacks stated in words; the access line appears only when something is missing; auto-refresh moves beside the freshness it governs; the run dialog's confirm reads **Start run**. Still unverified in a browser at the time of writing |
| 2026-09-21 | claude | Closed CR-1, verified by `npm run verify` (1075/1075 tests) | Jobs log through `JobContext.log` instead of `console.*`: 46 call sites migrated across the six `scheduled-*.ts` handlers, ratchet A4 fell 420 → 374 by exactly that count. The manual-run console interleaves those lines with the D1 trace in arrival order. `console` is never patched — the reasoning is in `src/lib/jobs/job-log.ts` |
| 2026-09-20 | claude | Phases 2 and 3 of the improvement plan, verified by `npm run verify` (1071/1071 tests) | Run counts split into ticks/ran/failed; failures badged, bannered and filterable; the real cron expression carried from the registry and pinned against `wrangler.toml`; last-run and next-tick per row; freshness line, permission-free Refresh and opt-in auto-refresh; controls disabled-with-reason plus a "Your access" summary; a per-job throttle UI; a halt that can expire; a job filter and `?job=` deep link; and Run now confirms with an optional reason. No browser check — program principle 11 |
| 2026-09-20 | claude | Phase 1 of the improvement plan, verified by `npm run verify` (1047/1047 tests) | A pause/resume no longer erases `intervalMinutes`; `stampIntervalClocks` keeps `rev` so the dashboard's compare-and-swap token survives an hourly stamp; forced probes are floored at 60 s, audited as `cron_sync` and attributed to the actor; `GET /api/cron` and `POST /api/cron/sync` now share one read model; `asset-cleanup` and `staff-storage-reconcile` take a 900 s lease; the stale cost, lease and "compile error" comments are corrected and the empty `FIFTEEN_MIN_JOBS` export is gone |
| 2026-09-20 | claude | Phase 0 of the improvement plan: live D1 re-read of `admin_pages`, `admin_page_overrides` and `admin_audit_log`; Gate D traced through `src/pages/api/users/access.ts` | `#trigger`/`#configure` were ungrantable by the owner and are moved to the `owner` baseline by `0056`; `denyCron` and the page's capability flags now fail closed on a missing registry row; the Sync button is gated on `#trigger` with a permission-free Refresh beside it. Live: 4 registry rows active, **no cron override exists**, and the audit table holds 2 `cron_trigger` rows and no `cron_pause`/`cron_resume`/`config_change` at all — the two live pauses were written by the seed script and have no provenance |
| 2026-09-19 | claude | Re-derived the whole document against HEAD `a9dd974` and the live control row | `a9dd974` (2026-09-17) shipped a query-trace console, skeleton loading, `POST /api/cron/sync` and raw/per-database usage counts with no doc update; the lease, cost, interval, label and D-4 claims were all wrong and are corrected above. Live control row: `gsc-sync` off, `pagespeed-sync` off, **`blog-scheduled-publish` on**, `cron-usage-probe` on with `intervalMinutes 60` |
| 2026-09-16 | claude | Seeded the control document in production, then read `madagascar_analytics` across the seed boundary | `gsc-sync`, `pagespeed-sync` and `blog-scheduled-publish` moved from `ran` to `disabled`; every essential job continued to run; `cron-usage-probe` began reporting. *(Corrected 2026-09-19: `blog-scheduled-publish` was later resumed and is `on` in the live control row — only the two `idle` jobs remain paused.)* |
| 2026-09-16 | claude | D1 query on `admin_portal_settings` | Control document at rev 2, `updated_by: cron-usage-probe`, usage 0.176% reads / 0.179% writes at 13:05:20Z |
| 2026-09-16 | claude | D1 query on `admin_pages` | Four rows at `sort_order` 85-88 with the intended roles, icons and `parent_path` |
| 2026-09-16 | claude | D1 query on the control document after the interval fix | `rev` 3, `updated_by: cron-tick`, `cron-usage-probe.lastRunAt` written — the clock `decideJobRun` throttles against. Before this fix nothing wrote it, so `intervalMinutes` rendered as configurable and could never fire; found from production telemetry, not from a test |
| — | owner | Browser check at `/dashboard/cron` | **Pending** — the agent does not open browsers (program principle 11) |

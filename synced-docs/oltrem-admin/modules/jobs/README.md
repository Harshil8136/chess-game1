# @oltrem/jobs

Scheduled jobs, under Admin in the sidebar, always on: a switched-off part's jobs show as **Off**.
There is no list to keep: modules declare jobs on their manifests (`jobs: [{ id, every, summary,
run, idle?, check?, title? }]`), `@oltrem/core-jobs` runs them on the tick, and this module reads
the same manifests and the scheduler's table, so a new module's jobs show the moment it deploys. A
job's name is its `title`, else its summary's first clause.

## Using it

```ts
const scheduledJobs = createJobsModule<Env>({
  bindings: (env) => ({ db: env.DB }),
  scheduler: () => scheduler, // made after the modules it reads
  modules: () => modules, // every mounted module, a switched-off part's too
  off: partsOff, // the Features page's switches
});
const modules = [iam.module, /* ... */ withPages(scheduledJobs.module, jobsPages)];
const scheduler = createScheduler<Env>({ bindings: (env) => ({ db: env.DB }), modules });
```

It stands on IAM and the scheduler's `list`, `runSoon`, `runNow`, `setPaused` and `standDown`, and
adds no binding, secret, variable, table or job (migration `0094` adds `paused_until` to the
scheduler's table).

Three capabilities on bit plane 33, read at the company: `jobs.read` (every view, **Check for
work**), `jobs.run` (**Run now**, **Run soon**, Status's **Check again now**) and `jobs.manage`
(admin, fresh sign-in: **Pause** for an hour, a day, a week or until resumed, **Resume**). Owner and
Vendor hold all three by their floors. Missing buttons are explained once, in words; a job's
**Access** tab lists the three.

## The pages

| Path | Shows |
|---|---|
| `/jobs` | A departures board (`board.ts`, `board-view.tsx`): one sentence on how the jobs run (`verdict`: held back, failed, late, else all on time; who may run jobs gets **Run it again** there), 24 hours as cells (`lanes`: a lane for each busy part and one for the daily jobs, more jobs darker, a failure red, outlined to come from the schedule but never for a job that sleeps until work comes, blank before the first run; six hours each way on a phone; a lane opens its part), search, then the views **Up next** (the default, `?by=` empty), **By part** (the filter of All parts lives here; one card grouped by part, each head its name and a count pill) and **Problems N** (`?by=problems`). Up next: Overdue, Next hour (with the `data-count-to` countdown) and Later today, six rows each and the rest folded and a closed "N off" row (parts off or jobs paused). A row has a short title (`titles.ts`, else the job's `title`), pace and last run, 12 hour cells, the next run (an idle job's reads "in 6 h, or when work comes"). **More**: Pause all, Resume all. `?view=history`: the newest 50 changes by hand. The sentence, hours and views are one live block, refreshed every 300 s from `/jobs?part=rows` |
| `/jobs?job=<id>` | The job's sheet over the list (a native dialog drawn on the server; `/ui/jobs.js` makes it modal; Esc, R, P): Run now, Run soon, Pause or Resume, **More** (Check for work, Copy link, Open in Audit log), four insights, the last 20 runs (a failed one opens to its error), what it does and touches, changes by hand. `/jobs/:id` redirects here; its forms post there and answer on the sheet |

Statuses, in order: **Off** (part off), **Paused** (and when it resumes), **Failing** (not while it
runs), **On hold**
(due while a free-plan budget is past its pause line), **Running**, **Overdue** (15 minutes
past due, an hour for a first run; all late makes **Next tick** read **Stopped**), **Idle**, **Active**.
**Next tick** counts to the next even minute. `src/words.ts` words every cell, and the tests pin each sentence.

## The routes

Under `/api/jobs`:

| Route | Needs | What it does |
|---|---|---|
| `GET /` | `jobs.read` | Every job (part, name, schedule, idle pace, last run, 24 hours, paused until or off, has a check), the flows, `standDown`, the server's time, whether the person may run and pause |
| `GET /history` | `jobs.read` | The newest 50 changes by hand, from the audit log |
| `GET /:id` | `jobs.read` | One job and its newest `ACTIVITY_ROWS` (20) changes |
| `GET /:id/check` | `jobs.read` | What waits, as `waiting`, running nothing; `KIT-E-0404` without a check |
| `POST /:id/run-now` | `jobs.run` | Runs it in the request under the tick's lease (`busy` while held), schedule kept; answers outcome, time, queries |
| `POST /:id/run` | `jobs.run` | Due now: the next tick runs it |
| `POST /:id/pause`, `/resume` | `jobs.manage` | `for` `1h`, `1d` or `7d`, else until resumed (the first tick past the end resumes it) |
| `POST /pause-all`, `/resume-all` | `jobs.manage` | Every running job paused (`paused`), or every paused one resumed (`resumed`), each audited alone |

Each takes an optional `note` (`NOTE_LENGTH` 200, longer refused) kept in the audit row. A run is
refused with `KIT-E-4201` (block `4200`–`4299`) while its part is off. Audited: `jobs.run-now` (with
outcome, time, queries), `jobs.run`, `jobs.pause`, `jobs.resume`, the job's id as target; history
also reads the older `developer.job-run`, `.job-pause`, `.job-resume` rows.

**Cost.** The list is one read of the columns it shows (not the last error, not the ring) and the switches; a job's sheet reads one row by id; a run keeps its place in the row's `recent` ring (the last 20, under 4 KB, migration 0187) in the UPDATE it already makes. History
add one indexed audit read each; nothing is written by looking. **Health**: `jobs.runs` (lane
`jobs`) warns for late jobs, jobs whose last run failed and jobs paused by hand, skipping
switched-off ones.

Not built: a throttle and a run whose log streams to the page; **Run now** answers once the run
ends, within the free plan's CPU.

## Tests

| File | Covers |
|---|---|
| `test/jobs.test.ts` | The manifest; capabilities; every job listed by part; a failed run, run soon, pause and resume read back as activity; run now and its permission; a timed pause ending; pause all and resume all; a switched-off part; the status order, last and next run, schedules in words |
| `test/pages.test.ts` | the grouped list, its filter and fragment; the sheet, its forms and the redirect; History; the Why notes |

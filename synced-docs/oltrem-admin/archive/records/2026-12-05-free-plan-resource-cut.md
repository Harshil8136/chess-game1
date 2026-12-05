---
title: "The free plan's daily allowances: fewer rows read and written, an idle minute that costs nothing"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [packages/core-jobs/src/scheduler.ts, packages/core-jobs/src/flows.ts, packages/core-http/src/worker.ts, modules/github/migrations/0116_github_newest.sql, modules/alerts/migrations/0117_alerts_open_newest.sql, modules/iam/src/reads.ts, modules/analytics/src/module.ts]
---

# The free plan's daily allowances: fewer rows read and written, an idle minute that costs nothing

**Changed.** The owner (2026-12-05): cut D1, KV, R2 and Worker use so the portal stays inside the
free plan as it grows. Measured on the live portal's own D1 query statistics over seven days (one
user): 222k rows read a day (4.4% of 5M), 2.65k written (2.7% of 100k), 2k Worker requests (1,440
of them the minute's tick), 1.7k KV reads, 7 KV writes, R2 nearly none. What the week's largest
costs were, and what changed:

| Cost a week | Before | Now |
|---|---|---|
| Home's three "newest deploy run" questions, 310k rows | every run kept read and sorted | three indexes (migration 0116), one row each |
| The open alerts list, 39k rows | every alert ever raised walked | an index of the open ones (migration 0117) |
| The roles list, 189k rows | a sort across roles counted each pair twice | sorted in the Worker: 251 rows to 131 in the test |
| The minute's due jobs, 98k rows, and ~1,400 KV reads a day | ten switched-off, stopped or retired jobs stayed due, read with the settings every minute | switched-off and retired ones parked a day ahead, the Parts page waking a part switched on; stopped ones passed by before the parts are asked; a tick with nothing to run asks no settings, plan or parts |
| Reports' counting job | every five minutes while the log grows, about ten rows a run | every quarter hour, hourly when idle: an idle day's job runs 454 to 379 |

Left for later (the owner's choice): Reports and Audit read the raw log for their whole range, the
growth risk with many users; daily totals would need a summary table.

**Checked.** `pnpm verify` (summary in the commit); tests for each index's query plan, the roles
rows read, parked and woken jobs, lazy parts reads. Not checked: the live figures after the fleet
deploys (P1420-P1421).

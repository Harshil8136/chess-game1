---
title: "Scheduled jobs: a job that misses its turn is Late, a stopped tick is named"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [modules/jobs/src/words.ts; modules/jobs/src/module.ts; modules/jobs/src/pages.tsx; the owner's message of 1 December, 00:23 UTC]
---

# Scheduled jobs: a job that misses its turn is Late, a stopped tick is named

**Changed.** A job that should run (not off, paused or running) and is more than 15 minutes past
due (`LATE_AFTER_MS`) reads **Late** in red, so it shows in Needs you with Run now. When every job
that should run is late, Overview's **Next tick** tile reads **Stopped** with how long since any
job ran and "Check the Worker's cron trigger". System status's `jobs.runs` check warns naming the
late jobs. **Why.** The owner asked each thread to do the most useful next work; the page could
not tell when the scheduler itself had stopped, the failure a monitoring page most needs to show.

**Before → after.**

| | Before | After |
|---|---|---|
| The cron trigger stops | every job still reads Active, Next tick counts down | jobs read Late, Next tick reads Stopped, System status warns |
| One job misses its turn | nothing shows | Late, in Needs you with Run now |

No table, route, setting or permission changed; nothing more is read.

**Checked.** The jobs tests (Late in the status order, its words, running and held back first, the
15-minute edge, the health warning and its clearing after a tick), the page test (Stopped with its
words, not shown when jobs run), the client template's health pin; `pnpm verify`; phone tests
P1140-P1141. Not checked on the live portal.

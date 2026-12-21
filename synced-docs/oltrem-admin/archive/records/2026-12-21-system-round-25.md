---
title: "System round 25, part 2: Status as a control room"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [round 25 spec SYSTEM-BUILD.md section 1, branch r17v2-home]
---

# System round 25, part 2: Status as a control room

**Changed.** Status (`packages/screens/src/health-board.tsx`, new `health-ring.tsx`,
`health-cause.tsx`, `health-setup.tsx`):
- The Cloudflare key's three paragraphs are one amber setup band (title, three numbered steps, one
  link each; stacked on a phone). It replaces `KeySteps`, which left pages.tsx.
- A hero card: an SVG ring (passed, needs a look, failed; the checks not run lately are the grey
  track) that draws in, a pulsing dot, the title, Check again and Copy the report.
- A cause card, once, when a check is not run lately: "+N checks" and Open Scheduled jobs.
- One card, "Every check, the last 30 days": a lane is a `<details>` button row, closed except the
  worst; it opens with a grid-rows transition to a line and a small button for each check. "Turn
  off X" moved to the lane's ⋯ menu. Cells fade in, 18 ms apart.
- The title, ring and AI report count from one place (`countsOf`).

**Why.** The owner's round 25 spec. **Shared.** The Usage tab and the System words were already
renamed in round 22; the figure strip is for Alerts and Jobs (next parts).

**Not built.** The overdue job names in the cause card: Status reads no job list, so it shows
"+N checks" only. A full "What to do" text per check: a line each now; the report holds the rest.
**Sheets.** Its rules are `/ui/hc.css` (8 KiB budget), a lazy sheet; app.css did not grow.
**Checked.** Tests in screens, core-ui and the template; `pnpm verify` (in the commit). P2952-P2957.

## Part 3: Scheduled jobs as a departures board

`modules/jobs/src/board.ts` and `board.tsx`: a figure strip (core-ui `FigureStrip`, new, shared with
Alerts), Up next, By part and Problems, 24-hour tracks (past marks from the list's day marks; rings
from the schedule), Overdue, Next hour and Later today with the first six rows and a fold, "N off",
and a side column. No new route or query. Rules: a new lazy sheet `/ui/jx.css` (7 KiB; app.css did
not grow). **Not as drawn.** The cells and track marks are hours, not single runs (the list carries
only day marks, not each job's ring); the side bars count hours a job ran, not runs. **Checked.**
Tests in modules/jobs; P2958-P2962.


## Part 4: Alerts as an incident inbox

`packages/screens/src/alerts-inbox.tsx` (new; `alerts.tsx` fell 1058 to 1008 lines): the Nobody-emailed
band, a Today card (core-ui `FigureStrip` and 24 hour bars, each alert once in the hour it was last
seen), one segmented row (Open, Mine, Unassigned, Resolved) with the search and a Filter menu
(`sev`, `kind`), groups by part, kind and title (×N), and a side panel (`?g=`). Resolve all N and
Assign to me use the existing `POST /alerts/bulk` (one query, `alerts.manage`, 100 ids at most), so
no new route. Rules: a new lazy sheet `/ui/ax.css` (8 KiB). **Not as drawn.** Each alert has its
own key, so a group folds by part, kind and title; ticks mark each alert's first and last time (no
per-occurrence rows); "Person" is the part. Test changes: the page test's "Times shown in" line now
reads the Today card. **Checked.** New alerts-inbox tests; P2963-P2967.

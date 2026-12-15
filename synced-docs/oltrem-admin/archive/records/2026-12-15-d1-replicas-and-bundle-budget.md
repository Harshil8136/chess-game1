---
title: "Pages read from the nearest database copy; browser files held to a budget"
status: record
owner: vendor
last_verified: 2026-12-15
sources: [this commit]
---

# Pages read from the nearest database copy; browser files held to a budget

**Changed.** Every request to a deployed portal reads through one D1 session (core-http `readNearest`, wired in the template; the local portal keeps one copy and its query counts): a page view
from the nearest replica, or one as new as its bookmark cookie; a change or a `/hooks/` call from
the main copy first, so a revoked key is never read late. Ticks and queues keep the main copy. The
fleet switches read replication on for each portal after a good release (`ensureReplicas`). The
public booking form's rate limit reads only that day's guest rows (migration 0180, a partial
index). The size gate also holds each browser file the Worker serves to a budget in KiB, and a
file that shrank must lower its budget, so a cut is kept.
**Why.** The owner's D1 plan picks of 2026-12-15 ("batches 1 to 4", "read replicas on all
portals") and his lean-foundation brief (a bundle budget that fails when the entry script grows).
People are in Canada, Mexico and India; the database lives in eastern North America.

```mermaid
flowchart LR
  A[Before: every read crosses to one region] --> B[India and Mexico wait each trip]
  C[After: page reads from the nearest copy] --> D[Writes and hooks still at the main copy]
```

**Before → after.** Replication off, no sessions → sessions on every request, replication on per
portal. Rows billed are the same; the waiting drops. The booking rate limit read every guest booking a page ever had → one
day's. Browser files: /ui/app.js 144 KiB (44.5 compressed), app.css 279, replay.js 277,
doc-editor.js 29, scan.js 2, each now a budget. Live usage before (14 Dec): 54,909 rows read,
2,396 written, 1,599 invocations (1,439 the every-minute cron).
**Checked.** Replicas tests on real D1, fleet tests (one PUT when off), the booking plan uses
the new index, size tests, `pnpm verify`.
**Not done.** The page-load numbers per country are measured after release. Audit report indexes
wait for the redesign's audit work; the idle cron tick and lazy scripts are the redesign's.

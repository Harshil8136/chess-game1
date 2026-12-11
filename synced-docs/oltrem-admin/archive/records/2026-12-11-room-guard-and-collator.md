---
title: "Room guard for the 500 MB database limit, and the AI door's first call 5 ms lighter"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [this commit]
---

# Room guard for the 500 MB database limit, and the AI door's first call 5 ms lighter

**Changed.** A module may declare `archive` tables (core-module `ArchiveTable`). A new System status
job, `health.archive`, wired to the portal's one bucket, moves their oldest rows past `keepDays`
into `archive/<table>/<group>/<first key>.json` once the database is at 70% of its plan's limit
(350 MB on the free plan): the file is written first, then exactly those keys are deleted. Under
the line it reads no rows, once a day. A table that can hold personal data must name a group and
answer privacy requests; `archivedRows` reads a group back, `forgetArchived` erases it. The job is
exempt from the budget pause and waits while today's writes are past half. Separately, iam's
compiled access and the providers list sort ids by code point instead of `localeCompare`.
**Why.** The owner asked for a guard before any portal nears D1's 500 MB, for all portals at
once, with no second database (R-09); and CPU per request is the plan's one tight limit.

```mermaid
flowchart LR
  A[Before: database grows to 500 MB] --> B[Writes refused]
  C[After: 70% reached] --> D[health.archive: old rows to the bucket] --> E[Room again]
```

**Before → after.** No guard (a warning at 80%) → old declared rows move from 70%. The first
`localeCompare` in a fresh Worker copy loads the collator (8 to 10 ms in Node): the AI door's
first call fell from 27.7 to 22.3 ms of CPU locally (compileAccess 8.0 → 2.1 ms). Live, the AI
door was 80% of the portal's CPU on 10 to 11 December (296 calls, median 22 ms).

**Checked.** New tests: core-module `archive.test.ts`, core-health `room.test.ts` (real D1 and
R2), iam `costs.test.ts` code-point order (fails with `localeCompare`). `pnpm verify` summary in
the commit. Not checked: a live portal past 350 MB (the largest is 4.8 MB). No module declares a
table yet; the CRM's activity tables are its own thread's to declare.

---
title: "CRM phase 0: room measured, and a storage meter on Status"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [this commit; the CRM plan of 2026-12-04, approved by the owner]
---

# CRM phase 0: room measured, and a storage meter on Status

**Changed.** Status shows a Storage meter: how full the portal's one database is, of the 500 MB the
free plan allows (10 GB on Workers Paid), with where to move up once past its warning. The size
budget now warns at 80% (400 MB, the CRM plan's line) instead of 60%; it still pauses the jobs at
90%. **Why.** The CRM keeps every table in the client's one database (the owner's choice), so its
room decides when a client moves up.

**Before → after.**

| Measured on this computer, 4 Dec | Before the CRM | Room left |
|---|---|---|
| Worker startup (`check-size`) | 132 ms, 92 ms with no add-on | budget 500 ms; Cloudflare stops at 1,000 ms |
| Worker size | 3,898 KiB | 64 MiB |
| An idle portal's job runs in 25 hours (`worker.test.ts`) | 454 | pin 455: about 1,400 rows written a day, 1.4% of the 100,000 |

No budget is raised: the CRM's first phases add no job (its background work rides the existing
tick, D-03), and the startup has room for them.

**Checked.** `pnpm verify` green; the meter's words and its place above the budgets in
`no-wasted-room.test.ts`; phone test P1390. Not checked: a database past 400 MB.

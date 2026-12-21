---
title: "Time clock: breaks, overtime and billable hours"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit]
---

# Time clock: breaks, overtime and billable hours

**Changed.** A stretch of time now holds `break_minutes`, `billable` and `client` (migration
`0199`, three added columns). Clock out takes an optional break; adding and fixing hours take break,
billable and client, and a fix that leaves one out keeps what the stretch had. The break comes out
of the minutes worked (never below 0) and cannot be longer than the stretch (`KIT-E-3505`). The
week's totals per person gain regular, overtime and billable minutes: the part of a day above the
day's cap is overtime, then the regular minutes of the week above the week's cap. The rule is the
setting `timeclock.overtime` (hours a day and a week, 0 is no limit; default 0 and 44, Ontario),
read through the settings reader the client hands in as `config`. The calculation is
`overtime.ts`, a pure file with its own tests; the download appends Break minutes, Billable and
Client.
**Why.** The owner's 21 Dec ask for best-in-class features: Homebase, Clockify and Deputy all take
breaks off the hours, count overtime and mark billable time.

**Before → after.** Hours were end minus start, with no break, no overtime and no client → hours net
of breaks, overtime named by the company's own rule, and billable time per person.

**Checked.** Module tests on real D1 (break at clock-out and too long, add and fix with extras,
overtime under two rules, the download), unit tests of the calculation, the shape and docs gates.
Phone tests P2610-P2614 not yet run.

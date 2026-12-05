---
title: "Clients get kit updates once a day; the test portal on every push"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [packages/cli/src/fleet.ts, packages/cli/src/choices.ts, packages/cli/src/main.ts]
---

# Clients get kit updates once a day; the test portal on every push

**Changed.** The fleet releases a client's portal at most once every 20 hours (`fleet_released_at`
in its `oltrem_meta`); test portals in `OLTREM_FLEET_FIRST` still get every push, and
`[release now]` in the pushed commit's message releases every client at once. The owner picked
"Daily, test portal on every push" (2026-12-05). **Why.** The kit was pushed about 15 times a day;
releasing every client on every push would spend the Vendor's 3,000 free build minutes a month at
about eight clients (370 builds from 11 Nov to 4 Dec, about a minute per portal).

**Before → after.** Every push released every client → every push releases the test portals; a
client waits until 20 hours after its last release, and the next run brings it the day's pushes.

**Checked.** `pnpm verify` green before the push; a fleet test covers the wait, the test portal
and `[release now]`. Not checked: a live day of runs (the next push shows `waiting` for skeyur's
portal once it has been released after this change).

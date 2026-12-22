---
title: "Phone tests owed: releases, checks and jobs (moved 2026-12-21)"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [docs/phone-tests-system.md, which held these lines until 2026-12-21]
---

# Phone tests owed: releases, checks and jobs (moved 2026-12-21)

> **In plain words.** The phone tests of the release button, System tabs, health checks and jobs,
> moved here from [the living list](../../docs/phone-tests-system.md). They still run the same way.

From [record](../records/2026-12-21-release-every-6-hours.md):

| # | Open | You should see |
|---|---|---|
| P2640 | Test portal, Deployments | Release now button |
| P2641 | Release now | "Release started" |
| P2642 | Later | New fleet row |
| P2643 | Client portal | No button |
| P2644 | Release every 6 hours off | "paused" band |
| P2760 | System tabs | "Usage" where "Free plan" was; same page |
| P2761 | An empty list (Files, empty folder) | Its title no smaller than the text under it |

From [README](../../packages/core-health/docs/declaring-a-check.md#running-the-checks):

| # | Open | You should see |
|---|---|---|
| P2950 | Status, with a check the timer has not run lately | Grey "Not run lately", "N not run" on its lane; the title and Copy the report count the same |

From [README](../../modules/jobs/README.md#the-pages):

| # | Open | You should see |
|---|---|---|
| P2951 | Scheduled jobs, a five-minute job with nothing to do | "in 6 h, or when work comes", never a bare "in 6 h" |

From [record](../records/2026-12-11-servers-and-claude-sessions.md):

| # | Open | You should see |
|---|---|---|
| P1900 | Servers, Connect a server; run the line on a server | One line to copy; Waiting, then Connected with CPU, memory, disk |
| P1901 | Stop the agent for four minutes | A red Offline since band |
| P1902 | Choose services; Restart one; try SSH | Queued, then Done; SSH is refused |
| P1903 | Claude, New session; Stop; Remove | Working or Idle; each asks first |
| P1904 | Open /servers without access | "Contact your administrator" |
| P2020 | Settings, Company: type EUR, es-MX | The sample invoice changes with each key (beside the form on a computer, below it on a phone) |
| P2341 | Status, 390 px | A band: state, problem, "n of m checks pass", one Check again; no wrapped words |
| P2342 | Status | A row a lane: "n checks", 30 bars, dot and word, ⋯ |
| P2343 | Status, a lane with a problem | Open; each check has Fix, none Check again; ⋯ has both |
| P2345 | Free plan tab | Four cards; a figure like "109K of 5M rows" on one line |
| P2346 | Free plan, Today | "resets" in your zone; bars grey, amber or red past a line |
| P2347 | Free plan | A band: the closest budget and when measured |
| P2024 | Servers, Alerts | No new "A page failed in a browser" |
| P2056 | Audit log, 360 px; a bad link | Folded row opens its rows; a tap opens a sheet; Download if allowed; `/audit?module=Nope`: log, no error |
| P2301 | Scheduled jobs, 390 px | Plain figures; one card by part; a row: title, pace, 24 marks, next run; nothing wraps by word |
| P2302 | Search, filter, More | The list narrows; Pause all and Resume all ask first, not red |
| P2303 | Tap a job, or open /jobs/<id> | A sheet at /jobs?job=...; Back closes; Esc closes; no coloured top border |
| P2304 | In the sheet | Run now, Run soon, Pause, More work without a reload; four insights; last 20 runs |
| P2361 | Features, 390 px; switch a part off, Undo | One card, "n of m on", no chips; off at once; Undo returns it |
| P2362 | Two switches in a second; Customers off, Cancel, confirm | One Audit row; dialog lists what stops |
| P2363 | Search "zzz"; an off part | "No feature matches"; its extras greyed |
| P2364 | Status fix button | "Open Features" |
| P2321 | Integrations, Connected | Map with your logo at the hub, cards by job; a card opens the service |
| P2322 | A refused key | Amber "Sign in again", not green |
| P2323 | Browse | Search, kinds; elsewhere kinds link; no Stripe |
| P2324 | Browse, no free mark | Initials on brand colour |
| P2325 | A connection, 390 px | Name line, full sub line, state row; no one-word lines |
| P2326 | Band, light and dark | Text readable |
| P2327 | Overview | Plain figure row, no coloured borders |
| P2328 | Key tab | Added, who, last four, last check; no open form |
| P2329 | Replace key | One dialog; key checked on save |
| P2330 | Remove | Dialog names the key; red "Remove <name>" |
| P2331 | The one that sends | No Remove; says why |
| P2332 | Domain, Reports tabs | Only where the service has them |
| P2333 | Test tab | Result under the form |
| P2334 | Make it send, Take out | Plain buttons |
| P2335 | Tabs on a phone | No sideways page scroll |
| P2336 | Dark mode | Band, tabs readable |
| P2337 | Browse, Find from domain | Found services under Connected |
| P2381 | Dark mode | Graphite |
| P2382 | A client's mark | Initials only |
| P2383 | PNG mark upload | Colours follow it |
| P2384 | Palettes tab | 2 across |
| P2385 | A card's line | Ratios, no wrap |
| P2386 | A stepped palette | One line says so |
| P2387 | Allowed, list | Ticked saved |
| P2388 | Allowed, all | Saved |
| P2389 | Status colours | Readable |
| P3017 | Features, Scheduled jobs, Alerts, System status, Browse's filter; Settings at 390 | Amber "Off" and "Overdue" read clearly; info buttons, job and alert tabs and links press easily; "See every setting" sits by its heading |

From [README](../../packages/core-health/docs/declaring-a-check.md#running-the-checks):

| # | Open | You should see |
|---|---|---|
| P2950 | Status, with a check the timer has not run lately | Grey "Not run lately", "N not run" on its lane; the title and Copy the report count the same |

From [README](../../modules/jobs/README.md#the-pages):

| # | Open | You should see |
|---|---|---|
| P2951 | Scheduled jobs, a five-minute job with nothing to do | "in 6 h, or when work comes", never a bare "in 6 h" |

Moved from the living list on 22 December (Status and Free plan, owed):

| # | Open | You should see |
|---|---|---|
| P2341 | Status, 390 px | A band: state, problem, "n of m checks pass", one Check again; no wrapped words |
| P2342 | Status | A row a lane: "n checks", 30 bars, dot and word, ⋯ |
| P2343 | Status, a lane with a problem | Open; each check has Fix, none Check again; ⋯ has both |
| P2345 | Free plan tab | Four cards; a figure like "109K of 5M rows" on one line |
| P2346 | Free plan, Today | "resets" in your zone; bars grey, amber or red past a line |
| P2347 | Free plan | A band: the closest budget and when measured |

---
title: 'No flicker on a stuck tabs row or a fixed background; one word per state'
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/core-ui/src/theme.css, packages/screens/src/looks.ts, packages/screens/src/access.tsx, packages/screens/src/pages.tsx]
---

# No flicker on a stuck tabs row or a fixed background; one word per state

**Changed.** The owner (2026-12-04): "theme on bg is flickering" (a key's page, dark, about
1850 px), then "please cleanup errorful code and improve system design possible". Three
reviewers (code, phone and look, words) read the day's commits; what held is fixed here.

| | Before | Now |
|---|---|---|
| The tabs row from 1024 px | sticky, its background swapped to the card colour when the browser said it was stuck (`scroll-state`), a frame late and back and forth at a fractional display scale | sticky in every browser, always on the card colour (where the head's band already ends), no fade mask |
| Aurora and Sunrise backgrounds | `background-attachment: fixed`, repainted on every frame of a scroll | a layer fixed to the window (`.ui-canvas::before`, `isolation: isolate`), which the browser moves without repainting |
| A key made by hand, its head | the coding app's `</>` mark | the keys list's key mark on the same 52 px tile |

One state, one word, where the same state read two ways:

| Was | Now |
|---|---|
| On, Off (automations, webhooks, website protection, data, nightly backup, parts, files) | Enabled, Disabled (a switch itself still says On or Off) |
| OK, Need a look, Not run yet (checks) | Healthy, Warning, Not checked |
| Blocking (a check list) | Failing |
| Worked, Finished, Done, Looked, nothing to do | Succeeded, Idle |
| Waiting, Waiting for your answer | Pending, Awaiting your response |
| Problems, On the way (email) | Failed, In progress |
| Sends, Found, needs its key, Ready, Out of use (email services) | Active, Needs setup, Verified, Disabled |
| Holds, Broken (the audit chain) | Verified, Failed |
| Fixed (a time entry's section) | Corrected |

**Checked.** `pnpm verify` (summary in the commit). Tests: no `scroll-state` and the solid tabs
row; no look writes `background-attachment`; a key with no app leads with the key mark; tests
naming old words updated. Not checked: the flicker itself, which a headless browser cannot show
(P1380); a live portal (P1381).

**Left.** Backups still name two commands (the backup key, the monthly drill): no page does
those yet.

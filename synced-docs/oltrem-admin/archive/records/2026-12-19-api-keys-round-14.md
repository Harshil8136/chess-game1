---
title: "API keys redesign, round 14"
status: record
owner: vendor
last_verified: 2026-12-19
sources: [the owner's API-KEYS-BUILD (picker round 14), this commit]
---

# API keys redesign, round 14

**Changed.** The API keys pages were rebuilt from the owner's round 14 build: a list with status
chips, ticks and a floating bar; New key in three steps from six starting points; the secret
shown once with its setup; a key page with Overview, Access, Safety and limits, Requests, History
and Setup tabs; Rotate, Report a leak and Revoke dialogs. Under them the key system gained ranges
for every limit, address lists with `!` denies, presets and six safeguards, a clamp so a key never
gives more than it holds (14.4), a history read, request figures from Analytics Engine, GitHub
leak reports, keys cached in memory, an optional `KEY_PEPPER` and four limiter bindings for any
per-minute value. **Why.** The owner's build: every choice in it is his.

**Before → after.**

| | Before | After |
|---|---|---|
| Making a key | one long form | three steps, only the sections its role reaches |
| A key's page | five tabs, facts in tiles | six tabs; health grade; plain words beside every setting |
| Alerts | refusals and pauses | also near a cap, calls jumping (today over three times yesterday), a new network |
| Rotate | the old secret ends at a fixed time | an overlap of 0, 1, 24 or 168 hours, and End it now |

**Checked.** Every page at 390 and 1440 px, light and dark, on a local portal with made-up keys:
the New key steps never switched (the page's data reached its script escaped), the Overview failed
when calls were not measured, and the role's sections were not limited; all fixed, with tests.
`pnpm verify` green before the push; phone tests P2436-P2447. Not built: `keys_version` across
isolates (the cache lives 60 s), a jump baseline finer than a day, one batch for bulk changes.
`KEY_PEPPER` is not set: the owner sets it; GitHub's secret scanning registration is his step.

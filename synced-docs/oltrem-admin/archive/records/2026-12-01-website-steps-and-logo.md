---
title: "The Website tab: funnel steps for those who may change them, each board headed by its logo"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [this commit]
---

# The Website tab: funnel steps for those who may change them, each board headed by its logo

**Changed.** PostHog's funnel offers Pick or Change the steps only to someone holding
`connect.analytics.manage`; anyone else reads the funnel with a line on who can pick the steps.
Saving the steps comes back to the same app, not the first one. Each app's board is headed by its
own logo instead of a globe.
**Why.** The owner, 2026-12-01: each thread to do the next right work. A reader without the right
saw the button and a refusal after saving; and since 2026-11-28 the tab opens on the first app, so
a save landed on another app's board.
**Before → after.** `GET /api/analytics/web/:id` now answers `manage`; the steps form posts to
`?tab=website&app=<id>`, so the page returns there.
**Checked.** `pnpm verify`; phone tests P1135-P1137.

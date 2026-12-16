---
title: "Every page checked with axe in a real browser, weekly"
status: record
owner: vendor
last_verified: 2026-12-16
sources: [this commit]
---

# Every page checked with axe in a real browser, weekly

**Changed.** A new `axe` job in `.github/workflows/verify.yml`, weekly and by hand only, starts the
local portal and runs `scripts/a11y-axe.mjs`: it signs in as the Owner (the visual QA seed), opens
Home and every page Home links (80 at most) at 390 px, loads axe-core into each through Chrome's
DevTools protocol and fails on a serious or critical fault. No new dependency and nothing
downloaded: the runner's own Chrome and Node's own WebSocket. The seed now signs the Owner in
again after a fresh portal's first run (their first session predated their account).
**Fixed on the way.** A role's level chips that a person may not pick were faded below contrast;
they now say `aria-disabled`, which axe and screen readers read as not available (WCAG exempts
disabled controls from contrast). A list page's card of figures, which scrolls sideways on a phone
(Deals), now takes keyboard focus.
**Why.** The owner's lean-foundation brief of 2026-12-15 (an accessibility check in CI) and his
pick of 2026-12-16: axe in the weekly GitHub run, about five minutes a week.
**Checked.** Locally on a fresh portal: 80 pages, one serious fault (the chips), then on the latest main one more (the
figures), then none;
`node --test` for the page list, the grading and the workflow; `pnpm verify`.

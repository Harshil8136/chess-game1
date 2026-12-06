---
title: "Home: next step first, repeated alerts folded"
status: record
owner: vendor
last_verified: 2026-12-06
sources: [this commit]
---

# Home: next step first, repeated alerts folded

**Why.** The CRM review of 5 Dec found four faults on Home. Get started mixed done and open steps.
On a phone it began about 1,000 px down, under five near-identical "A sign-in of … was used from
another browser" rows. Those rows printed UTC alone. Hide sat apart from its heading.

**What changed.**

- Get started lists its open steps first. The done ones fold into one "N done" line that opens.
- Get started comes above Needs you while under half its steps are done.
- Needs you folds three or more untaken alerts of one kind (the key's first two parts) and
  severity into one row: the first one's title and "and N more like it" (`FOLD_AT`, 3). The alerts
  module reads up to 50 open alerts to count them and still shows five rows.
- The sign-in-moved alert says its times on the portal's clock, with UTC beside them, like its
  email. Alerts already open keep their old words.
- A section with a title and no line under it puts its actions on the title's centre line.
- The look values rule (`LOOK`, `LOOK_MAX`) moved to `@oltrem/core-module`, so users and settings
  share one copy (from the codebase review).

**Checked.** `pnpm verify` (see the commit). Home at 390 px, dark: Get started first, "2 done"
folded, Hide on the heading's row. Phone test P1530. Not checked: a real phone. Left: a long
email in an alert title still breaks mid-word on a phone.

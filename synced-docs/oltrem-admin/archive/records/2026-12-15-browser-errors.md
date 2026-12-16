---
title: "Script errors in a browser open a warning on Alerts"
status: record
owner: vendor
last_verified: 2026-12-15
sources: [this commit]
---

# Script errors in a browser open a warning on Alerts

**Changed.** The frame script posts an uncaught error or rejected promise to `/do/browser-error`:
its message, the script's path and line and the page's path, never a query or anything on the
page; once per kind and three a page, and not "Script error." from another site. The screens route
checks the report, passes each kind on once in 10 minutes and 20 a minute in all per Worker copy,
and the template opens a warning on Alerts (`report.browser.<kind>`), closed by a person once it
no longer happens. The `/do/*` same-origin check refuses a post from another site.
**Why.** The owner's lean-foundation brief of 2026-12-15 (browser errors to Alerts): a page whose
script fails still works, so nobody would learn of it.
**Cost.** About 0.55 KiB on `/ui/app.js` (149.6 to 150.2 KiB; budget 151 with the owner's yes,
until the redesign's lazy scripts bring it back down). No D1 row while no page fails; at most one
alert write per kind in 10 minutes per Worker copy.
**Checked.** Screens tests (report checks, one per kind, minute allowance, the frame's sender) and
a template test (one warning on Alerts, cross-site post refused); `pnpm verify`.

---
title: "Alerts: the tick box in the row's gutter, an open alert the full width on a phone"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [the commit of this record]
---

# Alerts: the tick box in the row's gutter, an open alert the full width on a phone

**Changed.** An alert's tick box now sits in the row's own gutter instead of a column of its own,
so an open alert uses the whole width below it, and the row's coloured edge runs from top to
bottom, open or closed, without touching the box. The mute track reads "Mute emails" (its group
is still named "Mute emails for this alert"), so 1, 7 and 30 days fit on a phone.
**Why.** On a phone the box's column left a narrow strip for every open alert, and the edge
stopped at the row's head once it was opened.
**Before → after.** Box column beside the row, body indented on a phone → box inside the row's
head, body full width, edge the full height.
**Checked.** `pnpm verify`; phone tests P852-P853; the page at 390 and 1280 px, light and dark,
rendered headless.

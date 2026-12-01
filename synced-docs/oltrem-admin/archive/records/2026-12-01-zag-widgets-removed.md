---
title: "The three unused Zag.js widgets and their five packages removed"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [the owner's pick on the decision card of 2026-12-01; this commit]
---

# The three unused Zag.js widgets and their five packages removed

**Changed.** `Combobox`, `Menu` and `DateRange` in `@oltrem/core-ui` are gone, with their test,
their styles and the five packages under them: `@zag-js/combobox`, `@zag-js/date-picker`,
`@zag-js/menu`, `@zag-js/preact` and `@internationalized/date`. No page and no Oltrem Mail page
used them (Mail's menus are its own). Nothing a person sees changes.
**Why.** The owner picked Remove: an install downloads fewer packages, so it is quicker and has
fewer ways to break, and the stylesheet is a little smaller.

**Before → after.** 33 registered dependencies → 28. The widgets were added for plan 12.3 (the
owner's card 25) and never used; native elements and the kit's own menus did the work.

**Found on the way.** The Zag adapter loaded `preact/compat`, which reorders each element's
attributes. The live Worker never carried it (its bundle was built before and after: no compat
code in either), but the tests did, so about 90 exact-markup checks pinned an order the portal
never sent. They now check the order the portal sends (`class` where the code writes it).

**Checked.** `pnpm verify` (summary in the commit); no reference to the widgets or the packages
is left in the code, the templates or the vendored Mail packages. No phone test: nothing visible
changed.

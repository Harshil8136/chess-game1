---
title: "The portal's mark: bigger and finished"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/core-ui/src/theme.css, packages/screens/src/marks.tsx]
---

# The portal's mark: bigger and finished

**Changed.** The owner (2026-12-04): "Increase logo size and make it better looking to make better
visual effect for end users". The portal's mark (its picture, icon or letters, from Settings) at
the top of the sidebar, the drawer and the phone's top bar:

| | Before | Now |
|---|---|---|
| Size | 32 px, 8 px corners | 40 px, 10 px corners; the picture is kept at 128 px, sharp at twice that |
| Letters or icon | flat brand colour, 12 px letters, 16 px icon | the brand colour in a one-hue fade, lit along its top edge, 14 px bold letters, 20 px icon |
| A picture | on the surface inside a hairline | on the surface, no hairline, lifted off the bar by a soft shadow |
| The name beside it | 14 px | 15 px |

The folded sidebar (4 rem) still holds it: 40 px between 12 px edges. The stylesheet stays under
its cap: the mark's tile became one grid rule and a repeated `flex: none` went.

**Checked.** `pnpm verify` (summary in the commit); screenshots at 1440 and 390 px with letters
and with a picture. New test: the mark's size, fade and shadow. Not checked: a live portal
(P1360).

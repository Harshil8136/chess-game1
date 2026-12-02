---
title: "Every list in a developer console's look"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-ui/src/primitives/table.tsx, packages/core-ui/src/theme.css, modules/jobs/src/pages.tsx]
---

# Every list in a developer console's look

**Changed.** The shared `Table` and the row lists take the look the Audit log took in acd8d9a: a
grey head (`--ui-band`, a 3% mix of the text colour that follows the theme) in plain 12 px words
that never wrap, wider cells, the first column in full colour and the rest muted, a grey row
under the pointer, no shadow and no hue on a list's edge or head. A column can be `mono` for a
time, an id or a code. Scheduled jobs' All jobs became one `Table` (a part's jobs together, in
their listed order) instead of a pane a part. Phone test P962 changed to match.

**Why.** The owner, 2 December: "use logos and vercel and other modern styled design" on every
list.

**Before → after.** A list's head tinted in its section's hue, with a coloured top edge, and
jobs in a box a part → one grey console list everywhere, colour kept for state only.

**Checked.** core-ui (116) and jobs (21) tests, the stylesheet under its cap after
`pnpm ui:build`, screenshots of All jobs, Automations, Tasks and Sales at 1440 and 390 px, light
and dark; `pnpm verify`.

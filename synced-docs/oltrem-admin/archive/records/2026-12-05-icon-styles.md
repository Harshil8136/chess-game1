---
title: "Section icons in four styles, Phosphor duotone by default"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [this commit]
---

# Section icons in four styles, Phosphor duotone by default

**Changed.** The sidebar, tabs, page heads, Home tiles, the search box and the account menu now
draw their icons in the look's icon style: Duotone (the default), Solid or Outline, from Phosphor
Icons 2.1.1 (MIT, drawings copied into `packages/screens/src/phosphor.ts`, nothing installed), or
Classic, the earlier Lucide line icons. Each person picks one on the Look page. An Owner or the
Vendor sets the portal's own with **Make it everyone's look**, or on Settings, Colours for
everyone. **Why.** The owner, 5 Dec: the old icons looked like doodles. He picked Phosphor duotone
and asked for a choice: a default for everyone, and each person's own.

**Before → after.**

| | Before | After |
|---|---|---|
| Look | `palette.pattern` | `palette.pattern.icons` (an older two-part value means Duotone) |
| Icons | Lucide everywhere | `restyle()` swaps a section's Lucide icon for Phosphor's, by name; an icon with no match keeps Lucide |

```mermaid
flowchart LR
  C[oltrem_look cookie] --> L[lookFrom]
  S[settings.look] --> L
  L --> N[navOf: restyle each section icon]
  N --> F[sidebar, tabs, head, Home]
```

**Checked.** `pnpm verify` (see the commit). Screens tests cover the parsing, `restyle` and the
cookie and Settings round trips. Looked at 1440 px light and dark and 390 px on the local portal.
Phone tests P1476-P1478. Not checked: a real phone.

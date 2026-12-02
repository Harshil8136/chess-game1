---
title: "A way back on every page inside a tab, and search that opens keys and groups (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/layout.tsx; packages/screens/src/screens.tsx; packages/core-health/src/budgets.ts]
---

# A way back on every page inside a tab, and search that opens keys and groups

**Changed.** A page inside one of a set's tabs (a key, a person, a role, a group, a new key) shows
"‹ <tab>" on its title's line, the frame's breadcrumb look, so the way back never needs the tab
row, which a phone may have scrolled. The search palette now also finds groups and API keys by
name (and a key by its note), each opening its own page, beside the sections, settings, roles,
places, people and each module's records it already found. A key's Requests tab reads its calls
again: Analytics Engine refused (422) the list's query, which sorted by a column it had renamed.
**Why.** The owner's pick "Both" on "Which navigation change should I build first?" after "make
more easy-to-use system and navigation".

```mermaid
flowchart LR
  A[Record page: back only by the tab row] --> B[‹ tab on the title's line]
  C[Search: no keys or groups] --> D[Keys and groups open from search]
```

**Impact.** Screens and core-health's key query; two more reads while someone types in the palette, as the person. No
table, setting, secret, binding or dependency.

**Checked.** `pnpm verify`; the client template's search test makes a group and finds it; pages at
390 and 1440 px. Phone test P1280.

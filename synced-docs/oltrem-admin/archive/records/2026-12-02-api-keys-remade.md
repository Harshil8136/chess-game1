---
title: "API keys remade: a level per section, pause, hours, a daily cap (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [modules/iam/src/keys.ts; modules/iam/migrations/0105_iam_api_key_controls.sql; packages/screens/src/api-keys.tsx; packages/screens/src/access.tsx; packages/core-ui/src/primitives/chip-row.tsx]
---

# API keys remade

**Changed.** A key now holds a level in each section (None, View, Edit, Manage), a note, a pause
(one key, or Pause all), a daily cap on changes, working hours on the company clock, and whether
AI assistants may use it. The pages were rebuilt to one look per job: the list is one even list
with Find, filters and an At a glance card; Make a key is a page of three cards; a key's page has
its name, a line of facts and record tabs. The core choice part now draws a fact for one option, a
track for two to four short ones, and a dropdown for more, on every page and pop-up. **Why.** The
owner: "completely transform this ... more management, restrictions, access" (2 Dec).

**Before → after.**

| | Before | After |
|---|---|---|
| What a key may do | read only or read and write, sections ticked | a level per section; the role stays the ceiling |
| Stopping a key | revoke, for good | Pause and Resume, or Pause all |
| Other limits | requests a minute, addresses, start, end | also changes a day, working hours, AI on or off, a note |
| Make a key | a long pop-up of chips | a page: who, limits, sections |
| A pick of one | chips everywhere | a track for few short options, a dropdown for many |

```mermaid
flowchart LR
  K[Request with key] --> P{Paused?} -->|no| A{AI door and AI off?} -->|no| L{Section level allows the method?}
  L -->|yes| H{Inside working hours?} -->|yes| C{A change under today's cap?} -->|yes| R[Role permission check]
```

**Impact.** IAM: migration `0105` adds seven columns to `iam_api_keys`; `verify` checks pause, AI,
level, hours and the cap; three new routes. Screens: the keys pages. Core UI: `ChoiceChips` picks
its look (`choiceLook`, `look` to pin radios); the track look applies on pages too; a save bar with
`data-savebar` shows only after a change. Nothing changes for keys made before: no level reads as
before, read only reads as View.

**Checked.** `pnpm verify` (see the commit); IAM test "controls" (levels, pause, Pause all, AI off,
hours, daily cap); screen tests for the list, the new page and the key page; looked at on the local
portal at 1440 and 390 px, light and dark. Phone tests P1178-P1186.

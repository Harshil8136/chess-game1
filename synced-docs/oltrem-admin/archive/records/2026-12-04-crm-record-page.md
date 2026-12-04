---
title: "CRM phase 2: the record page, its timeline, files, followers and custom fields"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [this commit; the CRM plan of 2026-12-04, approved by the owner]
---

# CRM phase 2: the record page, its timeline, files, followers and custom fields

**Changed.** Each company, contact and deal now has a timeline (migration `0115`): made, fields
changed with their old and new words, moved to a stage, linked, unlinked, an activity logged, a
file attached; 20 a page, newest first. Files (pictures, PDF, text, CSV, 10 MB) sit in the
portal's one bucket under `crm/`. A record's maker follows it; followers, and the people a note
mentions, are told through the portal's Notifications (each person's choice of notification or
email), never the note's words. The record page has three parts, About, Activity and Related,
side by side on a computer and one at a time by a row of chips on a phone; a list opens a record
in a panel beside it. Custom fields get their page (`/crm/fields`) and sit in the add and change
dialogs. **Why.** Phase 2 of the CRM plan: one place to see and work a customer.

**Before → after.**

```mermaid
flowchart LR
  subgraph Before
    L1[List] --> P1[Record page: facts, links, activities]
  end
  subgraph After
    L2[List] -- panel --> P2[About · Activity · Related]
    P2 --> T[Timeline 20 a page]
    P2 --> F[Files in the bucket]
    P2 -- follow, mention --> N[Notifications or email]
  end
```

| Measured on this computer, 4 Dec | Phase 1 | Phase 2 |
|---|---|---|
| Worker startup (`check-size`) | 122 ms | 129 ms (budget 500 ms) |
| Worker size | 3,958 KiB | 3,990 KiB of 64 MiB |
| Queries on each CRM page | at most 10 | at most 10; a record 9 (screens test) |

**Checked.** `pnpm verify` green; 18 module tests (5 new on the timeline, files, follows and
mentions against real D1 and R2; 2 new page tests: the three parts and chips, the panel, follow,
a mention, a file, older events, custom fields end to end), the portal's screens test with the
fields page added; phone tests P1396-P1401. Not checked: a phone; a real email to a follower.

---
title: "API keys read at a glance, set in one press (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/api-keys.tsx; packages/screens/src/client/frame.js; modules/iam/src/keys.ts; packages/core-ui/src/primitives/chip-row.tsx]
---

# API keys read at a glance, set in one press

**Changed.** A key's Overview lists one row a level it holds ("Manage: Tasks", "View: every
section but Tasks") in place of a row for each of 30-odd sections, and a Used with card shows the
app's logo with a link to its setup steps. Make a key and Permissions have Set all shown to
(None, View, Edit, Manage) beside the find box. A new key left without a name takes its app's.
The list's Make a key is the page's one main button (`Command.primary` in core-ui), and its rows
say "Manage Tasks, View the rest". **Why.** The owner (2 Dec): improve the whole visual hierarchy
and features, "top notch and modern".

**Before → after.**

```mermaid
flowchart LR
  A[Overview: 33 rows of View] --> B[Overview: one row a level]
  C[Key page: 25 audit rows read every time] --> D[Only History asks, activity=1]
  E[History: json key filter] --> F[History: actor and target, both indexed]
```

**Impact.** IAM: `GET /keys/:id` reads the audit log only with `activity=1` and says the key's
`account`. Screens: History asks the Audit log by the key's account (calls, AI calls) or its id
(refusals, changes), both indexed, never scanning details. No table, setting or dependency.

**Checked.** IAM key test (no activity without asking, the account), screens API key tests
(levels in rows, Used with, Set all, the name from the app, the main button, the History queries,
section words), then `pnpm verify`. Looked at the pages at 1440 and 390 px on `pnpm dev`. Phone
tests P1235-P1237.

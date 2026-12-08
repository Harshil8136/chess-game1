---
title: "The kit's 129 migration files folded into one baseline"
status: record
owner: vendor
last_verified: 2026-12-08
sources: [packages/core-config/migrations/0000_baseline.sql, packages/cli/src/migrations.ts]
---

# The kit's 129 migration files folded into one baseline

**Changed.** The kit's own migration files 0001 to 0152, spread over 32 packages, are one file:
`packages/core-config/migrations/0000_baseline.sql`, the schema they left, written out table by
table with each table's indexes and triggers, and the three rows they put in. A client's
`migrations/` went from 166 entries to 38: the baseline, Oltrem Mail's 36 files and `kit.json`.
`oltrem migrations sync` removes a kit file the kit no longer ships (`--check` reports it).
**Why.** The owner's pick of 7 Dec ("One baseline, after usage resets"): about 150 files was too
many to read or reason about.

**Before → after.**

| | Before | After |
|---|---|---|
| A new portal | runs 165 files | runs the baseline, then Oltrem Mail's 36 |
| A portal made before | | runs the baseline once: every statement finds its object and does nothing |
| A portal that missed a file | | stops at the baseline's check, before any code deploys |
| A module's tests | its own folder plus its dependencies' | the baseline, plus any later file of its own |

**How it was made and proved** (node:sqlite, the old files from 85be232):

1. The 165 files applied in order to an empty database. The objects of Oltrem Mail's tables were set
   aside, since its packages keep their own files.
2. A database made by the baseline then Mail's files, and one made by the old files, hold the same
   tables, columns, indexes, triggers and rows. The Vendor's created time differs.
3. The baseline applied to a database made by the old files changes nothing.
4. A database without 0152 stops with "this portal missed kit migrations".
5. A restored CRM search index, with rows and without its mark, does not get the mark.

**Left out on purpose.** Tests of the data-only files: 0067 to 0125, which change the saved Modules
lists, and 0071 and 0076. They ran on every portal of their day.
Oltrem Mail's 36 files are its own repository's to fold, in its own baseline.

**Checked.** `pnpm verify` (summary in the commit).

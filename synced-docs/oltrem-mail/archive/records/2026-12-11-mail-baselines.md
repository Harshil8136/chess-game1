---
title: "Mail: one baseline migration per package (2026-12-11)"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [modules/email/migrations/1023_email_baseline.sql; modules/campaigns/migrations/1024_campaigns_baseline.sql; modules/mail/migrations/1025_mail_baseline.sql; oltrem-admin archive/records/2026-12-08-one-baseline-migration.md]
---

# Mail: one baseline migration per package

> **In plain words.** The kit folded its 129 migration files into one on 8 December. Mail's three
> packages now do the same: email's 18 files, campaigns' 9 and the Mail add-on's 9 become one file
> each. A new portal builds the same tables and indexes in three steps instead of 36, and a
> client's `migrations/` folder holds three Mail files instead of 36.

## What changed

| Package | Before | Now |
|---|---|---|
| `@oltrem/email` | 18 files, `0011` to `1021` | `1023_email_baseline.sql`: 15 tables, 9 indexes |
| `@oltrem/campaigns` | 9 files, `0020` to `1020` | `1024_campaigns_baseline.sql`: 2 tables, 6 indexes |
| `@oltrem/mail` | 9 files, `1001` to `1022` | `1025_mail_baseline.sql`: 11 tables, 14 indexes, the search index |

The next Mail migration takes `1026`. The data-only steps (`1006`, `1017`, `1020`'s copy) do
nothing on an empty database, so they are not in the baselines; their tests went with them.

## How it works

```mermaid
flowchart LR
  A[New portal] --> K[kit 0000 baseline] --> E[1023 email] --> C[1024 campaigns] --> M[1025 mail]
  O[Portal made before] --> L{package's first table there?}
  L -- no --> N[builds it, as new]
  L -- yes --> F{every object there?}
  F -- yes --> S[each statement finds its object: nothing changes]
  F -- no --> X[stops at the check, before any code deploys]
```

A kit sync removes the retired files from a client's `migrations/` (the ledger keeps their
names). A portal that missed one of them is refused with a message that names the fix.

## How it was checked

- Built by applying the kit's migrations, then the 36 old files in order, to an empty database
  (`node:sqlite`), and writing out the objects each package's files left, FTS shadow tables left
  to the virtual table.
- The same database both ways: kit plus the three baselines, and kit plus the 36 old files, give
  identical `sqlite_master` (names and SQL).
- The baselines on a database made by the old files change nothing; applied twice, nothing.
- A database missing `1019`'s objects is refused by the check.
- `pnpm verify` in this repository and the kit's verify with the new pack.

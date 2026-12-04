---
title: "CRM phase 1: the data core and the first Sales pages"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [this commit; the CRM plan of 2026-12-04, approved by the owner]
---

# CRM phase 1: the data core and the first Sales pages

**Changed.** A new add-on, `@oltrem/crm`: companies, contacts, deals in pipelines and their
activities, each a typed table in the client's one database (the owner's choice), joined by one
links table that keeps a pair once and reads it from both ends. Custom fields of any kind sit on
the record, with index rows for up to 8 filterable ones. The shared field kinds in `core-module`
gain money, date and time, tags, person and record link, the first brick of the quote fields plan.
Sales under Customers lists Deals, Contacts and Companies; a record's page moves a deal, logs an
activity, links and unlinks. Capability names follow the kit's pattern: `crm.read`, `crm.edit`,
`crm.delete`, `crm.manage`. **Why.** Phase 1 of the CRM plan: the data every later phase (record
page, board, access, import) stands on.

**Before → after.**

```mermaid
flowchart LR
  subgraph Before
    Q[Quotes] --> C[Customers]
  end
  subgraph After
    D[Deals] -- links --> Co[Companies]
    Ct[Contacts] -- Primary --> Co
    D -- links --> Ct
    A[Activities] -- logged on --> D & Ct & Co
  end
```

| Measured on this computer, 4 Dec | Phase 0 | Phase 1 |
|---|---|---|
| Worker startup (`check-size`) | 132 ms | 122 ms (noise; budget 500 ms) |
| Worker size | 3,898 KiB | 3,958 KiB of 64 MiB |
| Idle job runs in 25 hours | 454 | 454 (no job added) |
| Queries on each CRM page | | at most 10 (screens test) |

**Checked.** `pnpm verify` green; 11 module tests (8 on the API, 3 on the pages against the real
API, which caught a table with too many card points and a contact not linked by its domain), the
portal's screens test (pages before the company exists, first-run words, 10 queries a page);
phone tests P1391-P1395. Not checked: a phone; the custom field designer page (phase 2).

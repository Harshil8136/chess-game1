---
title: "CRM safety pass: money, owner, bin and export rights, a 30-day bin, the write reserve"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [this commit; the CRM review of phase 3 and the Owner's pick "Safety pass first", 2026-12-05]
---

# CRM safety pass: rights, the bin and the free plan's write reserve

**Changed.** Five new CRM rights: see amounts, change amounts, give a record to someone else,
remove from the bin for good (Owner floor) and download a list (fresh sign-in). Whoever held
`crm.read` or `crm.edit` on the day got the first three (a capability can now `joins` another in
`@oltrem/iam`). Without the money right amounts are null in every answer, and sorting or
filtering by one is refused. Removing a record moves it to a bin for 30 days (`crm_bin`, one row
a record with its links and what pointed at it), from which it is put back or removed for good
with its notes, files and the lines naming it. Bulk changes take 50 records, and they, Undo and
restores wait while fewer than 10,000 of the day's free writes are left. List counts stop at
1,001, search waits for three letters, a removed file reads only its record's timeline, and
foreign keys got their own indexes. A stage move keeps the stages by id and the days spent.
Phase 3's review fixes: one LIMIT query per board lane (20 cards, closed lanes 90 days),
filter values checked against a field's options, filterable fields read through their index rows,
long "contains" refused, bulk dialogs that choose nothing for the person, no Undo when nothing
changed, an honest partial Undo. **Why.** The phase 3 reviews found a deleted record lost for
good, amounts shown to everyone and one import able to spend the day's writes; the Owner chose to
fix those before phase 4.

**Before → after.**

```mermaid
flowchart LR
  subgraph Before
    A[Remove] --> B[Rows deleted for good]
    C[Anyone who reads] --> D[Sees every amount]
  end
  subgraph After
    E[Remove] --> F[Bin, 30 days] --> G[Put back or removed for good]
    H[Reads without money right] --> I[Amounts hidden in every answer]
    J[Bulk, Undo, restore] --> K{Writes left over 10,000?}
  end
```

**Checked.** CRM tests 34 (12 new against real D1 in `test/safety.test.ts`, a new page test for
the bin, the clerk's view and the calendar's cap), CRM coverage 95.6% on this computer; an IAM
test for `joins`; `pnpm verify`. Phone tests P1430-P1434 (P1417-P1429 left as a gap; another thread took P1423-P1424). Not
checked: a phone; the write reserve against a live reading.

---
title: "CRM phase 3: views, filters, the deal board, bulk changes and the calendar"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [this commit; the CRM plan of 2026-12-04, approved by the owner]
---

# CRM phase 3: views, filters, the deal board, bulk changes and the calendar

**Changed.** The deal list has three layouts: Table, Board (a lane per stage with its count, total
and weighted total, 50 cards a lane, Move to on each card, drag on a computer, a card editor) and
Calendar (by close date). Preset views (Open, My deals, Stalled, Recent activity, No activity
scheduled, Close date passed, Won, Lost) and a filter of up to 5 rules joined by All or Any, on
the record's own fields, its company's and its custom fields, narrow every layout. A columns
dialog adds the owner and custom fields. Ticked rows change stage, owner, close date or lifecycle
stage at once; Undo puts them back for 15 minutes. All of it lives in the page's address, so a
saved view keeps it. No new table: a bulk change is one timeline line per record. The kit's page
forms now give every value of a field sent more than once (`ctx.all`), and the frame script
moves a card dropped on a lane (`data-drag`, `data-drop`). **Why.** Phase 3 of the CRM plan.

**Before → after.**

```mermaid
flowchart LR
  subgraph Before
    A[Deals: stage chips] --> B[Table]
  end
  subgraph After
    C[Views + filter + search] --> D[Table: columns, ticks, bulk, Undo]
    C --> E[Board: lanes, totals, Move to, drag]
    C --> F[Calendar by close date]
  end
```

| Measured on this computer, 5 Dec | Phase 2 | Phase 3 |
|---|---|---|
| Worker startup (`check-size`) | 129 ms | 113 ms (budget 500 ms) |
| Worker size | 3,990 KiB | 4,023 KiB of 64 MiB |
| Queries: deals table, board, calendar, filtered | at most 10 | 5, 5, 5, 6 (screens test) |

**Checked.** `pnpm verify` green; 24 module tests (5 new against real D1: views, filters, the
board, bulk and undo; 1 new page test end to end), a frame test for drag, the portal's screens
test with the board, calendar and a filter counted; phone tests P1410-P1416. Not checked: a phone;
dragging in a real browser.

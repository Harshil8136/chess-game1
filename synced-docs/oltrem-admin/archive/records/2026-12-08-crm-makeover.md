---
title: "The CRM made over: compact, coloured, each value once"
status: record
owner: vendor
last_verified: 2026-12-08
sources: [this commit]
---

# The CRM made over: compact, coloured, each value once

**Changed.** Record pages open on About, with status, owner and key dates as coloured facts that
change in place, underlined part tabs, one row of head buttons on a phone and one card for the
kinds with nothing linked. Lists keep search, Filter and a More menu on one phone row and never
cut their views; Filter picks a field from a list; add forms pair short fields; pop-ups take
their own colour, never red. Bookings shows a room's day as a time line. **Why.** The owner
(2026-12-08): "all CRM pages are extremely terrible looking", a company said three times, More
views over the search, 40% of a bookings page empty.

**Before → after.**

```mermaid
flowchart LR
  A["Title, a line of facts, About with the same facts, 4 empty cards"] --> B["Title, coloured facts once, About without them, 1 card"]
```

**Checked.** Research of Windows 11, macOS, iOS, Android, One UI and six CRMs; 8 Haiku
inspectors over 23 pages at 390 and 1440 px, light and dark; `pnpm verify` before the push;
phone tests P1613-P1617. Not checked: a real phone, the quote builder's pages.

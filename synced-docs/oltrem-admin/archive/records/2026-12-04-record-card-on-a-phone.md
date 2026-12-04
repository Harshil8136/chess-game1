---
title: "A record's card on a phone: even buttons, centred facts"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/core-ui/src/theme.css, packages/core-ui/src/console.tsx, modules/customers/src/pages.tsx, modules/tasks/src/pages.tsx]
---

# A record's card on a phone: even buttons, centred facts

**Changed.** The owner, on his phone, an API key's History (2026-12-04): "This is very broken!!
... Nothing looks aligned". Rebuilt locally at 390 px with a key of its own, four faults showed:

| Fault | Now |
|---|---|
| Pause, Rotate, Change role, Revoke wrapped two, then two of other widths | a record's buttons sit in two even columns, each the cell's width |
| A value that wrapped ("Admin at / Oltrem client") sat left under a centred label | a value without a tile is centred like its label |
| Five facts two to a row left the last half row empty | an odd last fact takes its row whole |
| A strip of 30 days with one busy day read as a stray bar | each empty day is a stub on the base line |

A long fact, such as a customer's email or who added them, is marked `wide` (`Fact.wide`): on a
phone it takes its row whole instead of breaking the address mid-word; the short ones pack two to
a row around it (`grid-auto-flow: dense`). A computer keeps every fact in one row, as before.

**Left as it is.** The record tabs and the filter chips scroll sideways on a phone (R-12: a
page's options in a sideways row), the current one scrolled into view.

**Checked.** `pnpm verify` (summary in the commit); screenshots at 390 px of a key, a task and a
customer. New tests: the phone rules, the empty-day stub, a wide fact. Not checked: a live portal
(P1357–P1359).

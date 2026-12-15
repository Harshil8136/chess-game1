---
title: "Fewer D1 reads, and safer access: redesign phases 1 and 2"
status: record
owner: vendor
last_verified: 2026-12-15
sources: [9e621a8, 4c40efc]
---

# Fewer D1 reads, and safer access: redesign phases 1 and 2

**Changed.** The jobs tick reads its job list only when the declared jobs change; budgets, the
compiled permission list and analytics roll-ups stop rereading D1; server check-ins write only on
change. The portal's content security policy is tighter, `/do/*` checks same-origin, calls to a
typed-in address go through `outboundFetch`, new API keys end after 90 days, every route is listed
in a pinned inventory, and look and brand changes need their own permissions. A new company lets
the Vendor in only with an Owner's approval after the handover. **Why.** The owner's redesign
package (D1 usage plan phase 1, platform clean-up plan security items).

**Before → after.**

| | Before | After |
|---|---|---|
| Jobs tick | reads every job row each minute | one meta row, the rows only when due |
| Server offline | after 3 minutes | after 20 minutes, check-ins every 5 |
| Vendor in a new company | always | approval, every other Owner told |
| Branding | Vendor only | `look.brand.*`, `brand.*` permissions |

**Checked.** `pnpm verify` before the push; package tests 3856 green; phone test P1888. Not
checked: a live portal (the daily wave carries it).

---
title: "Stock: transfers between locations and shelf counts"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit]
---

# Stock: transfers between locations and shelf counts

**Changed.** An item moves to another location in one step (to its item with the same SKU, else
name, or a new one), and a count is its own dialog that keeps what was there before; a matching
count is recorded as a check, and each item shows when it was last counted. Migration `0203`.
**Why.** Both were missing: moving stock took two unlinked moves, and nobody could tell how old a
quantity was.

**Before → after.** A SKU was unique in the company → it is unique at its location, so the same
goods can be kept at two. Count was a choice in "Record a move" → the Count dialog.

**Checked.** Module tests and the screens walk-throughs. Phone tests P3140-P3143 not yet run.

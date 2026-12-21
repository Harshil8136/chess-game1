---
title: "Time clock: bill hours to a draft invoice"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit]
---

# Time clock: bill hours to a draft invoice

**Changed.** A manager presses Bill hours: one client's ended, billable stretches at a place in a
range (92 days) become the lines of a draft invoice (hours as the quantity, one price an hour), and
each is marked with it (`invoice_id`, migration `0201`), so it is billed once and no longer fixed.
The Time clock takes `invoice` and `canInvoice`; the client template hands in Invoices only while
that part is built and on.

**Why.** Billable hours had to be typed into an invoice by hand.

**Before → after.** Hours marked billable went nowhere → one step to a draft; nothing is sent.

**Checked.** Module tests on real D1 and the client's screens walk-through. Phone tests
P2630-P2633 not yet run.

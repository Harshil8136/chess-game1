---
title: "The Customers pages and the record panel rebuilt"
status: record
owner: vendor
last_verified: 2026-12-19
sources: [the owner's brief CUSTOMERS-AND-PANEL-BUILD of 2026-12-19; modules/crm/README.md]
---

# The Customers pages and the record panel rebuilt

**Changed.** The owner's brief, built in full: a Clients overview (four tiles and What needs you,
one request of three statements), the Today list on the portal's clock, reports over 30, 90 or
365 days, tables that sort by a head with late rows and a total, a custom field's look and a new
order by drag, products found by any word, Portal access in pages of 200, Bookings' Today,
Website forms and Privacy requests on the shared list, the short add form with paste to fill and a
same-record line, and an import that matches columns, checks rights first, sends batches with a
bar and names every skipped row. **Why.** The pages read as grey and slow; the brief set the
look, the budgets and the checks.

**Before → after.**

| | Before | After |
|---|---|---|
| Companies list, first load | a company picker and its count read, unused | no picker read; 4 queries at most, pinned by a test |
| Clients overview | none | 1 request, 3 statements |
| Import | fixed headings, one send, 50 ticked at most | any headings matched, 50 a call to 1,000, each skipped row named |
| Bin and Fields | one dialog per row | one dialog filled from the row |

Migrations 0187 (`crm_fields.look`), 0188 (due-day index), 0189 (products in `crm_search`); one
lazy script, `/ui/crm-add.js` (2.3 KB gzip); the CRM's page sheet `/ui/crm.css`. Files over the
shape budget were split rather than grown.

**Checked.** Module tests (CRM 261, customers 40, bookings 47, screens 570, core-ui 230) and the
client template's screens and route inventory; screenshots at 1440 and 390 of the add sheets and a
150-row import. Phone tests P2230-P2241. Not checked: a real Google Sheets import.

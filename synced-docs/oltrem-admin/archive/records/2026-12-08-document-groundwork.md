---
title: "Quotes and invoices as full documents, and CRM products"
status: record
owner: vendor
last_verified: 2026-12-08
sources: [this commit]
---

# Quotes and invoices as full documents, and CRM products

**Changed.** The groundwork under a richer editor (phase 2 builds its pages): a quote or invoice
holds decimal quantities, line descriptions, units, own discounts and details, optional lines,
discounts and charges, up to four taxes, a payment schedule, links to a CRM deal, company and contact
(an invoice also to its quote), and a reference, comments and terms. The CRM holds products to take
lines from. **Why.** The owner's two real samples: 780.00 with HST 13% is 881.40; 7,250.08 less
21.43%, plus a taxable 250.00 charge, HST 13% on 5,946.39, is 6,719.42.

| Part | Before | Now |
|---|---|---|
| Sums | `quantity * price` in each store | `document.ts` in core-module: integers, half up, ppm rates |
| Taxes | none | each charged on the same base (GST + QST are not compounded); `TAX_PRESETS` for Canada (CRA, 1 Apr 2025) |
| Totals | what the client typed | `subtotal`, `taxTotal`, `total` always computed here |
| Links | none | ids checked against the CRM (and quotes) through a `links` option |
| Products | none | `crm_products`, `/api/crm/products` |

```mermaid
flowchart LR
  A[typed lines, adjustments, taxes] --> B[checkedDocument]
  B --> C[totals, schedule]
  C --> D[(quotes / invoices row)]
  D --> E[paper, email, account page]
```

**Migrations.** 0150 quotes, 0151 invoices (plain ADD COLUMNs, subtotal set from total, partial
indexes on the links), 0152 `crm_products`; each copied to the client template.

**Checked.** `packages/core-module/test/document.test.ts` (both samples, Quebec, schedule,
refusals), the quotes, invoices and CRM suites, the paper pages.

**Left.** The editor and product picker (phase 2); the old pages post lines only, and a change keeps
every field it leaves out (`keptFields`); a draft's `version` stays 1 until sends count it; products in CRM search; part payments by the schedule.

---
title: "Shipping as an add-on"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# Shipping as an add-on

**Changed.** New `@oltrem/shipping`: packing slips and shipments of accepted quotes. Plane 35
(`shipping.read`, `shipping.edit`), errors `4401` and `4402`, one table `shipping_shipments`
(migration `0155`, indexed by quote, by state and by recent), and a quote page entry, Make a shipment.
**Why.** A client's feature is one module that is ticked off or removed, not code in the quotes.

| Step | Rule |
|---|---|
| Make | from an accepted quote; each line at most what is left over the quote's other, uncancelled shipments |
| Ship | guarded on state and `changed_at`; carrier, tracking, link (http or https), boxes, kg to grams; customer emailed once, key `shipping.shipped:<id>` |
| Deliver, Cancel | shipped to delivered; ready or shipped to cancelled, which frees the quantities |

```mermaid
flowchart LR
  Q[accepted quote] -->|Make a shipment| R[ready]
  R -->|Mark as shipped: email| S[shipped]
  S -->|Mark as delivered| D[delivered]
  R & S -->|Cancel| C[cancelled]
```

**Left out.** The CRM timeline (`DocEvent` is quote or invoice only). Two shipments made at the same
moment can both pass the check; the second row is the only race, as with a quote's number.
**Checked.** Suites of shipping, quotes, cli, core-config, screens and the client template; no
`pnpm verify` yet; phone tests P1667-P1669 not run.

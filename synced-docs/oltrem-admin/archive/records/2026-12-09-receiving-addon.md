---
title: "Receiving as an add-on"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# Receiving as an add-on

**Changed.** New `@oltrem/receiving`: orders to suppliers and goods received. Plane 36
(`receiving.read`, `receiving.edit`), errors `4501` to `4504`, one table `receiving_items`
(migration `0156`), the certificate in the portal's one bucket. A vendor is a CRM company of type
Supplier; no vendor table. **Why.** A client's feature is one module that is ticked off or removed.

```mermaid
flowchart LR
  O[ordered] -->|Mark as received: quantity, batch, expiry, inspection| R[received]
  O -->|Cancel| C[cancelled]
  N[add as received] --> R
```

**Rules.** Received only as read (`changed_at`); a received item keeps what was ordered beside what
came; a certificate is a PDF, JPEG or PNG up to 5 MB, its size checked before the body is read. With
the CRM off the vendor is refused: "Turn on the CRM to pick a supplier."
**Left out.** No email, no CRM timeline; one receipt for each item (a second delivery is a new item).
**Checked.** Suites of receiving, cli, core-config, screens and the client template; no `pnpm verify`
yet; phone tests P1670-P1672 not run.

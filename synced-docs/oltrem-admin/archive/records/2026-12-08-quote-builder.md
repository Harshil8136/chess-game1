---
title: "The quote builder with a live preview"
status: record
owner: vendor
last_verified: 2026-12-08
sources: [this commit]
---

# The quote builder with a live preview

**Changed.** A quote is made in one editor: client with optional CRM company, contact and deal,
line cards (description, unit, discount, details, optional), Add from products, discounts and
charges, taxes with province presets, payment schedule presets, and totals that move as you type. A
preview of the paper sits beside it (a phone has an Edit and Preview switch), refreshed 600 ms after
typing stops. Quote settings hold the default line details, tax, terms, purchase terms and valid
days, changed only by someone who makes quotes for the whole company. A quote can be duplicated.
**Why.** The owner's two samples (phase 1) needed an editor.

| Part | Before | Now |
|---|---|---|
| Form | six line rows | `editor.tsx` plus lazy `/ui/doc-editor.js`; works without a script |
| Totals | server only | the same `document.ts` sums run in the browser |
| Preview | none | `POST /api/quotes/preview`, a sandboxed `srcdoc` frame |
| Products | none checked | line `productId` checked against `crm_products` |

```mermaid
flowchart LR
  A[form] -->|600 ms| B[POST preview]
  B --> C[paper in a frame]
  A --> D[Save: checkedDocument]
```

**Checked.** quotes, pages, document-form and CRM tests; `/ui/doc-editor.js` parse and version.

**Left.** A logo spot on the paper (phase 3); invoices adopt the editor in phase 5.

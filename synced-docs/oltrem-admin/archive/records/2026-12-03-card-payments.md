---
title: "Invoices paid by card through Stripe"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [modules/invoices/src/stripe.ts, modules/invoices/src/module.ts, modules/providers/src/definitions/payments.ts, modules/customers/src/door.ts]
---

# Invoices paid by card through Stripe

**Changed.** A new provider kind, `payments`, with Stripe as its one definition. On Invoices, Card
payments, an Owner pastes one restricted key; the portal makes its own webhook at Stripe with it
and seals the signing secret beside the key. Each invoice a customer owes then shows Pay by card on
their account page, which opens a Stripe checkout page for its total, made at the press. Stripe's
signed call marks the invoice paid once, for its whole total, and thanks the customer. A module's
account-page action may now send the customer to an `https://` page (`{ go }`). Phone tests
P1303-P1305.

**Why.** The owner, 3 December: "begin all next batches", after the review ranked pay links on
invoices second; invoices took no payment before.

```mermaid
flowchart LR
  A[Customer: Pay by card] --> B[Portal makes a checkout page] --> C[Stripe]
  C -- signed call --> D[/hooks/invoices/stripe/id/token/] --> E{token, signature, paid, total}
  E -- all hold --> F[Invoice paid, customer thanked, audited]
  E -- one fails --> G[Refused or ignored, never paid]
```

**Before → after.** The note said how to pay and staff marked it paid by hand → the customer pays
by card and the invoice marks itself paid; the hand way stays for every other payment.

**Checked.** invoices tests (payments: the Owner's page, a refused key kept nowhere, the webhook,
the checkout page, the signed call once, another amount, company or event refused, disconnect),
providers (the definition), customers (the redirect, a failed action), `pnpm verify`. Not checked:
a real Stripe account (P1303-P1305).

---
title: "@oltrem/invoices: payment and accounting services"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [modules/invoices/src/]
---

# @oltrem/invoices: payment and accounting services

> Part of [the @oltrem/invoices README](../README.md).

## Online payments

`/invoices/payments`, under Billing's Settings tab, for an Owner: the
service customers pay with, one at a time, and every one that can be (`PAYMENTS_DEFINITIONS`). The key
is tried first; a new one takes the old one's place. With a test key only an invoice to an address that signs in here can be
paid (`src/test-card.ts`).

Each invoice and reminder emailed, and each owed on `/account`, then has **Pay online**
(`src/pay-link.ts`: the PDF link's token at `/pay/`, never given to the service). It opens the service's page
for the balance due; pressed again, the same page. Paid another way or voided, open
pages close (`src/open-pages.ts`); what is paid over is shown to refund.

**Stripe** (`src/stripe.ts`): a restricted key, the webhook the portal makes with it (`HEARD_EVENTS`), its
secret sealed beside the key. A call counts with the connection's token, Stripe's
signature (five minutes) and a paid checkout of this company, once. Leaving, open pages close and the last paid ones are recorded.

**Every other service** is a description (its definition's `pay` block). No call is believed: the customer's return, the
service's call and the hourly job `invoices.pages` only have its page read again there (`src/pay-pages.ts`, `0308`). Refund there: recorded by hand. A page of Mercado Pago or Clip is read daily for 7 days after it closed (`late`): cash
arrives late, and each payment on it counts (`each`). PayPal's and Clip's pages cannot be closed early; PayPal takes
the money only while it is owed, and one it holds (`waits`) is read for 14 days, no second page opened.

Also from Stripe (`src/card-trouble.ts`), audited and in Alerts: a failed bank payment, a dispute with its day
to answer by, its end (lost, a row below 0). A refund that overtakes its payment is answered 409: Stripe sends it again.

## Accounting

`/invoices/accounting`, for an Owner: one service (`ACCOUNTING_DEFINITIONS`) that each invoice sent since the chosen day
is copied to, then each payment on it. Hourly, `invoices.books` (`src/books.ts`, `0319`) lines up what is
new and copies five. An invoice with its number there is taken for it only with the same total and customer; a
discount on the whole is spread over the lines (`src/book-lines.ts`). A busy service is asked again for a day.
Refused, unanswered where asking twice could make two, or a payment over what is owed there: a person looks. A
refused key stops it until a new one. Nothing there is changed: a void, undo, refund or credit note is listed to do there too.

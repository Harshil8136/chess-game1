# @oltrem/invoices

What the company bills its customers, line by line. Staff make a draft at a place (blank or from an
accepted quote), send it to a customer, who is emailed and sees it on `/account` with its total, due
day and how to pay, and mark it paid. Past its day it shows as overdue, to the customer and in Needs
you. When an Owner connects Stripe, the customer also pays by card and the invoice marks itself paid;
otherwise the note says how to pay. Each invoice opens as one plain page to print or save as a PDF.

## Using it

```ts
const invoices = createInvoices<Env>({
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // invoices.currency
  timeZone: clock, // the company clock (regionOf, timeZoneFor)
  isCustomer: async (env, tenantId, address) =>
    (await customers.store.customerByEmail(env, address))?.tenantId === tenantId,
  send: async (env, m) =>
    email.send(env, {
      tenantId: m.tenantId,
      template: INVOICE_MESSAGE.id,
      to: [{ email: m.to }],
      data: { subject: m.subject, text: m.text },
      messageKey: m.key,
    }),
});
const modules = [iam.module, customers.module, /* ... */ withPages(invoices.module, invoicesPages)];
```

It returns `store` and the manifest, stands on IAM, the audit log and customers, and adds three
settings, one daily job and one public hook, no binding, secret or variable.

| Option | Without it |
|---|---|
| `send` | Nobody is emailed; a sent invoice still waits on the account page. A `waiting` status (no email service yet) is said on the page with a link to Email settings |
| `isCustomer` | Any address is taken; with it a send or resend goes only to a customer who is on (`KIT-E-3902`), and a draft's page says so first |
| `payments` | No card payments; with the providers registry, an Owner connects Stripe (below) |
| `links` | Without it a link id is refused; the template passes the quotes' and the CRM's `exists` |
| The quotes module | The new form starts blank; with it the form offers accepted quotes, and one already billed by an invoice not void (same customer and title) is left out or named |

Two capabilities on bit plane 29, read at the invoice's place: `invoices.view` (the invoices, lines
and history) and `invoices.make` (make, change, send, email again, mark paid, void). The customer
holds none and sees only invoices sent to their own address.

## An invoice

Limits are `LIMITS` in `src/invoices.ts`.

| Part | What it is |
|---|---|
| Number | 1, 2, 3 within the company, given at the draft; apart from quotes |
| Customer, title | The address they sign in with; `title` (200) |
| Lines | 1 to `lines` (100): what (`line`, 200), how many (above 0), price of one (1200 or 1200.50); the total is their sum in the smallest unit |
| Document | Per line: description, unit, discount, taxable, optional and picked, 20 details, product id; up to 10 discounts and charges, 4 taxes on one base, a 6-part schedule to 100% (`document.ts`); `dealId`, `companyId`, `contactId` (must exist), `quoteId`, `reference`, `comments`, `terms`, `purchaseTerms`, `preparedBy`, `version` |
| Currency | `invoices.currency` at the draft; kept |
| Due by | Today to `dueDays` (365) ahead |
| How to pay | `note` (2,000), shown until paid |
| State | `STATES`: draft, sent (Unpaid), paid (with how, `paidNote` 200), void |

Only a draft changes or is sent (one past its day is changed first); only a sent one is paid, once;
a paid one is never voided (`KIT-E-3901`). A voided draft never reaches the customer; a voided sent
one shows as cancelled.

| Setting | Default | What it is |
|---|---|---|
| `invoices.currency` | empty | New invoices'; empty, the portal's |
| `invoices.reminders` | off | The reminder emails below |
| `invoices.issuer` | empty | Legal name, address and tax number under the company name on each page, 500 characters |

**Reminders.** The daily job `invoices.reminders`, while the setting is on, emails each sent
invoice due in `remindBefore` (3) days and each due yesterday and unpaid, with the total and how to
pay, `reminders` (20) of each a run, keyed by invoice and kind so each goes once. A missed day is
not made up.

## The pages

| Path | Shows |
|---|---|
| `/invoices` | Tiles in the company's currency: Owed to you, Overdue, Paid this month (UTC), each opening its view; chips `VIEWS` with counts; **Make an invoice**, for an Owner **Card payments**; the list newest first. `?email=` shows one customer's |
| `/invoices/new` | **From an accepted quote** chips (Blank and the newest twelve unbilled); `?quote=` of a billed one links its invoice; place as chips, customer (from `?email=`), title, six line rows, due day (30 days ahead), how to pay |
| `/invoices/:id` | State; Send, Change, Mark it paid (a dialog asks how), Email it again while owed, Void it (confirmed), Print or save as PDF; lines, total, due day, how to pay, dates. A non-customer draft links Customers; after a send or payment, queued, waiting or none, with a link to Email settings |
| `/invoices/:id/change` | The new form, for a draft |

The account page lists "Your invoices": number, title, state (To pay, Overdue, Paid, Cancelled),
lines, total, due or paid day, how to pay while owed; the title opens the printable page
(`/account/open/invoices/<id>`) while it is theirs and sent.

## Card payments

`/invoices/payments`, for an Owner (`invoices.make` and Owner or Vendor), shows
the steps from the kit's Stripe definition (`@oltrem/providers`, kind `payments`) and one field: a
restricted key (`rk_`; a secret or publishable key is refused) with Checkout Sessions and Webhook
Endpoints set to Write. On Connect the portal
makes its own webhook at Stripe with the key (`checkout.session.completed` and
`checkout.session.async_payment_succeeded`, to `/hooks/invoices/stripe/<connection>/<token>`) and
seals its signing secret and id beside the key; a key Stripe refuses is said and nothing is kept, and
a second Connect replaces the first, removing its webhook. A test key (`rk_test_`) shows Test mode.
Disconnect removes the webhook at Stripe, then the key; when Stripe cannot, the page says to delete
it there.

While connected, each invoice the customer owes shows **Pay by card** on `/account`. Pressing it
makes a Stripe checkout page for the invoice's total in Stripe's units (`toStripe`: ISK and UGX with
two zeros, three decimals ending in 0, else no button), carrying the invoice and company; nothing is
stored and no link sits in an email. Pressed again within the hour, Stripe answers the same page
(idempotency key), so two tabs never pay twice; only an address on
`checkout.stripe.com` is followed. Stripe's call is checked in order: the connection's token (constant time), its signature
(`Stripe-Signature`, HMAC-SHA256, five minutes), a paid checkout of this company. One statement then
marks it paid only while sent, for the whole total and currency, with "Card, through Stripe
(<payment id>)"; the customer is thanked and the audit log has `invoices.pay` by the system actor
`stripe`. The same call again answers `already`; another amount or a voided invoice is refused,
audited and reported with the payment's id, and staff settle it in Stripe.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /invoices` (`view`, `email`) | `invoices.view` | `listed` (100) from `scanned` (500) rows, with places, counts, currency and the sums owed, overdue and paid this month |
| `POST /invoices` | `invoices.make` at the place | Makes a draft |
| `GET /invoices/billed` | `invoices.view` | Invoices not void with customer and title, the newest 500, so pages tell a billed quote |
| `GET /invoices/:id` | `invoices.view` at its place | One, with whether the reader makes invoices there |
| `GET /invoices/:id/paper` | `invoices.view` at its place | The printable page: no script or image, every text escaped, `default-src 'none'`, not cached; discounts, charges, taxes and the schedule shown; a draft marked "Draft: not sent" |
| `POST /invoices/:id` | `invoices.make` at its place | Changes a draft; a field left out is kept, one sent empty clears |
| `POST /invoices/:id/send`, `/resend`, `/pay` | `invoices.make` at its place | Sends a draft, emails a sent one again (a new message key each time), marks it paid with how; each answers `told` and `waiting` |
| `POST /invoices/:id/void` | `invoices.make` at its place | Voids a draft or a sent one |
| `GET`, `POST`, `DELETE /payments` | `invoices.make`, an Owner | Card payments: their state and steps, never the key; connect with `key`; disconnect, answering whether Stripe removed the webhook |
| `POST /hooks/invoices/stripe/:id/:token` | the token and Stripe's signature | Marks an invoice paid by card, above |

Module parts: search (title or address), related (a client's invoices, by email, with sums), Needs you (overdue at places the person makes invoices),
Reports under Money (sent, invoiced, paid, overdue, days to paid, paid per day, each currency once
a second is used; paid is the funnel's last step), and the privacy answer (each invoice to a person,
linking `/invoices?email=`). `store.csv(env, session)` gives the viewable invoices, newest 500, for
the spreadsheet link of `@oltrem/connect` (it holds customers' addresses).

Audited, refusals too: `invoices.create`, `.change`, `.send`, `.resend`, `.pay`, `.void`.

## Tables and errors

| Migration | Adds |
|---|---|
| `0042` | `invoices_invoices`: one row an invoice, lines as JSON, total, due day, made, sent, paid and how; the number unique in the company; an index on state and day for Needs you |
| `0062` | An index newest first, so a page stops at its last row |
| `0151` | Links (with `quote_id`), words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version`; an invoice's subtotal is its total |

Block `39xx`: `KIT-E-3901` the invoice can no longer change that way, `KIT-E-3902` the address is
not a customer who is on. Bad input is `KIT-E-0422`, no capability `KIT-E-0403`, not there
`KIT-E-0404`.

Not built: refunds and payment methods beyond Stripe Checkout's own; part payments by the schedule,
credit notes; a PDF or e-invoice (CFDI); the editor for the new fields
`quote_id` is stored but a second invoice for one quote is not
yet caught; more than two reminders.

## Tests

Under `test/`, each file's opening comment says what it proves: the invoices from draft to paid,
card payments, the pages. The client template's screens journey makes an invoice from an accepted
quote, sends it, finds it on the account page, prints it and marks it paid.

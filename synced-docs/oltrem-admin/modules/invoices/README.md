# @oltrem/invoices

What the company bills its customers, line by line. Staff make a draft at a place (blank or from an
accepted quote), send it to any valid address; the customer is emailed it with a private link to the
PDF, no sign-in, and a customer who has portal access also sees it on `/account` with its total, due
day and how to pay. Staff mark it paid. Past its day it shows as overdue, also in Needs you. When an Owner connects Stripe, the customer also pays by card and the invoice marks itself paid;
otherwise the note says how to pay. Each invoice opens as a page to print and as a PDF.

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
settings, one daily job and one public hook, no secret or variable, and one optional binding, the bucket.

| Option | Without it |
|---|---|
| `send` | Nobody is emailed; a sent invoice still waits on the account page. A `waiting` status (no email service yet) is said on the page with a link to Email settings |
| `isCustomer` | Only the email's account line, the thanks' and the reminders' depend on it; an invoice goes to any valid address |
| `bindings().bucket` | The client's `FILES`. Without it a PDF is made each time; with it a sent one is kept at `invoices/pdf/<tenant>/<invoice>/v<version>.pdf`, written once on send before the email (a failed write fails it), else on first download or resend; reminders never write |
| `payments` | No card payments; with the providers registry, an Owner connects Stripe (below) |
| `links` | Without it a link id is refused; the template passes the quotes' and the CRM's `exists` |
| The quotes module | The new form starts blank; with it the form offers accepted quotes, and one already billed by an invoice not void (naming the quote) is left out or named |

Three capabilities on bit plane 29, read at the invoice's place: `invoices.view` (the invoices, lines
and history), `invoices.make` (make, change, send, email again, mark paid, void) and
`invoices.others.read` (invoices made by others; `joins` view). Without it a person sees only
invoices they made or prepared, with their own totals, export and picker; another's is not found
(indexes `0158`; Home's paid figure, `0207`). The customer holds none and sees only invoices sent to their own address.

## An invoice

Limits are `LIMITS` in `src/invoices.ts`. The paper and PDF are the standard paper of Business details (`/quotes/business`: logo, address, tax numbers, payment instructions, Bill to from the CRM company, Amount due, Balance due); the `business` and `billTo` options feed it, and the default terms set a new invoice's due date; own-only search is a union of index arms (`test/scale.test.ts`).

| Part | What it is |
|---|---|
| Number | 1, 2, 3 within the company, given at the draft; apart from quotes |
| Customer, title | The address they sign in with; `title` (200) |
| Lines | 1 to `lines` (100): what (`line`, 200), how many (above 0), price of one (1200 or 1200.50); the total is their sum in the smallest unit |
| Document | Per line: description, unit, discount, taxable, optional and picked, 20 details, product id; up to 10 discounts and charges, 4 taxes on one base, a 6-part schedule to 100% (`document.ts`); `dealId`, `companyId`, `contactId` (must exist), `quoteId`, `reference`, `comments`, `terms`, `purchaseTerms`, `preparedBy`, `version` |
| Currency | `invoices.currency`, or a quote's (checked), at the draft; kept |
| Due date | Today to `dueDays` (365) ahead |
| How to pay | `note` (2,000) until paid |
| State | `STATES`: draft, sent (Unpaid), paid (with how, `paidNote` 200), void |

Only a draft changes or is sent (one past its day is changed first); only a sent one is paid, once;
a paid one is never voided. A voided draft never reaches the customer; a sent one shows cancelled.

| Setting | Default | What it is |
|---|---|---|
| `invoices.currency` | empty | New invoices'; empty, the portal's |
| `invoices.reminders` | off | The reminder emails below |
| `invoices.issuer` | empty | Extra lines under the business name, a fallback; the Business details page no longer asks for it, 500 characters |

**Reminders.** The daily job `invoices.reminders`, while on, emails each sent
invoice due in `remindBefore` (3) days and each due yesterday and unpaid, with the total and how to
pay, `reminders` (20) of each a run, once each. A missed day is not made up.

**Repeating invoices** (migration `0174`): `repeat_every`, `repeat_next`, `repeat_until`,
`repeat_send`, and `repeat_of` on a copy. The daily job `invoices.repeats` (25 a run) inserts the copy
and moves `repeat_next` on in one batch, guarded on the date it read, so a rerun makes none; a
missed run makes one copy. Month-end days clamp. Past `repeat_until`, or voided, it stops. With
`send` the copy goes through Send; one that cannot stays a draft and the run reports it to Health.
Audit: `invoices.repeat`, `invoices.unrepeat`, `invoices.repeated`.

**Home figures (round 17 v2).** `home:` is `due` (the amount owed in the largest currency, note "N late") and `sales` (paid in the period by the day it was paid, with a chart); a person without Others sees only what they made or prepared.

## The pages

| Path | Shows |
|---|---|
| `/invoices` | Tiles: Owed to you, Overdue, Paid this month (UTC); chips All, Draft, Sent, Overdue (sent and past due), Paid, Void, Repeating with counts; a search and a Filter (dates, customer, amount), kept by a saved view; **New invoice** by the title, for an Owner a **Card payments** icon; rows: number, customer, date, due, total, status. `?email=` shows one customer's |
| `/invoices/new` | The editor, top down like the paper: customer (a CRM search fills Bill to, address and links), details (**Payment terms** set the due date), lines, Add discount, Add shipping charge, Tax, notes from Business details, **More options**; the foot: Total, Preview, **Save draft**, **Send**. `?quote=` fills from an accepted quote, `&part=<n>` bills one payment part; `?email=` the customer |
| `/invoices/:id` | Tiles Status, Total, Due date (red when late) or Paid, Customer, Location; main button Send, or Record payment; Edit (draft), Resend, Download PDF, Duplicate, Repeat (a line "Repeats every month · next on ..." with Change and Stop repeating once set; a copy says "Made from invoice No. N"); More: Print, Void invoice; the paper below; after a send, whether the email went, with a link to Email settings |
| `/invoices/:id/change` | The same editor, for a draft |

The account page lists "Your invoices": number, title, state (To pay, Overdue, Paid, Cancelled),
lines, total, due or paid day, how to pay while owed; the title opens the printable page
(`/account/open/invoices/<id>`), **Download PDF** the file (`/account/download/...`).

## The private PDF link

The email carries `Download the PDF: <origin>/hooks/invoices/pdf/<id>.<secret>`, no
sign-in. The secret is 32 random bytes; only its SHA-256 and the end of the link (`link_hash`,
`link_until`, migration `0161`) are kept, and the secret is never logged or audited. The public GET
streams the PDF as it was sent, compared in constant time, and answers a bare 404 for a wrong token,
an ended link or a void invoice. It ends 180 days after sending; a resend makes a new link and the
old one stops. Reminders carry no link (only the hash is kept). The pipeline rate-limits and logs every
call to `/hooks`; answers are `no-store`, `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer`,
as an attachment.

## Card payments

`/invoices/payments`, for an Owner (`invoices.make` and Owner or Vendor), shows the steps of the
kit's Stripe definition (`@oltrem/providers`) and one field: a restricted key
(`rk_`; others are refused) with Checkout Sessions and Webhook Endpoints set to
Write. On Connect the portal makes its own webhook at Stripe (`checkout.session.completed` and
`checkout.session.async_payment_succeeded`, to `/hooks/invoices/stripe/<connection>/<token>`) and
seals its signing secret and id beside the key; a key Stripe refuses is said and nothing is kept; a
second Connect replaces the first. A test key (`rk_test_`) shows Test mode. Disconnect removes the
webhook, then the key; if Stripe cannot, the page says to delete it there.

While connected, each invoice the customer owes shows **Pay by card** on `/account`, which
makes a Stripe checkout page for the invoice's total (no Adaptive Pricing) in Stripe's units (`toStripe`: ISK and UGX with
two zeros, three decimals ending in 0, else no button), carrying the invoice and company; nothing is
stored. Pressed again within the hour, Stripe answers the same page (idempotency key), so two tabs
never pay twice; only `checkout.stripe.com` is followed. Stripe's call is checked in order: the connection's token (constant time), its signature
(`Stripe-Signature`, HMAC-SHA256, five minutes), a paid checkout of this company. One statement then
marks it paid only while sent, for the whole total and currency, with "Card, through Stripe
(<payment id>)"; the customer is thanked and the audit log has `invoices.pay` by the system actor
`stripe`. The same call again answers `already`; another amount or a voided invoice is refused,
audited and reported with the payment's id.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /invoices` (`view`, `email`, `q`, `from`, `to`, `customer`, `min`, `max`) | `invoices.view` | `listed` (100) from `scanned` (500) rows (`from`/`to` move that window, a whole `customer` address skips it; `window.full` when words narrowed a full one), with places, counts, currency, sums |
| `POST /invoices` | `invoices.make` at the place | Makes a draft |
| `GET /invoices/billed` | `invoices.view` | Invoices not void, the newest 500, so pages tell a billed quote |
| `GET /invoices/:id` | `invoices.view` at its place | One, and whether the reader makes invoices there |
| `GET /invoices/:id/pdf` | `invoices.view` at its place | A PDF (`paperPdf`): a draft made now, DRAFT across it, kept nowhere; a sent invoice the copy kept at send, as sent (no paid or void stamp) |
| `GET /invoices/:id/paper` | `invoices.view` at its place | The printable page: no script or image, text escaped, `default-src 'none'`, not cached; a draft marked "Draft: not sent" |
| `POST /invoices/:id` | `invoices.make` at its place | Changes a draft; a field left out is kept, one empty clears |
| `POST /invoices/:id/send`, `/resend`, `/pay` | `invoices.make` at its place | Sends a draft, emails a sent one again, marks it paid with how; each answers `told` and `waiting` |
| `POST /invoices/:id/void` | `invoices.make` at its place | Voids a draft or a sent one |
| `POST /preview` | `invoices.make` at the place | The paper from what is typed so far, saving nothing |
| `POST /invoices/:id/duplicate` | `invoices.make` at its place | A new draft with the same customer, lines and words, the same days to pay from today |
| `POST /invoices/:id/repeat` | `invoices.make` at its place | Makes it repeat: `every` (week, month, quarter, year), `next` (today or later), `until` (optional, not before `next`), `send`; not for a void invoice |
| `POST /invoices/:id/repeat/stop` | `invoices.make` at its place | Stops it repeating; the copies already made stay |
| `GET`, `POST`, `DELETE /payments` | `invoices.make`, an Owner | Card payments: their state and steps, never the key; connect with `key`; disconnect, answering whether Stripe removed the webhook |
| `POST /hooks/invoices/stripe/:id/:token` | the token and Stripe's signature | Marks an invoice paid by card, above |

Module parts: search (title or address), related (a client's invoices by email or by `deal=`, `company=`, `contact=`; sums by email only), Needs you
(overdue, at places the person makes invoices), Reports under Money (sent, invoiced, paid, overdue, days to paid, paid per day, each currency once
a second is used), and the privacy answer (each invoice to a person,
linking `/invoices?email=`). `store.csv(env, session)` gives the viewable invoices, newest 500, for
the spreadsheet link of `@oltrem/connect` (it holds customers' addresses).

CRM sync: `/invoices/new?email=&deal=&company=&contact=` keeps the records in hidden fields (checked on save). The store's `event` hook tells the CRM of sent, resent, paid (by hand or card) and void (a sent invoice only), for its timeline.

Audited, refusals too: `invoices.create`, `.change`, `.send`, `.resend`, `.pay`, `.void`.

## Tables and errors

| Migration | Adds |
|---|---|
| `0042` | `invoices_invoices`: one row an invoice, lines as JSON, total, due day, made, sent, paid and how; the number unique in the company; an index for Needs you |
| `0062` | An index newest first, so a page stops at its last row |
| `0151` | Links, words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version` |

Block `39xx`: `KIT-E-3901` the invoice can no longer change that way, `KIT-E-3902` retired (an
address that is not a customer; nothing raises it, and the code is never reused), `KIT-E-3903` the quote or part is billed. Bad input is `KIT-E-0422`, no capability `0403`, not there `0404`.

Not built: refunds, methods beyond Stripe Checkout; part payments by the schedule, credit notes, an
e-invoice (CFDI); more than two reminders.

## Tests

Under `test/`, each file's opening comment says what it proves. The template's screens journey
bills an accepted quote, sends it, finds it on the account page and pays it.

Saved views on the list.

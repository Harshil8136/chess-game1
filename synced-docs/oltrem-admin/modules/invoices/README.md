# @oltrem/invoices

What the company bills its customers. Staff make a draft at a place (blank or from an accepted
quote) and send it to any valid address: the customer gets an email with a private link to the PDF,
no sign-in; one with portal access also sees it on `/account`. Staff record each payment; with
Stripe connected the customer can pay by card. Past its day it is overdue, also in Needs you.

## Using it

```ts
const invoices = createInvoices<Env>({
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // invoices.currency
  timeZone: clock, // the company clock (regionOf, timeZoneFor)
  isCustomer: async (env, tenantId, address) =>
    (await customers.store.customerByEmail(env, address))?.tenantId === tenantId,
  send: (env, m) => email.send(env, /* template INVOICE_MESSAGE.id, to m.to, messageKey m.key */),
});
const modules = [iam.module, customers.module, /* ... */ withPages(invoices.module, invoicesPages)];
```

| Option | Without it |
|---|---|
| `send` | Nobody is emailed; a sent invoice still waits on the account page. A `waiting` status (no email service yet) is said with a link to Email settings |
| `isCustomer` | Emails keep their account line |
| `bindings().bucket` | The client's `FILES`. A PDF is made each time; with it a sent one is kept (`invoices/pdf/<tenant>/<invoice>/v<version>.pdf`), written on send before the email (a failed write fails it) |
| `payments` | No online payments |
| `links` | Without it a link id is refused; the template passes the quotes' and the CRM's `exists` |
| The quotes module | The new form starts blank; with it, it offers accepted quotes not billed yet, and `quoteSteps` lets an automation make the draft of one, or bill and email the first part (`POST /of-quote/deposit`), due in `DEPOSIT_DAYS` and never twice |

Three capabilities on bit plane 29, read at the invoice's place: `invoices.view` (the invoices, lines
and history), `invoices.make` (make, change, send, email again, record or undo a payment, void) and
`invoices.others.read` (invoices made by others; `joins` view). Without it a person sees only
invoices they made or prepared; another's is not found (indexes `0158`). The customer holds none.

## An invoice

Limits are `LIMITS` in `src/invoices.ts`. The paper and PDF are the standard paper of Business details (`/quotes/business`), fed by the `business` and `billTo` options; its default terms set a new invoice's due date.
Without Quotes it is `/invoices/business` (`src/business.ts`), for whoever makes invoices company-wide; `GET /business/own` is 404 with Quotes on. The texts are the Papers page's (`texts`, `0291`), here at `/invoices/papers`.

| Part | What it is |
|---|---|
| Number | 1, 2, 3 per company, taken at send so sent ones have no gaps (`src/numbers.ts`); a draft shows Draft (it holds one below 0); apart from quotes |
| Customer, title | Any valid address; `title` (200) |
| Lines | 1 to `lines` (100): what (`line`, 200), how many (above 0), price of one (1200, 1200.50 or 1,200.50) |
| Document | Per line: description, unit, discount, taxable, optional and picked, 20 details, product id; up to 10 discounts and charges, 4 taxes on one base, a 6-part schedule to 100% (`document.ts`); `dealId`, `companyId`, `contactId` (must exist), `quoteId` + `quotePart`, `reference`, `comments`, `terms`, `purchaseTerms`, `preparedBy`, `version` |
| Currency | `invoices.currency`, or a quote’s (checked), at the draft; kept |
| Due date | Today to `dueDays` (365) ahead |
| How to pay | `note` (2,000) until paid |
| State | `STATES`: draft, sent (Unpaid), paid, void |
| Payments | Rows of `invoices_payments` (`src/payments.ts`, `0226`), never deleted: amount (at most the balance due; an emptied one is refused), method, day (today or before), reference, note. `paid_amount` is set from them in the same batch: all paid is paid, less stays sent, shown as Partially paid with Balance due. Undo needs a reason, and it is owed again. A Stripe refund is a row below 0; the state stays |

Only a draft changes or is sent (one past its day is changed first); only a sent one is paid; one
with a payment is never voided.

| Setting | Default | What it is |
|---|---|---|
| `invoices.currency` | empty | New invoices'; empty, the portal's |
| `invoices.reminders`, `_later` | off | The reminder emails below |
| `invoices.issuer` | empty | Extra lines under the business name, a fallback; 500 characters |

**Reminders** (`src/reminders.ts`). By hand: **Remind** shows the words first, then emails
them with how to pay and a link (each email also carries a `letter`, as a quote's). By job, while on: 3 days before the due date and the day after, and
with `_later` 7, 14 and 30 days late; 10 a run, hourly while more wait, up to 3 days behind. Never
within 3 days of the last (`reminded_at`, `0229`), nor right after sending.

**Receipts and statements** (`src/statement.ts`). Each payment has a receipt PDF, numbered by the
invoice and its place among the payments; Record payment emails one unless unticked. A statement is
made when asked: open invoices, ages, 90 days of payments, only what the person sees.

**Putting a sent invoice right** (`src/credits.ts`, `copies.ts`, `0237`). **Correct**, while
nothing is paid: a draft copy says which one it replaces; sent, it voids that one and takes its repeat and
billed hours. **Credit note**: a row of `invoices_payments` with its own number, a reason
and its share of the tax; it lowers the balance and the sales tax, and is no money received. Credited
once paid, it leaves an amount to give back, which **Record refund** records (no money moves; Stripe's news joins that row).

**One payment for several** (`src/several.ts`): on the statement, the longest due first, 10 at a
time, all or none, one receipt, an `invoices.pay` audited on each.

**A line from another module** (`src/on-draft.ts`, `addToDraft`): on the customer's newest draft at the
place in the currency, never one that bills a quote, corrects or repeats.

**Repeating invoices** (migration `0174`): `repeat_every`, `repeat_next`, `repeat_until`,
`repeat_send`, `repeat_day` (`0282`: the 31st returns after a short month), and `repeat_of` on a copy. The daily job `invoices.repeats` (25 a run) inserts the copy
and moves `repeat_next` on in one batch, guarded on the date it read, so a rerun makes none; a
missed run makes one copy. Past `repeat_until`, or voided, it stops. With
`send` the copy goes through Send; one that cannot stays a draft and the run reports it to Health.
Audit: `invoices.repeat`, `invoices.unrepeat`, `invoices.repeated`.

**Home figures.** `home:` is `due` (owed in the largest currency, "N late") and `sales` (the period's payments by day received, less refunds).

**Story line.** `story:` gives Invoiced and Paid (`story.ts`), less credits and refunds.

## The pages

| Path | Shows |
|---|---|
| `/invoices` | Owed to you, Late, Paid this month (part payments too), each a filter, beside the money by week; chips for the states that hold any; a search and a Filter, kept by a saved view; **New invoice**; rows by next step, accepted quotes among them, each opening beside the list. `?email=`: one customer's |
| `/invoices/statement?email=` | One customer's statement: **Email it** (words first), **Record payment**, **PDF**; from Who owes you and an invoice's More |
| `/invoices/money` | **Who owes you**: one bar by age that filters, each customer's invoices, paid in place; when nobody owes, the last payment. **Payments**: by method and week, less refunds. **Sales tax**: by quarter, each tax on invoices sent, not void, less the tax on supplier bills and expenses (`src/tax-view.tsx`; not in USD). The last two take any days; each has a CSV. **For the accountant**: a period's CSVs, these and those of bills and expenses, as one ZIP the browser makes (`/ui/books.js`) |
| `/invoices/new`, `/invoices/:id/change` | The editor: customer (a CRM search), lines (typing finds products), Discount, Shipping, Tax, **Payment terms** and due date, title, notes, **More options**; the foot: Total, Preview, **Save draft**, **Send** (saves, then asks). `?quote=` fills from an accepted quote with its purchase order, `&part=<n>` bills one payment part (the parts come to the quote to the cent); `?email=` the customer |
| `/invoices/:id` | Head: client, what is left, state, the next step (Send, **Remind** once late, else Record payment), PDF, More. The paper, closed and read only once opened (a draft is open); beside it What happened: what is still to make (`jobOf`), then the last lines |

The account page lists "Your invoices", how to pay while owed; the title opens the printable page, **Download PDF** the file.

## The private PDF link

The email carries `Download the PDF: <origin>/hooks/invoices/pdf/<id>.<secret>`, no
sign-in. The secret is 32 random bytes; only its SHA-256 and the end of the link (`link_hash`,
`link_until`, migration `0161`) are kept, and the secret is never logged or audited. The public GET
streams the PDF as it was sent (`?credit=N`: that credit note), compared in constant time, and answers a bare 404 for a
wrong token, an ended link or a void invoice. It ends after 180 days; a resend ends every
link before it; reminders and receipts add their own (`link_more`). Never cached, indexed or passed on.

## Online payments

`/invoices/payments`, under Billing's Settings tab, for an Owner (`invoices.make` and Owner or Vendor): the
service customers pay with, one at a time, and every one that can be (`PAYMENTS_DEFINITIONS`). Each opens
Integrations' own connect page, which posts here; the key is tried first, a refused one is not kept, and a
new one takes the old one's place. With a test key only an invoice to an address that signs in here can be
paid (`src/test-card.ts`), as test cards are public.

While connected, each invoice and reminder emailed has **Pay online** (`src/pay-link.ts`: the PDF link's
token at `/pay/`, no sign-in, never given to the service), as has each invoice owed on `/account`. It
opens the service's page for the balance due; pressed again, the same page. Paid another way or voided, open
pages close (`src/open-pages.ts`). More than is due is kept and shown to refund.

**Stripe** (`src/stripe.ts`) has its own code: a restricted key, the portal's own webhook made with it
(`HEARD_EVENTS`) and its secret sealed beside the key. A call counts with the connection's token, Stripe's
signature (five minutes) and a paid checkout of this company, once.

**Every other service** is a description (the `pay` block of its definition). Its pages are kept
(`src/pay-pages.ts`, `0308`) and nothing a call says is believed: the customer's return, the service's call
and the hourly job `invoices.pages` each only have the page read again there. Its refunds and disputes are not
heard: a refund is recorded by hand. A page of Mercado Pago or Clip is read daily for 7 days after it closed (`late`),
as cash and transfers arrive late. PayPal's and Clip's pages cannot be closed early; PayPal takes the money only
while the invoice still owes it.

From Stripe also (`src/card-trouble.ts`), once each, audited and in Alerts: a bank payment that failed, a dispute
with its day to answer by, its end (a lost one is a row below 0). A refund that overtakes its payment is answered 409: Stripe sends it again.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /invoices` (`view`, `email`, `q`, `from`, `to`, `customer`, `min`, `max`, `by=next`) | `invoices.view` | `listed` (100) from `scanned` (500) rows (`from`/`to` move that window, a whole `customer` address skips it; `window.full` when words narrowed a full one), with places, counts, currency, sums, `money`, `weeks` |
| `POST /invoices` | `invoices.make` at the place | Makes a draft |
| `GET /invoices/billed` | `invoices.view` | Invoices not void, the newest 500, so pages tell a billed quote; `quote=` one quote's, with what is paid and owed |
| `GET /invoices/:id` | `invoices.view` at its place | One, and whether the reader makes invoices there |
| `GET /money/owed`, `/received`, `/tax`, each with `/csv`; `/sales/csv` | `invoices.view` | The money pages' figures (`src/ledger.ts`, `0228`); `from`, `to` are days, this month when left out. `sales`: each invoice and credit note with its taxes (`src/sales.ts`) |
| `GET /invoices/:id/pdf` | `invoices.view` at its place | A PDF (`paperPdf`): a draft made now, DRAFT across it; a sent invoice the copy kept at send, as sent |
| `GET /invoices/:id/paper` | `invoices.view` at its place | The printable page: no script or image, not cached; a draft is marked |
| `POST /invoices/:id` | `invoices.make` at its place | Changes a draft; a field left out is kept, one empty clears |
| `POST /invoices/:id/send`, `/resend`, `/remind`, `/pay` | `invoices.make` at its place | Sends a draft (`message`, `email: false` as quotes), emails a sent one again, reminds (`message`), records a payment (`amount` left out: the whole balance; `receipt`; `part` when some stays due); each answers `told` and `waiting` |
| `POST /invoices/:id/payments/:payment/undo` | `invoices.make` at its place | Undoes a payment, with `reason` |
| `POST /invoices/:id/credit`, `/refund`, `/correct` | `invoices.make` at its place | The steps above: `amount`, `reason`, `tell`; `amount`, `method`, `receivedOn`, `reference`, `note`; correct answers the draft's `id` |
| `POST /statement/pay` | `invoices.make` at each | `email`, `currency`, `amount` and as `/pay` |
| `POST /invoices/:id/void`, `/duplicate` | `invoices.make` at its place | Voids a draft or a sent one; copies one to a new draft, the same days to pay from today |
| `GET /statement`, `/statement/pdf`, `POST /statement/send` (`email`) | `invoices.view`; to send, `invoices.make` at each | The statement above |
| `GET /invoices/:id/payments/:payment/receipt` | `invoices.view` at its place | The receipt, never of an undone payment |
| `POST /preview` | `invoices.make` at the place | The paper from what is typed so far, saving nothing |
| `POST /invoices/:id/repeat`, `/repeat/stop` | `invoices.make` at its place | Makes it repeat: `every`, `next` (today or later), `until` (optional), `send`; not a void one. Stops it |
| `GET`, `POST`, `DELETE /payments` | `invoices.make`, an Owner | Online payments: the service and the ones offered, never the key; connect with `service` and its `fields` (left out, Stripe with `key`); disconnect, `removed` when nothing is left there |
| `GET /hooks/invoices/pay/:token` | the link's token | The service's page for what is due (303), or a line on why not; `done-<page>` reads that page again |
| `POST /hooks/invoices/paid/:page` | nothing | Has a page read again at its service; 429 within 3 seconds |
| `POST /hooks/invoices/stripe/:id/:token` | the token and Stripe's signature | A payment, refund, failure or dispute, above |

Module parts: search (number, title or address), related (a client's invoices by email or by `deal=`, `company=`, `contact=`; sums by email only), Needs you
(overdue, at places the person makes invoices), Reports under Money, and the privacy answer (each
invoice to a person). `store.csv(env, session)` gives the viewable invoices, newest 500, for
the spreadsheet link of `@oltrem/connect` (it holds customers' addresses).

CRM sync: `/invoices/new?email=&deal=&company=&contact=` keeps the records; the `event` hook tells its timeline of sent, resent, reminded, paid and void.

Audited, refusals too: `invoices.create`, `.change`, `.send`, `.resend`, `.remind`, `.statement`, `.pay`, `.settle`, `.unpay`, `.credit`, `.refund`, `.correct`, `.void`, `.export`.

## Tables and errors

| Migration | Adds |
|---|---|
| `0042` | `invoices_invoices`: one row an invoice, lines as JSON; the number unique in the company |
| `0151` | Links, words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version` |
| `0229` | `reminded_at`, `reminded_n`, `link_more` |
| `0237` | `credit_number`, `credit_tax` on a payment; `credited`, `replaces`, `replaces_no` |

Block `39xx`: `KIT-E-3901` the invoice can no longer change that way, `KIT-E-3902` retired, `KIT-E-3903` the quote or part is billed. Bad input is `KIT-E-0422`, no capability `0403`, not there `0404`.

Not built: disputes, an e-invoice (CFDI).

## Tests

`test/`: each file's opening comment says what it proves.

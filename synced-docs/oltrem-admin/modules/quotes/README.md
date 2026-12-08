# @oltrem/quotes

Prices the company sends its customers. Staff make a draft at a place and send it; the customer is
emailed and accepts or declines on `/account` until the last day, and the maker is told. An answer
is final. Every step is audited, so an automation can follow `quotes.accept`.

## Using it

```ts
const quotes = createQuotes<Env>({
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // quotes.currency
  timeZone: clock, // the company clock (regionOf, timeZoneFor)
  isCustomer: async (env, tenantId, address) =>
    (await customers.store.customerByEmail(env, address))?.tenantId === tenantId,
  send: async (env, m) =>
    email.send(env, {
      tenantId: m.tenantId,
      template: QUOTE_MESSAGE.id,
      to: [{ email: m.to }],
      data: { subject: m.subject, text: m.text },
      messageKey: m.key,
    }),
});
const modules = [iam.module, customers.module, /* ... */ withPages(quotes.module, quotesPages)];
```

It returns `store` and the manifest, stands on IAM, the audit log and customers (whose account page
shows the quotes and carries the answer), and adds one setting, no binding, secret or variable.

| Option | Without it |
|---|---|
| `send` | Nobody is emailed; a sent quote still waits on the account page. A `waiting` status (no email service yet) is said with a link to Email settings |
| `isCustomer` | Any address is taken; with it a send or resend goes only to a customer who is on (`KIT-E-3802`), and a draft's page says so first |
| `links` | Without it a link id is refused; the template passes the CRM's `exists` |
| `products` | A line's product id is not checked; the template passes the CRM's `productsExist`, and the editor offers Add from products |
| `issuer` | The lines under the company name on the printable page; the client template passes `invoices.issuer`, so both read the same |

Two capabilities on bit plane 28, read at the quote's place: `quotes.view` (quotes, lines, history)
and `quotes.make` (make, change, send, email again, withdraw). The customer holds none and answers
only open quotes sent to their own address.

## A quote

Limits are `LIMITS` in `src/quotes.ts`.

| Part | What it is |
|---|---|
| Number | 1, 2, 3 within the company, given at the draft |
| Customer, title | The address they sign in with; `title` (200) |
| Lines | 1 to `lines` (100): what (`line`, 200), how many (above 0), price of one (1200 or 1200.50); the total is their sum in the smallest unit |
| Document | Per line: description, unit, discount, taxable, optional and picked, 20 details, product id; up to 10 discounts and charges, 4 taxes on one base, a 6-part schedule to 100% (`document.ts`); `dealId`, `companyId`, `contactId` (must exist), `reference`, `comments`, `terms`, `purchaseTerms`, `preparedBy`, `version` |
| Currency | `quotes.currency` (empty: the portal's currency) at the draft; kept |
| Last day | Today to `validDays` (365) ahead; after it no answer, shown as Expired |
| Note | Terms, what is included, how to pay; `note` (2,000) |
| State | `STATES`: draft, sent (Awaiting response), accepted, declined, withdrawn |

Only a draft changes or is sent (one past its last day is changed first); a draft or sent quote is
withdrawn; an answered one stays (`KIT-E-3801`). The answer is one write that checks it is still
sent, theirs and in date, so a second answer changes nothing.

## The pages

| Path | Shows |
|---|---|
| `/quotes` | Chips `VIEWS` with counts; **Make a quote**; the list newest first. `?email=` shows one customer's, with **Make a quote for them** |
| `/quotes/new` | Place as chips, customer (from `?email=`), title, six line rows, last day (30 days ahead), note |
| `/quotes/:id` | State; Send, Change, Withdraw, Email it again, Print or save as PDF; on an accepted quote with invoices mounted **Make the invoice** (`/invoices/new?quote=<id>`) or **Open invoice N**; lines, total, note, dates |
| `/quotes/:id/change` | The new form, for a draft |
| `/quotes/settings` | Line details, default tax, terms, purchase terms and valid days (`quotes.line_details`, `.tax`, `.terms`, `.purchase_terms`, `.valid_days`) |

The account page lists "Your quotes" with **Accept the quote** and **Decline** while open
(`/account/act/quotes/<id>/<accept|decline>`); the title opens the printable page
(`/account/open/quotes/<id>`) once sent and while not withdrawn.

The editor (`src/editor.tsx`, `/ui/doc-editor.js`) posts without a script; with one it adds and
moves rows, applies presets and shows live totals and a preview, 600 ms after typing stops.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /quotes` (`view`, `email`) | `quotes.view` | `listed` (100) from `scanned` (500) rows, with places, counts and currency |
| `POST /quotes` | `quotes.make` at the place | Makes a draft |
| `GET /quotes/:id` | `quotes.view` at its place | One, with whether the reader makes quotes there |
| `GET /quotes/:id/paper` | `quotes.view` at its place | The printable page (`paperHtml`, `@oltrem/core-module`), stamped once answered, withdrawn or expired, or while a draft |
| `POST /quotes/:id` | `quotes.make` at its place | Changes a draft; a field left out is kept, one sent empty clears |
| `POST /quotes/:id/send`, `/resend` | `quotes.make` at its place | Sends a draft, or emails an open one again under a new message key; each answers `told` and `waiting` |
| `POST /quotes/preview` | `quotes.view` | Paper and totals for a body, not saved (the editor's live preview) |
| `POST /quotes/:id/duplicate` | `quotes.make` at its place | A new draft with the same lines |
| `GET`, `PUT /quotes/settings` | `quotes.view`; `quotes.make` company-wide | What a new quote starts with |
| `POST /quotes/:id/withdraw` | `quotes.make` at its place | Withdraws a draft or sent quote |

Module parts: search (title or address), related (a client's quotes, by email), Needs you (accepted in the last week where the person makes
quotes), Reports under Money (sent, accepted and their value, win rate of those answered, sent per
day, waiting oldest first, each currency once a second is used; sent and accepted are funnel steps),
and the privacy answer (each quote to a person, linking `/quotes?email=`).

Audited, refusals too: `quotes.create`, `.change`, `.send`, `.resend`, `.withdraw`, and the
customer's `quotes.accept` or `.decline`, recorded by the customers' door.

## Tables and errors

| Migration | Adds |
|---|---|
| `0041` | `quotes_quotes`: one row a quote, lines as JSON, total, made, sent, answered; the number unique in the company |
| `0063` | An index newest first, so a page stops at its last row |
| `0150` | Links, words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version`; a quote's subtotal is its total |

Block `38xx`: `KIT-E-3801` the quote can no longer change that way, `KIT-E-3802` the address is not
a customer who is on. Bad input is `KIT-E-0422`, no capability `KIT-E-0403`, not there `KIT-E-0404`.

Not built: a signature; a PDF made by the portal; a stored link to the invoice; a reminder before
the last day.

## Tests

Under `test/`, each file's opening comment says what it proves.

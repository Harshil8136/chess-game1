# @oltrem/quotes

Prices the company sends its customers. Staff make a draft at a place and send it to any valid
address; the customer is emailed the quote with a private link to its PDF, no sign-in. A customer who
has portal access also accepts or declines on `/account` until the last day, and the maker is told. An answer
is final. Every step is audited (`quotes.accept` for an automation).

## Using it

```ts
const quotes = createQuotes<Env>({
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // quotes.currency
  timeZone: clock, // the company clock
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
| `send` | Nobody is emailed; a sent quote still waits on the account page. `waiting` (no email service yet) links to Email settings |
| `isCustomer` | Only the email's sign-in line and the follow-ups' account line depend on it; a quote goes to any valid address (2026-12-09) |
| `links` | Without it a link id is refused; the template passes the CRM's `exists` |
| `products` | A line's product id is not checked; the template passes the CRM's `productsExist`, and the editor offers Add from products |
| `bindings().bucket` | The client's `FILES`. Without it a PDF is made each time; with it a sent quote's is kept at `quotes/pdf/<tenant>/<quote>/v<version>.pdf` |
| `issuer` | Extra lines under the company name; only a fallback now, the Business details page replaces it |
| `business`, `billTo` | The resolved business details (setting `quotes.business_details`) and the Bill to lookup (one CRM read); the client template wires both |

Four capabilities on bit plane 28, read at the quote's place: `quotes.view` (quotes, lines, history),
`quotes.make` (make, change, send, email again, withdraw) and `quotes.others.read` (quotes made by
others; `joins` view, so every role that saw quotes still does). Without it a person sees, changes
and sends only quotes they made or are named as preparing, in lists, search, reports and Needs you;
another's is not found (indexes `0157`). The fourth, `quotes.costs.edit` (joined to nothing, so only Owners hold it until a role is given it), sees and sets what each line costs; see Costs below. The customer holds none and answers open quotes sent to
their own address.

## A quote

Limits are `LIMITS` in `src/quotes.ts`.

| Part | What it is |
|---|---|
| Number | 1, 2, 3 within the company, given at the draft |
| Customer, title | The address they sign in with; `title` (200) |
| Lines | 1 to `lines` (100): what (`line`, 200), how many (above 0), price of one (1200 or 1200.50); the total is their sum in the smallest unit |
| Document | Per line: description, unit, discount, taxable, optional and picked, 20 details, product id; up to 10 discounts and charges, 4 taxes on one base, a 6-part schedule to 100% (`document.ts`); `dealId`, `companyId`, `contactId` (must exist), `reference`, `comments`, `terms`, `purchaseTerms`, `preparedBy`, `version` (sends) |
| Currency | `quotes.currency` (empty: the portal's) at the draft; kept |
| Last day | Today to `validDays` (365) ahead; after it, Expired |
| Note | Terms, what is included, how to pay (2,000) |
| State | `STATES`: draft, sent (Awaiting response), accepted, declined, withdrawn |

Only a draft changes or is sent (one past its last day is changed first); a draft or sent quote is
withdrawn; an answered one stays (`KIT-E-3801`). An answer is one write that checks the quote is
still sent, theirs and in date. Accepting online needs the customer's full name (100) and may add a
purchase order number (60); both are kept (`accepted_name`, `accepted_po`) and printed, and the
reference is filled with the number only when empty. Each customer open of the page or PDF adds one
to `viewed_count` (staff never do, and a view in the first two minutes after the quote is sent never does, because mail scanners open links at once). Migration `0162` adds these four columns.

Business details: one page, `/quotes/business`, for quotes, invoices and packing slips, stored as the
setting `quotes.business_details` (no table). `GET`/`PUT /business`; saving needs `quotes.make` at the
top, reading needs `quotes.view`. It holds the name, legal name, address, contact, the JPEG logo
(200 KB at most, `quotes/logo/<tenant>.jpg`, `GET`/`PUT`/`DELETE /logo`), the GST/HST and QST numbers
(`quotes.gst_hst_number`, `quotes.qst_number`), payment instructions, default terms, note, footer
and number prefixes, and the layout: `paperStyle` (Classic, Modern with a colour band, Compact at
88%), `paperAccent` (six colours) and `paperLogo` (`hide` leaves a kept logo off). Quote settings no
longer shows the logo and tax numbers. One standard paper (HTML and PDF) serves all three documents.

Extras: Canadian tax choices (`TAX_CHOICES`). Own-only search is a union of
index arms, pinned by `test/scale.test.ts`.

## The pages

| Path | Shows |
|---|---|
| `/quotes` | **New quote** and a settings icon by the title; chips All, Draft, Sent, Accepted, Declined, Expired, Withdrawn with counts; search and Filter as Invoices; the list newest first. `?email=` shows one customer's |
| `/quotes/new` | The shared editor (`DocEditor`): as invoices, with Valid until; **Save draft** or **Send** |
| `/quotes/:id` | Tiles Status, Total, Valid until, Customer, Location; main button by the title: Send; **Mark as accepted** for a sent quote (a dialog: the name of the person who accepted, purchase order number, an Included tick for each optional line); or with invoices mounted **Make the invoice** (`/invoices/new?quote=<id>`) / **Open invoice N**; with a payment schedule of two or more parts, **Invoice <part> (<percent>%)** for the first part not billed (`&part=<n>`), the others under More; Change, Preview or Download PDF (new tab); More: Print, **Mark as declined**, Withdraw; Resend and Duplicate sit with Change; with `quotes.costs.edit` a Margin tile; lines, note, dates |
| `/quotes/:id/change` | The editor, for a draft |
| `/quotes/settings` | What a new quote starts with: line details, tax, terms, purchase terms, valid days, Follow-up emails (Off, 3, 3 and 7, or 7 and 14 days after sending) |

The account page lists "Your quotes" with **Accept the quote** and **Decline** while open
(`/account/act/quotes/<id>/<accept|decline>`); once sent and not withdrawn the title opens the
printable page (`/account/open/...`) beside **Download PDF** (`/account/download/...`).

## The private PDF link

Customers are almost never signed in, so the email carries `Download the PDF: <origin>/hooks/quotes/pdf/<id>.<secret>`
(2026-12-09). The secret is 32 random bytes; only its SHA-256 and the end of the link (`link_hash`,
`link_until`, migration `0160`) are kept, and the secret is never logged or audited. The public GET
streams the PDF as it was sent (the copy kept at `quotes/pdf/...`), compared in constant time, and
answers a bare 404 for a wrong token, an ended link or a withdrawn quote. It ends 30 days after the
quote's last day; a resend makes a new link and the old one stops. Reminders and follow-ups carry no
link (only the hash is kept, so the link cannot be repeated). The pipeline rate-limits and logs every
call to `/hooks` (the zone's rule, the Worker's limiter, the hook log); answers are `no-store`,
`X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer`, as an attachment.

The editor (`DocEditor`, `/ui/doc-editor.js`) posts without a script; with one it adds rows,
applies presets and shows live totals and a preview at once, 600 ms after typing stops.
Sheet rows pasted into a line become lines; Enter goes to the next line, Ctrl+S saves the draft;
unsaved typing is kept in the browser a week and offered back.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /quotes` (`view`, `email`, `q`, `from`, `to`, `customer`, `min`, `max`) | `quotes.view` | `listed` (100) from `scanned` (500) rows (`from`/`to` move that window, a whole `customer` address skips it; `window.full` when words narrowed a full one), with places, counts, currency |
| `POST /quotes` | `quotes.make` at the place | Makes a draft |
| `GET /quotes/:id` | `quotes.view` at its place | One, with whether the reader makes quotes there |
| `GET /quotes/:id/paper` | `quotes.view` at its place | The printable page (`paperHtml`), stamped once answered, withdrawn or expired, or while a draft |
| `GET /quotes/:id/pdf` | `quotes.view` at its place | A PDF (`paperPdf`): a draft made now, DRAFT across it, kept nowhere; a sent quote the copy kept at send, or made and kept now if none |
| `POST /quotes/:id` | `quotes.make` at its place | Changes a draft; a field left out is kept, one sent empty clears |
| `POST /quotes/:id/send`, `/resend` | `quotes.make` at its place | Sends a draft, or emails an open one again under a new key; answers `told` and `waiting` |
| `POST /quotes/preview` | `quotes.view` | Paper and totals for a body, not saved (the live preview) |
| `POST /quotes/:id/duplicate` | `quotes.make` at its place | A new draft with the same lines |
| `GET`, `PUT /quotes/settings` | `quotes.view`; `quotes.make` company-wide | What a new quote starts with |
| `POST /quotes/:id/withdraw` | `quotes.make` at its place | Withdraws a draft or sent quote |
| `POST /quotes/:id/accept-for`, `/decline-for` | `quotes.make` at its place, `ai: ask` | A person records the customer's answer to a sent quote, even past its last day: `name` (needed to accept, 100), `po` (60), `picked` (indexes of the optional lines taken; the rest are left out and the total follows) |

Module parts: search, related (a client's quotes, by email or by `deal=`, `company=`, `contact=`), Needs you (accepted in the last week),
Reports under Money (sent, accepted, value, win rate; sent and accepted are funnel steps) and the
privacy answer (linking `/quotes?email=`).

Follow-ups (2026-12-09, off by default): rule `off`, `3`, `3,7` or `7,14` (days after sending), from the quote's `follow_up` (migration `0153`), else `quotes.follow_up_companies` (500 at most), else `quotes.follow_up`. The editor's **Follow-up emails** row and **Use for every quote to this company** tick need `quotes.make`. Job `quotes.follow-ups` emails a sent, still valid quote's customer once per rule day (`quotes.follow-up:<id>:<N>`), through index `quotes_quotes_sent` (0154), 100 a run.

Staff answers (2026-12-10): `store.mark` and `answer` share one guarded `UPDATE` (`settle`) and one follow-up (`settled`). A person's record has no last-day check and may change optional lines' `picked` and the totals in the same statement. Email to a non-customer asks for a reply with name and PO.

Costs (2026-12-10): a line may carry `cost` (smallest units, in the lines JSON). Quotes only: invoices drop it (`checkedDocument` `withCost`). Without `quotes.costs.edit` at the quote's place, every answer (`GET`, the list) drops it, a body that sets one is refused `403`, and a save keeps each stored line's cost by matching the same text and `productId` (first unused match, `carryCosts`); a renamed line loses its cost. The paper, the PDF, the emails, the customer's door and the privacy export never print it, for anyone. With it, the editor shows a Cost box on each line and a Margin under the totals: the counted lines' amounts less quantity times cost, and its share of them (`margin`; a line with no cost counts as costing nothing, none costed shows no figure); the quote page shows a Margin tile. `QuotePlace` and `QuoteView` carry `canCost`.

CRM sync (2026-12-08): `/quotes/new?email=&deal=&company=&contact=` fills the pickers (the links hook checks them on save). The store's `event` hook tells the CRM of sent, resent, accepted, declined and withdrawn (a sent quote only), for its timeline. The setting `quotes.accept_wins` (Quote settings, off) also calls `won` when a customer accepts a quote for a deal, so the CRM moves the deal to won.

The copy is written once before the email goes (a failed write fails the send); a resend never rewrites it. A customer gets only that copy.

Audited, refusals too: `quotes.create`, `.change`, `.send`, `.resend`, `.withdraw`, and the
customer's `quotes.accept` or `.decline` (by the customers' door; by the person with `by: staff` when they record it).

## Tables and errors

| Migration | Adds |
|---|---|
| `0041` | `quotes_quotes`: one row a quote, lines as JSON, total, dates; the number unique in the company |
| `0063` | An index newest first |
| `0150` | Links, words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version` |

Block `38xx`: `KIT-E-3801` the quote can no longer change that way, `KIT-E-3802` retired (an
address that is not a customer; nothing raises it, and the code is never reused). Bad input `KIT-E-0422`, no capability `0403`, not there `0404`.

Not built: a signature; a stored link to the invoice; a reminder before
the last day.

## Tests

Under `test/`, each file's opening comment says what it proves.

Saved views on the list.

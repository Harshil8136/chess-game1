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
| `isCustomer` | Only the email's sign-in line and the follow-ups' account line depend on it; a quote goes to any valid address |
| `links` | Without it a link id is refused; the template passes the CRM's `exists` |
| `products` | A line's product id is not checked; the template passes the CRM's `productsExist`, and the editor offers Add from products |
| `bindings().bucket` | The client's `FILES`. Without it a PDF is made each time; with it a sent quote's is kept at `quotes/pdf/<tenant>/<quote>/v<version>.pdf` |
| `issuer` | Extra lines under the company name; a fallback the Business details page replaces |
| `business`, `billTo` | The resolved business details (setting `quotes.business_details`) and the Bill to lookup (one CRM read); the client template wires both |

Four capabilities on bit plane 28, read at the quote's place: `quotes.view` (quotes, lines, history),
`quotes.make` (make, change, send, email again, withdraw) and `quotes.others.read` (quotes made by
others; `joins` view, so every role that saw quotes still does). Without it a person sees, changes
and sends only quotes they made or are named as preparing, in lists, search, reports and Needs you;
another's is not found (indexes `0157`). The fourth, `quotes.costs.edit` (joined to nothing: only Owners until a role has it), sees and sets line costs (Costs below). The customer holds none and answers open quotes sent to their own address.

## A quote

Limits: `LIMITS` in `src/quotes.ts`.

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

Only a draft changes or is sent (one past its last day is changed first); a draft or sent quote is withdrawn; an answered one stays (`KIT-E-3801`). An answer is one write that checks the quote is still sent, theirs and in date. Accepting online needs the customer's full name (100) and may add a purchase order number (60); both are kept (`accepted_name`, `accepted_po`) and printed, and the reference is filled with it only when empty. Each customer open of the page or PDF adds one to `viewed_count` (never staff, never in the first two minutes after sending: mail scanners open links at once; `0162`).

Business details: `/quotes/business`, for quotes, invoices and packing slips, the setting `quotes.business_details` (no table). `GET`/`PUT /business`; saving needs `quotes.make` at the top, reading `quotes.view`. It holds the name, legal name, address, contact, the JPEG logo (200 KB at most, `quotes/logo/<tenant>.jpg`, `GET`/`PUT`/`DELETE /logo`), the GST/HST and QST numbers (`quotes.gst_hst_number`, `quotes.qst_number`), payment instructions, default terms, note, footer, number prefixes and the layout: `paperStyle` (Classic, Modern, Compact), `paperAccent` (six colours), `paperLogo` (`hide`). One standard paper (HTML and PDF) serves all three documents.

Discount rules (`quotes.discount_rules`, 20 at most, empty is off): a name, a percent (0.01 to 100) and one condition (subtotal at least, a CRM company, any line quantity at least). The editor adds the highest match as a discount until the person changes it; a saved quote is never held to them, and `GET /quotes/:id` gives `matchedRule`. `matchRule`: core-module.

Extras: Canadian tax choices (`TAX_CHOICES`). Own-only search is a union of
index arms, pinned by `test/scale.test.ts`.

**Home figures (round 17 v2).** `home:` is `waiting` (sent quotes, note "N run out this week", facts `waiting` and `soon`); a person without Others sees their own.

## The pages

| Path | Shows |
|---|---|
| `/quotes` | **New quote** and a settings icon by the title; chips All, Draft, Sent, Accepted, Declined, Expired, Withdrawn with counts; search and Filter as Invoices; newest first. `?email=` shows one customer's |
| `/quotes/new` | The shared editor (`DocEditor`): as invoices, with Valid until; **Save draft** or **Send** |
| `/quotes/:id` | Tiles Status, Total, Valid until, Customer, Location (Margin with `quotes.costs.edit`, Open questions while any wait); main button by the title: Send; **Mark as accepted** for a sent quote (a dialog: name, purchase order number, an Included tick for each optional line); or with invoices mounted **Make the invoice** (`/invoices/new?quote=<id>`) / **Open invoice N**; with a payment schedule, **Invoice <part> (<percent>%)** for the first part not billed (`&part=<n>`), the others under More; Edit, Download PDF, **Job traveler**, Resend, Duplicate; More: Print, **Save as template**, **Mark as declined**, Withdraw; lines, note, Questions, history |
| `/quotes/:id/change` | The editor, for a draft |
| `/quotes/settings` | What a new quote starts with: line details, tax, terms, purchase terms, valid days, Follow-up emails, Discount rules |

The account page lists "Your quotes" with **Accept the quote** and **Decline** while open (`/account/act/quotes/<id>/<accept|decline>`); once sent and not withdrawn the title opens the printable page (`/account/open/...`) beside **Download PDF** (`/account/download/...`).

## AI: Draft from a sentence

With the AI add-on built (feature `quotes`, writer slot) **New quote** shows a sentence box. `POST /ai/draft` (`quotes.make` and `ai.assistant.run` at the company; `GET /ai/state`) makes a **draft** through the store's `create` as the person: never sent, 30 days valid. Money is only what the sentence states (else 0, "Price to fill"); products only from the list the person can see; no cost is set.

## The private PDF link

Customers are almost never signed in, so the email carries `Download the PDF: <origin>/hooks/quotes/pdf/<id>.<secret>`. The secret is 32 random bytes; only its SHA-256 and the end of the link (`link_hash`, `link_until`, `0160`) are kept, and the secret is never logged or audited. The public GET streams the PDF as it was sent (the copy kept at `quotes/pdf/...`), compared in constant time, and answers a bare 404 for a wrong token, an ended link or a withdrawn quote. It ends 30 days after the quote's last day; a resend makes a new link and the old one stops. Reminders and follow-ups carry no link. The pipeline rate-limits and logs every call to `/hooks`; answers are `no-store`, `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer`, as an attachment.

The editor (`DocEditor`, `/ui/doc-editor.js`) posts without a script; with one it adds rows, applies presets and shows live totals and a preview 600 ms after typing stops. Pasted sheet rows become lines; Enter goes to the next line, Ctrl+S saves; unsaved typing is kept in the browser a week and offered back.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /quotes` (`view`, `email`, `q`, `from`, `to`, `customer`, `min`, `max`) | `quotes.view` | `listed` (100) from `scanned` (500) rows (`from`/`to` move that window, a whole `customer` address skips it; `window.full` when words narrowed a full one), places, counts, currency |
| `POST /quotes` | `quotes.make` at the place | Makes a draft |
| `GET /quotes/:id` | `quotes.view` at its place | One, with whether the reader makes quotes there |
| `GET /quotes/:id/paper` | `quotes.view` at its place | The printable page (`paperHtml`), stamped once answered, withdrawn or expired, or while a draft |
| `GET /quotes/:id/pdf` | `quotes.view` at its place | A PDF (`paperPdf`): a draft made now, DRAFT across it; a sent quote the copy kept at send (made and kept now if none) |
| `POST /quotes/:id` | `quotes.make` at its place | Changes a draft; a field left out is kept, one sent empty clears |
| `POST /quotes/:id/send`, `/resend` | `quotes.make` at its place | Sends a draft, or emails an open one again under a new key; answers `told` and `waiting` |
| `POST /quotes/preview` | `quotes.view` | Paper and totals for a body, not saved (the live preview) |
| `POST /quotes/:id/duplicate` | `quotes.make` at its place | A new draft with the same lines |
| `GET`, `PUT /quotes/settings` | `quotes.view`; `quotes.make` company-wide | What a new quote starts with |
| `POST /quotes/:id/withdraw` | `quotes.make` at its place | Withdraws a draft or sent quote |
| `POST /quotes/:id/accept-for`, `/decline-for` | `quotes.make` at its place, `ai: ask` | A person records the customer's answer to a sent quote, even past its last day: `name` (to accept, 100), `po` (60), `picked` (indexes of the optional lines taken; the rest are left out) |

Module parts: search, related (by email, `deal=`, `company=` or `contact=`), Needs you (accepted in the last week), Reports under Money (sent, accepted, value, win rate) and the privacy answer (linking `/quotes?email=`).

Follow-ups (off by default): rule `off`, `3`, `3,7` or `7,14` (days after sending), from the quote's `follow_up` (`0153`), else `quotes.follow_up_companies` (500 at most), else `quotes.follow_up`; the editor's row and company tick need `quotes.make`. Job `quotes.follow-ups` emails a sent, valid quote's customer once per rule day (`quotes.follow-up:<id>:<N>`) through index `quotes_quotes_sent` (`0154`), 100 a run.

Staff answers: `store.mark` and `answer` share one guarded `UPDATE` (`settle`) and one follow-up (`settled`). A person's record has no last-day check and may change `picked` and the totals in it. Email to a non-customer asks for a reply with name and PO.

Costs: a line may carry `cost` (smallest units, in the lines JSON). Quotes only: invoices drop it (`checkedDocument` `withCost`). Without `quotes.costs.edit` at the place, every answer drops it, a body that sets one is refused `403`, and a save keeps each stored line's cost by the same text and `productId` (`carryCosts`); a renamed line loses it. The paper, PDF, emails, door, export and traveler never print it. With it, the editor shows a Cost box and a Margin (counted amounts less quantity times cost; none costed, no figure; a Margin tile). `QuotePlace` and `QuoteView` carry `canCost`.

Templates: **Save as template** copies a quote into `quotes_quotes` with `template = 1` (`0170`, index `quotes_quotes_templates`), a number below zero and no customer; every other read adds `template = 0`. Routes (`quotes.make`, own-only, 100 at most): `POST /quotes/:id/template`, `GET /templates`, `GET`/`POST /templates/:id` (rename), `/remove`, `/make`. Pages: `/quotes/templates`, New quote's picker (`?template=<id>`).

Questions: `POST /quotes/:id/questions` and `.../:qid/answer` (`quotes.make`, own-only) write `quotes.question` and `quotes.answer` rows of the audit log; the quote view reads them in one read of 100 at most, and shows Open questions while any wait.

Traveler: where the client passes `traveler` (manufacturing is mounted), `GET /quotes/:id/traveler` makes an accepted quote's PDF (as the PDF's rights): a page for each counted line with its details and steps from the Process detail (`PdfOptions.sheets`), no costs.

CRM sync: `/quotes/new?email=&deal=&company=&contact=` fills the pickers (the links hook checks them on save). The `event` hook tells the CRM's timeline of sent, resent, accepted, declined and withdrawn (a sent quote only); the setting `quotes.accept_wins` (off) also calls `won` on a customer's acceptance, moving the deal to won.

The copy is written once before the email goes (a failed write fails the send); a resend never rewrites it; a customer gets only that copy.

Audited, refusals too: `quotes.create`, `.change`, `.send`, `.resend`, `.withdraw`, `.template`, `.question`, `.answer`, and `quotes.accept` or `.decline` (the customers' door; `by: staff` when a person records it).

## Tables and errors

| Migration | Adds |
|---|---|
| `0041` | `quotes_quotes`: one row a quote, lines as JSON, total, dates; the number unique in the company |
| `0063` | An index newest first |
| `0150` | Links, words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version` |

Block `38xx`: `KIT-E-3801` the quote can no longer change that way, `KIT-E-3802` retired (an
address that is not a customer; nothing raises it, and the code is never reused). Bad input `KIT-E-0422`, no capability `0403`, not there `0404`.

Not built: a signature; a stored link to the invoice; a reminder before the last day.

## Tests

Under `test/`, each file's opening comment says what it proves.


# @oltrem/quotes

Prices the company sends its customers. Staff make a draft at a place and send it to any valid
address; the customer is emailed the quote with a private link to its PDF, no sign-in. A customer who
has portal access also accepts or declines on `/account` until the last day, and the maker is told. An answer
is final.

## Using it

`createQuotes<Env>({ ... })` takes what [`createInvoices`](../invoices/README.md) takes, with the template
`QUOTE_MESSAGE` and the setting `quotes.currency`.

It returns `store` and the manifest, and stands on IAM, the audit log and customers.

| Option | Without it |
|---|---|
| `send` | Nobody is emailed; a sent quote still waits on the account page. `waiting` (no email service yet) links to Email settings |
| `isCustomer` | Only the email's sign-in line and the follow-ups' account line depend on it; a quote goes to any valid address |
| `links` | Without it a link id is refused; the template passes the CRM's `exists` |
| `products` | A line's product id is not checked; the template passes the CRM's `productsExist`, and the editor finds them |
| `bindings().bucket` | The client's `FILES`. Without it a PDF is made each time; with it a sent quote's is kept at `quotes/pdf/<tenant>/<quote>/v<version>.pdf` |
| `issuer` | Extra lines under the company name; a fallback the Business details page replaces |
| `business`, `billTo` | The resolved business details (setting `quotes.business_details`) and the Bill to lookup (one CRM read); the client template wires both |

Four capabilities on bit plane 28, read at the quote's place: `quotes.view` (quotes, lines, history),
`quotes.make` (make, change, send, email again, withdraw) and `quotes.others.read` (quotes made by
others; `joins` view, so every role that saw quotes still does). Without it a person sees, changes
and sends only quotes they made or are named as preparing, in lists, search, reports and Needs you;
another's is not found (indexes `0157`). The fourth, `quotes.costs.edit` (joined to nothing: only Owners until a role has it), sees and sets line costs (Costs below). The customer holds none and answers open quotes sent to their own address.

## A quote

| Part | What it is |
|---|---|
| Number | 1, 2, 3 within the company, given at the draft |
| Customer, title | The address they sign in with; `title` (200) |
| Lines | As an [invoice's](../invoices/README.md) |
| Document | An invoice's fields |
| Currency | `quotes.currency` (empty: the portal's) at the draft; kept |
| Last day | Today to `validDays` (365) ahead, left out: as `/quotes/settings` says; after it, Expired |
| Note | What is included (2,000) |
| State | `STATES`: draft, sent (Awaiting response), accepted, declined, withdrawn |

Only a draft changes or is sent (one past its last day is changed first); an accepted one stays (`KIT-E-3801`). One write checks the quote is still sent, theirs, in date and in the version they were shown. Accepting online needs the customer's full name (100) and may add a purchase order number (60); both are kept and printed, and the reference is filled with it only when empty. Each customer open adds one to `viewed_count` (not staff, nor the two minutes after sending: mail scanners).

Business details: `/quotes/business`, the setting `quotes.business_details`. `POST /business/sample` draws what is typed; saving needs `quotes.make` at the top, reading `quotes.view`. It holds the name, legal name, address, contact, the JPEG logo (200 KB at most, `quotes/logo/<tenant>.jpg`, `GET`/`PUT`/`DELETE /logo`), the GST/HST and QST numbers (`quotes.gst_hst_number`, `quotes.qst_number`), payment instructions, default terms, number prefixes and the layout: `paperStyle` (Classic, Modern, Compact), `paperAccent`, `paperLogo` (`hide`).

Papers: `/quotes/papers`, the setting `quotes.papers` (core-module `paper-texts.ts`): each paper's name, the texts above and below its lines, in order, and the papers each is on. Until a list is saved it is read from the older terms, note and footer settings. A document keeps its own words in `texts` (`0290`) and, once sent, all it went with.

Discount rules (`quotes.discount_rules`, 20 at most; none is off): a name, a percent (0.01-100) and one condition (a minimum subtotal, a CRM company, a minimum line quantity). The editor adds the best match as a discount until changed; saved quotes are never held to them; `GET /quotes/:id` gives `matchedRule` (core-module `matchRule`).

**Home figure.** `home:` is `waiting` (sent quotes, "N run out this week").

**Story line.** `story:` gives Quoted and Agreed (`story.ts`); "usually 2" is the median of the last answers, from 5 on.

## The pages

| Path | Shows |
|---|---|
| `/quotes` | **New quote**; Drafts, Waiting, Accepted, Declined with counts and sums, each a filter, and from 5 answers how many say yes; rows grouped by next step, one button each. `?email=` shows one customer's |
| `/quotes/new` | The shared editor (`DocEditor`): as invoices, with Valid until; **Save draft**, or **Send**, which saves and asks on the quote |
| `/quotes/:id` | Head: client, total, last day, state, the next step, PDF, More. Send (or **Mark as sent** with no email service); **Mark as accepted** (name, purchase order number, the optional lines taken; under More while signed online); **Make the invoice** (`/invoices/new?quote=<id>`), with a schedule the first part not billed (`&part=<n>`); then **Open invoice N**. The paper, closed and read only once opened (a draft is open), the questions to answer, what it costs and leaves with `quotes.costs.edit`; beside it What happened: each step still to come says **Make it** (`jobOf`), then the last lines |
| `/quotes/:id/change` | The editor, for a draft |
| `/quotes/settings` | What a new quote starts with: line details, tax, valid days, Follow-up emails, Discount rules |

The account page lists "Your quotes" with **Accept the quote** and **Decline** while open; once sent and not withdrawn the title opens the printable page, beside **Download PDF**.

## Draft with AI

With the AI add-on built (feature `quotes`, writer slot) **New quote** has **Draft with AI**. `POST /ai/draft` (`quotes.make` and `ai.assistant.run` at the company; `GET /ai/state`) makes a **draft** through the store's `create` as the person: never sent, 30 days valid. Money is only what the sentence states (else 0, "Price to fill"); products only from the list the person can see; no cost is set.

Automations' step `quotes.draft` (`src/step.ts`) drafts from an AI list or `3 x Oak table` lines, priced by the CRM's list; what has no price it names.

## The private PDF link

Customers are almost never signed in, so the email carries `Download the PDF: <origin>/hooks/quotes/pdf/<id>.<secret>`. It works as an invoice's (`@oltrem/invoices`, The private PDF link; `0160`), and ends 30 days after the quote's last day.

The editor (`DocEditor`, `/ui/doc-editor.js`) posts without a script; with one it adds presets, live totals and a preview. Pasted sheet rows become lines; Enter goes to the next line, Ctrl+S saves; unsaved typing is kept a week and offered back.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /quotes` (`view`, `email`, `q`, `from`, `to`, `customer`, `min`, `max`, `by=next`) | `quotes.view` | As `GET /invoices`, with `stages` and `answers` |
| `POST /quotes` | `quotes.make` at the place | Makes a draft |
| `GET /quotes/:id` | `quotes.view` at its place | One, with whether the reader makes quotes there |
| `GET /quotes/:id/paper` | `quotes.view` at its place | The printable page, stamped with its state |
| `GET /quotes/:id/pdf` | `quotes.view` at its place | A PDF: a draft made now, DRAFT across it; a sent quote the copy kept at send (made and kept now if none); `version=` one sent before |
| `POST /quotes/:id` | `quotes.make` at its place | Changes a draft, as an invoice's; `PATCH` changes only what is given (`discountPercent`, or `discountAmount` on top, `addLines`, `editLines` by a line's text, `validUntil`, `title`, `note`), on a sent quote's next version (`amend.ts`) |
| `POST /quotes/:id/send`, `/resend` | `quotes.make` at its place | Sends a draft (`message` tops the email; `email: false` only marks it as sent, `byHand` until one goes), or emails an open one again under a new key; answers `told` and `waiting` |
| `POST /quotes/preview` | `quotes.view` | Paper and totals for a body, not saved (the live preview) |
| `GET`, `PUT /quotes/settings` | `quotes.view`; `quotes.make` company-wide | What a new quote starts with |
| `POST /quotes/:id/duplicate`, `/withdraw` | `quotes.make` at its place | A new draft with the same lines; withdraws a draft or sent one |
| `POST /quotes/:id/revise`, `/unrevise` | `quotes.make` at its place | Opens a sent or declined quote as a draft of its next version, or drops that draft. Until it is sent the customer's link gives the version before, kept whole in `revised` (`0236`) |
| `POST /quotes/:id/accept-for`, `/decline-for` | `quotes.make` at its place, `ai: ask` | A person records the customer's answer to a sent quote, even past its last day: `name` (to accept, 100), `po` (60), `picked` (indexes of the optional lines taken; the rest are left out) |
| `POST /quotes/:id/sign`, `/unsign`; `GET /signer` | `quotes.make` at its place, `sign` `ai: ask` | Sends a sent quote, in date, to sign online (`name`, 100; `message`, 1,000), or calls it off; `/signer` names the connected service or null |

Module parts: search, related (by email, `deal=`, `company=` or `contact=`), Needs you (accepted in the last week, an emailed yes), Reports under Money (sent, accepted, value, win rate) and the privacy answer (linking `/quotes?email=`).

Letters (`src/emails.ts`): beside `text`, a customer's message carries `letter` (core-module `letter.ts`), which the email module draws. **Accept this quote** opens a reply already written; Mail's `replied` hook hands the reply to `mailReplied` (`src/heard.ts`), which keeps a proven yes to the version that is out (told by the mail key, else the subject’s `v2`) in `heard` (`0303`). The quote then shows it with **Mark it accepted**; nothing changes before that press.

Signed online (`src/signing.ts`, `0323`): the service an Owner connected under Integrations (`signing`) emails the customer. The request is written before it is asked, so two presses send one; with no clear answer it is `asking`, and never sent again by itself. Job `quotes.signing` (15 min, 5 a run; asks less often as days pass) reads each: signed, the quote is accepted, also past its last day, and the signed copy is its PDF; turned down, run out or undelivered, it waits in Needs you. Revised or answered here, it is called off there.

Follow-ups (off by default): rule `off`, `3`, `3,7` or `7,14` (days after sending), from the quote's `follow_up` (`0153`), else `quotes.follow_up_companies` (500 at most), else `quotes.follow_up`; the editor's row and company tick need `quotes.make`. Job `quotes.follow-ups` emails a sent, valid quote's customer once per rule day, 100 a run, until they say yes.

Costs: a line may carry `cost` (smallest units, in the lines JSON). Quotes only: invoices drop it (`checkedDocument` `withCost`). Without `quotes.costs.edit` at the place, every answer drops it, a body that sets one is refused `403`, and a save keeps each stored line's cost by the same text and `productId` (`carryCosts`); a renamed line loses it. The paper, PDF, emails, door, export and traveler never print it. With it, the editor shows a Cost box and a Margin. `QuotePlace` and `QuoteView` carry `canCost`.

Templates: **Save as template** copies a quote into `quotes_quotes` with `template = 1` (`0170`, index `quotes_quotes_templates`), a number below zero and no customer; every other read adds `template = 0`. Routes (`quotes.make`, own-only, 100 at most): `POST /quotes/:id/template`, `GET /templates`, `GET`/`POST /templates/:id` (rename), `/remove`, `/make`. Pages: `/quotes/templates`, New quote (`?template=<id>`).

Questions: `POST /quotes/:id/questions` and `.../:qid/answer` (`quotes.make`, own-only) write `quotes.question` and `quotes.answer` rows of the audit log.

Traveler: where the client passes `traveler` (manufacturing is mounted), `GET /quotes/:id/traveler` makes an accepted quote's PDF (as the PDF's rights): a page for each counted line with its details and steps from the Process detail (`PdfOptions.sheets`), no costs.

CRM sync: `/quotes/new?email=&deal=&company=&contact=&product=` fills the pickers, and a deal its name, first line and email (checked on save). Find a customer also reads `GET /customers/past`, here and in invoices. An accepted quote offers Mark the deal won. The `event` hook tells the CRM's timeline of sent, resent, accepted, declined and withdrawn; `quotes.accept_wins` (off) also calls `won` on an acceptance.

Audited, refusals too: `quotes.create`, `.change`, `.send`, `.resend`, `.revise`, `.unrevise`, `.withdraw`, `.template`, `.question`, `.answer`, and `quotes.accept` or `.decline` (the customers' door; `by: staff` when a person records it).

## Tables and errors

| Migration | Adds |
|---|---|
| `0041` | `quotes_quotes`: one row a quote, lines as JSON, total, dates; the number unique in the company |
| `0150` | Links, words, discounts, taxes, schedule, `subtotal`, `tax_total`, `version` |

Block `38xx`: `KIT-E-3801` the quote can no longer change that way. `KIT-E-3804` the signing service did not take it, or none is connected.

## Tests

Under `test/`, each file's opening comment says what it proves.


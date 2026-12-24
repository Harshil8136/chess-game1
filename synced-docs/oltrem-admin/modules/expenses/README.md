# @oltrem/expenses

People claim back what they spent for the company, with a photo of the receipt ("Printer ink,
42.80"). A claim belongs to a place, whose roles decide who claims and who answers. Nobody approves
or pays their own claim while someone else decides there; an answer is final and a no says why.
Whoever decides marks it paid once the money is sent. The claimant is emailed each step, once Undo
is over, and sees what is still owed; the deciders download a month, with its receipts, for the
accountant.

## Using it

```ts
const expenses = createExpenses<Env>({
  bindings: (env) => ({ db: env.DB, bucket: env.FILES }), // receipts under `expenses/`
  config: settingsFor, // expenses.currency
  timeZone: clock, // the company clock (regionOf, timeZoneFor)
  outbox, // the news waits here until Undo is over; without one it is sent at once
  send: tell('expenses', EXPENSE_MESSAGE.id), // through the email module
  billing, // a claim for a client goes on their invoice (`Billing` in src/bill.ts)
});
const modules = [iam.module, /* ... */ withPages(expenses.module, expensesPages)];
```

Without the
bucket (the client's one R2 bucket, apart from the drive) claims have no receipts; without `send`
nobody is emailed. No binding, secret or variable.

Two capabilities on bit plane 23, read at the claim's place: `expenses.claim` and `expenses.decide`
(see claims and receipts, approve, decline, mark paid, download a month). The claimant always sees
their own, and adds or replaces the receipt or withdraws while it waits (`expenses.self`, every
account); anyone else cannot open a claim or its receipt.

**One's own claim.** An Owner or the Vendor answers and pays their own when no other person who is
on may decide at its place, so a company of one is never stuck; the audit row says `self: true` and nobody is emailed. Once someone
else decides there, it waits for them (`KIT-E-3301`).

## A claim

Limits are `LIMITS` in `src/expenses.ts`.

| Part | What it is |
|---|---|
| Amount | 12.50, 12,50 or 1,234.50; kept in the smallest unit |
| Currency | `expenses.currency` (empty: the portal's currency) at the claim; kept; sums by currency |
| Category | `CATEGORIES`: travel, meals, supplies, equipment, services, other |
| What for, where | `description` (1,000), `merchant` (200); the day spent is today or before |
| Receipt | `RECEIPT_TYPES` (PNG, JPEG, WebP, HEIC, HEIF, PDF), `receipt` (10 MB), with the claim or later while it waits (`KIT-E-3303`). With AI on, a photo fills New expense's empty boxes; beside it stand each value and where it went, the model, or why it failed and Try again (`/ui/pic.js`) |
| State | `STATES`: waiting, approved or declined once, paid; withdrawn while waiting. Only a claim in the right state changes, so two answers give one (`KIT-E-3302`) |
| Kept for later | As typed so far with its receipt, 20 a person (`kept` JSON, `0252`), seen by its person alone; the row stands as withdrawn, so nothing counts it, until it is sent |
| For a client | `client`, asked while Billing is on. After its yes, whoever decides and makes invoices there puts it on that client's waiting draft or a new one (`billing`, `invoice_id`, `0253`); a voided invoice frees it. The receipt stays here |
| Which job | `job`, `job_name` (`0340`): today's visit, a project or none (`src/job.ts`); Job profit offers it first |
| Company card | `card`: a yes settles it, nobody is paid back |
| The answer | Who, when, a reason (always for a no, `reason` 1,000); who marked it paid and when |

A receipt goes only to the claimant and the deciders, under a sandboxing policy.

Each upload has a new key and the row changes only while the claim waits
(`receipt_key`, migration `0224`), so a slow upload cannot replace the receipt of a claim answered
meanwhile; the one it replaces is deleted.

## Pages and routes

| Path | Shows |
|---|---|
| `/expenses` (To answer) | What waits, by person; the open claim's receipt beside it, what to look at first, **Say no** (with why) and **Yes, pay it**, then the next opens; **Yes to the clear ones** in one press. Whoever only claims goes to Yours |
| `/expenses/pay` (To pay) | By person: the total to send by currency, one **I paid it**; six months and the downloads |
| `/expenses/yours` (Yours) | The claim, photo first, and one's own with who each waits for. The kind follows the place typed; the same amount and day again is said before sending (`GET /same`). A refused receipt keeps the claim |
| `/expenses/:id` | One claim whole, with what the reader may do |

**Undo.** An answer or a payment is taken back for 25 seconds (`UNDO`, `src/answers.ts`), the page
offering it for 20: the news waits 30 in the outbox and is read from the claim as it then is, one
email a person. **What to look at first** (`src/checks.ts`), in words, never a score: no receipt;
the same person, amount and day claimed before; more than three times the person's average for the
kind, from five approved claims in a year. A batch approves only claims with none.
`/ui/expenses.js` makes a large or HEIC photo a JPEG of 2,000 points at most and builds the month's
ZIP.

| Route | Needs | What it does |
|---|---|---|
| `GET /claims` (`view` `VIEWS`: mine, waiting, approved) | `expenses.self` | `listed` (100), the oldest first, with places, counts, what is owed and currency; by default waiting for a decider, else their own |
| `POST /claims`, `POST /claims/later` | `expenses.claim` at the place | Claims, or sends one kept (`id`); keeps one |
| `DELETE /claims/:id` | `expenses.self`, claimant | Removes one kept, with its receipt |
| `GET /claims/:id` | `expenses.self`, claimant or decider | One, with what the reader may do |
| `PUT /claims/:id/receipt?name=` | `expenses.self`, claimant while waiting | The body is the file with its type |
| `GET /claims/:id/receipt` (`inline=1`) | `expenses.self`, claimant or decider | A download or a photo in place (`KIT-E-3304` with none) |
| `POST /claims/:id/answer`, `/paid` | `expenses.decide` at its place (one's own as above) | Approve, decline with a reason, or mark an approved one paid; answers `at`, for Undo |
| `POST /claims/:id/invoice` | `expenses.decide` and `billing.capability` at its place | Puts it on the draft for `email`, once (`KIT-E-3305`) |
| `POST /approved`, `/paid` | `expenses.decide` | Several at once (`ids`): those still in the right state, approve only without a flag; answers what it changed |
| `POST /undo` | `expenses.decide` | Takes back what the person did at `at`, while nobody was told |
| `POST /claims/:id/ask` | `expenses.decide` | Emails the claimant for the missing receipt, once a day |
| `GET /month?month=` | `expenses.decide` | Approved by month, six of them, and by kind |
| `POST /claims/:id/withdraw` | `expenses.self`, claimant | Withdraws while waiting |
| `GET /tax?from=&to=` | `expenses.export` | That tax in approved and paid claims, by currency |
| `GET /export?month=2026-10` (or `2026`; `receipts=1`) | `expenses.export` | Approved and paid claims where the person decides, as CSV (formulas defused), `exported` (5,000); with receipts, as text beside their ids and names |

Module parts: Needs you, Reports under Money, and the privacy answer (every claim a person made). Audited, refusals too: `expenses.claim`, `.receipt`, `.approve`, `.decline`, `.pay`,
`.undo`, `.ask`, `.withdraw`, `.keep`, `.remove`, `.invoice`, `.export`; an automation can follow `expenses.claim` or `.approve`.

## Table and errors

`expenses_claims` (`0033`), with `receipt_key` (`0224`), `kept` (`0252`), `client` and `invoice_id` (`0253`), `tax` (`0288`: the sales tax in the amount, or null).

Block `33xx`: `KIT-E-3301` not one's own while someone else decides, `3302` it can no longer change
that way, `3303` that receipt cannot be kept, `3304` no receipt, `3305` not billable. 

Not built: mileage and per-diem; limits and two answers above an amount; reading the amount from the
photo; paying from the portal; receipts in the files' storage check.

## Tests

Each file under `test/` opens with what it covers.

**Home figures.** `home:` is `spent`: claims approved or paid in the period, in the main currency, with a chart.

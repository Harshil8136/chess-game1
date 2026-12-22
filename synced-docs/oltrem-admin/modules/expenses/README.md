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
  send: async (env, m) => {
    await email.send(env, {
      tenantId: m.tenantId,
      template: EXPENSE_MESSAGE.id,
      to: [{ email: m.to }],
      data: { subject: m.subject, text: m.text },
      messageKey: m.key,
    });
  },
});
const modules = [iam.module, /* ... */ withPages(expenses.module, expensesPages)];
```

It returns `store` and the manifest and stands on IAM, the audit log and settings. Without the
bucket (the client's one R2 bucket, apart from the drive) claims have no receipts; without `send`
nobody is emailed. No binding, secret or variable.

Two capabilities on bit plane 23, read at the claim's place: `expenses.claim` and `expenses.decide`
(see claims and receipts, approve, decline, mark paid, download a month). The claimant always sees
their own, and adds or replaces the receipt or withdraws while it waits (`expenses.self`, every
account); anyone else cannot open a claim or its receipt.

**One's own claim.** An Owner or the Vendor answers and pays their own when no other person who is
on may decide at its place, so a company of one is never stuck; at most ten possible deciders are
checked (with more, it waits). The audit row says `self: true` and nobody is emailed. Once someone
else decides there, it waits for them (`KIT-E-3301`). Who decides is read from compiled access, so
a deny or override counts.

## A claim

Limits are `LIMITS` in `src/expenses.ts`.

| Part | What it is |
|---|---|
| Amount | 12.50, 12,50 or 1,234.50; kept in the smallest unit |
| Currency | `expenses.currency` (empty: the portal's currency) at the claim; kept; sums by currency |
| Category | `CATEGORIES`: travel, meals, supplies, equipment, services, other |
| What for, where | `description` (1,000), `merchant` (200); the day spent is today or before |
| Receipt | `RECEIPT_TYPES` (PNG, JPEG, WebP, HEIC, HEIF, PDF), `receipt` (10 MB), with the claim or later while it waits (`KIT-E-3303`) |
| State | `STATES`: waiting, approved or declined once, paid; withdrawn while waiting. Only a claim in the right state changes, so two answers give one (`KIT-E-3302`) |
| The answer | Who, when, a reason (always for a no, `reason` 1,000); who marked it paid and when |

A receipt goes only to the claimant and the deciders, as a download or a photo in place, under a
sandboxing policy, its type never sniffed.

A receipt is kept under a new key at each upload and the row changes only while the claim waits
(`receipt_key`, migration `0224`), so a slow upload cannot replace the receipt of a claim answered
meanwhile; the one it replaces is deleted.

## Pages and routes

| Path | Shows |
|---|---|
| `/expenses` (To answer) | What waits, by person; the open claim's receipt beside it, what to look at first, **Say no** (with why) and **Yes, pay it**, then the next opens; **Yes to the clear ones** in one press. With no claim ever: the kinds and what happens. Whoever only claims goes to Yours |
| `/expenses/pay` (To pay) | By person: the total to send, a line for each currency, their claims, one **I paid it**; six months, what it was for, and the downloads |
| `/expenses/yours` (Yours) | The claim, photo first (camera, file, drop or paste), and one's own with where each one is. A refused receipt keeps the claim and says so |
| `/expenses/:id` | One claim whole, with what the reader may do |

**Undo.** An answer or a payment is taken back for 25 seconds (`UNDO`, `src/answers.ts`), the page
offering it for 20: the news waits 30 in the outbox and is read from the claim as it then is, one
email a person. **What to look at first** (`src/checks.ts`), in words, never a score: no receipt;
the same person, amount and day claimed before; more than three times the person's average for the
kind, from five approved claims in a year. A batch approves only claims with none.
`/ui/expenses.js` shows the chosen photo, makes a large or HEIC one a JPEG of 2,000 points at most,
and builds the month's ZIP in the browser, so the Worker only hands over files.

| Route | Needs | What it does |
|---|---|---|
| `GET /claims` (`view` `VIEWS`: mine, waiting, approved) | `expenses.self` | `listed` (100), the oldest first, at the places filtered in SQL, with places, the counts of every claim waiting, what is owed and currency; by default waiting for a decider, else their own |
| `POST /claims` | `expenses.claim` at the place | Claims |
| `GET /claims/:id` | `expenses.self`, claimant or decider | One, with what the reader may do |
| `PUT /claims/:id/receipt?name=` | `expenses.self`, claimant while waiting | The body is the file with its type; one without a length is read up to the limit |
| `GET /claims/:id/receipt` (`inline=1`) | `expenses.self`, claimant or decider | A download or a photo in place (`KIT-E-3304` with none) |
| `POST /claims/:id/answer`, `/paid` | `expenses.decide` at its place (one's own as above) | Approve or decline (a no with its reason), or mark an approved one paid; answers `at`, for Undo |
| `POST /approved`, `/paid` | `expenses.decide` | Several at once (`ids`): only those still in the right state, for approve only without a flag; answers the ids it changed |
| `POST /undo` | `expenses.decide` | Takes back what the person did at `at`, while nobody was told |
| `POST /claims/:id/ask` | `expenses.decide` | Emails the claimant for the missing receipt, once a day |
| `GET /month?month=` | `expenses.decide` | Approved by month, six of them, and by kind |
| `POST /claims/:id/withdraw` | `expenses.self`, claimant | Withdraws while waiting |
| `GET /export?month=2026-10` (or `2026`; `receipts=1`) | `expenses.export` | The month's or year's approved and paid claims where the person decides, by day, as CSV (plain digits, formulas defused), `exported` (5,000), named `-first-5000` past it; with receipts, as text beside their ids and names |

Module parts: Needs you (waiting answers, approved ones to pay with their sum), Reports under Money
(made, claimed, paid back, waiting, per day and by category), and the privacy answer (every claim a
person made). Audited, refusals too: `expenses.claim`, `.receipt`, `.approve`, `.decline`, `.pay`,
`.undo`, `.ask`, `.withdraw`, `.export` (month and rows); an automation can follow `expenses.claim` or `.approve`.

## Table and errors

Migration `0033`: `expenses_claims` (place, claimant, day, amount and currency, category, where, what
for, the receipt's name, type and size, state, the answer, who paid and when); `0224` adds
`receipt_key`.

Block `33xx`: `KIT-E-3301` not one's own while someone else decides, `3302` it can no longer change
that way, `3303` that receipt cannot be kept, `3304` no receipt. Bad input or a no without a reason
is `KIT-E-0422`, no capability `KIT-E-0403`.

Not built: mileage and per-diem; limits by category or role and two answers above an amount;
reading the amount from the photo; paying from the portal; the files' storage check counting
receipts (they count towards the bucket's 10 GB).

## Tests

`test/expenses.test.ts`, with a bucket: the manifest; claims only where allowed, every field checked, refusals audited; receipts (claimant only, type and length checked, served to deciders); what waits for each decider, never their own; answered and paid once, the four emails; withdrawn only by the claimant while waiting; the month's CSV (defused, capability, audited); privacy; an Owner's own claim (`self: true`, no email); amount formats. `test/answers.test.ts`: several at once with one changed meanwhile, paid from two screens counts once, Undo in time and late, one email a person, the flags, asking for a receipt, the month and its files. The client template's screens journey claims with a receipt photo, is refused three decimals, and withdraws; `packages/screens/test/expenses.test.ts` reads the ZIP back.

**Home figures (round 17 v2).** `home:` is `spent` (claims approved or paid in the period by the day spent, in the currency with most, with a chart; no budget exists in the portal, so none is shown).

---
title: "Quote follow-ups and an invoice for each payment part"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# Quote follow-ups and part invoices

**Changed.** (1) A sent quote nobody answered is emailed again, off unless asked. Quote settings
hold `quotes.follow_up` (`off`, `3`, `3,7`, `7,14` days after sending); `quotes.follow_up_companies`
maps a CRM company to a rule (500 at most); each quote has its own, `follow_up` (migration `0153`,
empty means use the company's, then the portal's). The editor has a Follow-up emails row and a tick,
"Use for every quote to this company". (2) An accepted quote with a payment schedule of two or more
parts is invoiced a part at a time, by a button; an invoice made from a quote now keeps `quoteId`.
**Why.** Quotes went quiet, and a deposit and a final payment were one invoice.

| Part | Before | Now |
|---|---|---|
| Reminder | none | job `quotes.follow-ups`, daily, key `quotes.follow-up:<id>:<N>` |
| Rule | none | quote, else company, else portal (`followUpRule`) |
| Invoice from a quote | one, no `quoteId`, no taxes | whole with `quoteId`, its discounts, charges and taxes; or `&part=<n>`, one line, taxes copied |

```mermaid
flowchart LR
  J[daily job] --> Q[sent quotes, last 15 days, still open] --> R{rule: quote, company, portal}
  R -->|today is sent day + N| M[email, once by key]
  A[accepted quote] --> P[first unbilled part] -->|button| I[draft: part share before tax]
```

**Free plan.** One read a day through the partial index quotes_quotes_sent (0154, review fix), 200 rows at most, 100 emails; no new table, binding or
variable. Parts come from running shares, so they add up to the quote before tax to the cent.

**Left.** No "follow-up sent" line on the quote's history (it would need a read of the outbox). A
part draft puts the quote's taxes on its one line, so a quote with untaxed lines may differ by tax.

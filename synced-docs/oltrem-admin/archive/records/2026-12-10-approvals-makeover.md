---
title: "Approvals made over: types and amounts, Needs info, comments, rules and stand-ins"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [this commit, 8adbba9]
---

# Approvals made over: types and amounts, Needs info, comments, rules and stand-ins

**Changed.** Phase 1 (8adbba9) gave the list search, a filter and Approve several, and the request
page fact cards, a timeline and a foot bar. This batch adds what a request is (type, amount and
currency, vendor, link), a decider's question that waits on the asker's reply (Needs info),
comments, and simple rules: a type at or over an amount names one person, who may name a stand-in
until a day. An AI app never approves or declines.
**Why.** The owner's ask of 10 Dec ("transform Approvals completely") and his three picks the same
day: AI only asks and follows up; simple rules by type and amount; approve from the email (next).

| | Before | After |
|---|---|---|
| A request | a title, details, a day | also a type, an amount, a vendor, a link |
| A question back | none: decline and ask again | More info; it waits on the reply, both emailed |
| Who answers | anyone deciding at the place | the same, or the one person a rule names (or their stand-in) |
| Steps shown | asked and answered | every audit row: asked, comments, questions, replies, the answer |
| An AI app's key | could answer with the capability | refused; a person answers |

```mermaid
flowchart LR
  A[ask: type, amount] --> R{a rule met?}
  R -->|no| D[anyone deciding at the place]
  R -->|yes| N[the person named, or their stand-in]
  D & N --> Q[More info?] -->|reply| D & N
  D & N --> Y[Approve or Decline]
```

**No events table.** The review asked: comments, questions and replies are `approvals.comment`,
`.info` and `.reply` audit rows (target = the request, indexed), read back for the page. The
state CHECK has no fifth state, so Needs info is the `info_asked` column. Migration 0167.

**Checked.** See the commit message for `pnpm verify`; the pages in Chromium at 390 and 1440 px;
phone tests P1741-P1744 and P1752. Not checked: a real email to a stand-in.

**Phase 4.** Quotes, invoices and deals have Ask for approval (the Ask dialog filled in from the
address, checked again). The decider's email opens Approve asked: one press, nothing on open. An
Owner or the Vendor answers in place of a rule's decider (review: never stuck), said in the row
and the timeline. AI tools to read, reply, comment, withdraw; the AI door refuses an answer, the
rules, a stand-in and Approve several as well as `answer` itself. Phone tests P1753-P1755.

**Look, his 04:43Z "neon, not professional".** The request page drops the tinted fact cards and
coloured blocks: a mark and one line under the title, a quiet Summary card (label over value)
beside plain Details and Activity cards. The list sits in one card whose tick bar shows once a
row is ticked; Ask for approval is on the title's line and Rules is a tab. A key that asked shows
by its name. The floating decision bar lost its accent tint (the quote editor's too). P1767-P1769.

**Last parts, his 11 Dec "begin all".** Change it (while waiting: the new one is asked, then the
old withdrawn) and Ask again on a request; daily reminders, off by default; Ask for approval on a
receiving item on order, as a purchase with its vendor. Phone tests in docs/phone-tests-flows.md.

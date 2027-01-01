# @oltrem/approvals

Someone asks for a yes and someone else gives it or not ("A new laptop for the front desk"). A
request belongs to a place, whose roles decide who asks and who answers. Nobody answers their own
(save an Owner or the Vendor alone there); an answer is final, a no says why. Deciders see it on
Home and in the bell; the asker is told. An automation can follow a step, or ask and wait
for the answer (`approvals.steps`; the person who published it is the asker).

## Using it

```ts
const approvals = createApprovals<Env>({
  bindings: (env) => ({ db: env.DB }),
  send: (env, m) => sendMail(env, APPROVAL_MESSAGE.id, m), // to, subject, text, key
});
const modules = [iam.module, /* ... */ withPages(approvals.module, approvalsPages)];
```

Without `send` nobody is emailed. No binding, secret or variable.

Two capabilities on bit plane 19, read at the request's place: `approvals.ask` and
`approvals.decide`. The asker always sees and may withdraw their own while it waits
(`approvals.self`, every account); anyone else cannot open one.

**One's own request.** An Owner or the Vendor may answer their own when no other person of the
company decides at its place, read from each active person's access now (the Vendor never counts as
the other); at most `DECIDERS_CHECKED` (10, `@oltrem/iam`) are checked, and with more it waits. The audit row says
`self: true` and no email goes. While another person decides there, `KIT-E-3001`. Anyone else whose
request nobody can answer is told so, with a link to invite the right person.

**AI changes** (`aiHolds`): `askForAi` files one as the key at its place;
Approve sends it at once as the key (`attach`). A refusal or failure is reported and the yes
stands; the page's history says the change was not made, and why (audit `approvals.unsent`). Only a
request the named key itself asked is ever sent, and `ask` refuses details written as a held change.
It can be resent with `approval` within `AI_YES_HOURS`,
unchanged, it shares that Idempotency-Key, so it runs once. An AI app never approves or
declines: `answer` refuses a key's account.

**Rules** (`approvals.rules`, set on Settings, `/approvals/rules`, by someone who decides at the
company's top place): a type (or any) at or over an amount names one person; the highest amount met
wins; the row keeps `decider`. Only they, or their stand-in (`approvals.stand_ins`, each sets their own, until
a day), answer it, and must still decide at the place (`KIT-E-3003`); an Owner or the Vendor may
answer in their place (the row says `inPlaceOf`), so a decider away or gone never leaves one stuck.
`approvals.tell_deciders` (section Settings, off) emails them on a new request; its link opens the
request with Approve asked (`?open=approval-approve`), so one press answers, and opening it changes
nothing (mail scanners open links).
`approvals.reminders` (section Settings, off) runs a daily job: the person a rule names, or their
stand-in, is emailed once on the day a request is needed, once the day after, and once three days
after asking when it has no day; one that waits for a reply is skipped.

**Asking from a record.** A quote, an invoice and a deal have **Ask for approval** under More:
`askApprovalPath` (`@oltrem/core-module`) opens `/approvals` with the Ask panel filled in (type
other, title, amount, currency, link back); each field is checked again, and someone who may not
ask is told so. A receiving item on order asks as a purchase, with its
vendor. On a request, **Ask again** opens the form filled from it, and the asker's **Change it**
(while it waits) asks the changed one first, then withdraws the old (`replaces`); one answered
meanwhile stays.

**AI apps** use `find_approvals`, `read_approval`, `ask_approval`, `reply_approval`,
`comment_approval` and `withdraw_approval`. The AI door also refuses an answer, the rules, a
stand-in and Approve several (`refusalOf`, `@oltrem/core-http`).

## A request

Limits are `LIMITS` in `src/approvals.ts`.

| Part | What it is |
|---|---|
| Title, details | `title` (200); `details` (4,000) |
| Type, amount | `KINDS`: purchase, discount, access, other (days off and expenses have their own modules); an amount in cents with a three-letter currency (the portal's by default) |
| Vendor, link | `vendor` (200); `link`, an http(s) address (500) |
| Needs info | `info_asked`: a decider's question; the asker's reply clears it (state stays waiting) |
| Needed by | A day or none; the soonest first |
| State | `STATES`: waiting, then approved, declined or withdrawn, once; only a waiting one changes, so two answers give one (`KIT-E-3002`) |
| The answer | Who, when, a note (always for a no, `note` 1,000) |

## Pages and routes

| Path | Shows |
|---|---|
| `/approvals` | One answer (`GET /board`, `page-model.ts`) the browser keeps sealed, drawn in ways that share every press (`approvals-way.js`): **the path**, **the desk** or **sentences**. Views, search, filter and sort are kept in the address. **Approve** is one press, sent when its Undo runs out or the page is left; an AI change opens first. `?ask=<id>` opens a request in the side panel. **Ask for approval** opens `/approvals/ask` there. |
| `/approvals/ask` | The Ask form alone, for the side panel, filled from the address, or by `?change=` or `?again=<id>` |
| `/approvals/rules` | **Settings**, for people who decide: a line of steps for each type (press one to pick who, with Undo), an amount to try, **While you are away** (the last day from their time off), the two emails |
| `/approvals/:id` | Who and how much, why, **is this usual?** (`usual.tsx` over `know.ts`: the last one alike or the usual discount, this type this month, the vendor this year; rules, never AI), then **Approve** (one press, `approvals.js`), **Decline** with a reason and **Ask**; what happened and a comment; an AI change's fields, the raw call under Technical details; Change it, Ask again, Withdraw it under More |

| Route | Needs | What it does |
|---|---|---|
| `GET /requests` (`view` `VIEWS`: waiting, mine, answered; `q`, `who`, `from`, `to`) | `approvals.self` | `listed` (100) from `scanned` (500), narrowed, with places and counts; by default waiting for a decider, else their own |
| `GET /board` (`before`) | `approvals.self` | All the page draws in one answer (`page-model.ts`, capped with `more`); `before`: older answers |
| `POST /requests` | `approvals.ask` at the place | Asks |
| `GET /requests/:id` | `approvals.self`, asker or decider | One, with what the person may do and `change` |
| `POST /requests/:id/answer` | `approvals.decide` at its place (one's own as above) | Approve or decline, a no with its note; the asker emailed unless their own |
| `GET /rights?cap=`, `POST /rights` (`cap`, `days` 30m, 120m, 1, 7 or 0, `why`, `chat`) | `approvals.self` | A request for one right (`rights.ts`), as Ask AI fills it: a yes gives it through IAM for the days the answerer picks, only what they hold; one on the Vendor's floor only beside another of its module; never by bulk |
| `works` (`src/works.ts`, no route) | `approvals.ask` | A part files a request whose yes does its work, as who says it, taken back if the yes fails: `automations.publish`. Answered on its page, never by bulk |
| `POST /requests/:id/info`, `/reply`, `/comment` (`text`) | decider; asker; either | Ask for more (asker emailed); reply (the questioner emailed); comment |
| `GET /settings`, `PUT /settings` (`rules`, `tellDeciders`, `remind`: what is sent is saved), `PUT /stand-in` | self; decider at the top; decider | The rules, emails and stand-ins; change them; name one's own stand-in or none |
| `GET /deciders` | `approvals.decide` | Who a step or a stand-in may name, with names |
| `POST /requests/:id/withdraw` | `approvals.self`, asker | While it waits |
| `POST /bulk/approve` (`ids`) | `approvals.decide` | `approveMany`: each as one answer, `approvedAtOnce` (5) a press; an AI change refused |

Needs you counts what waits; search reads titles of one's own and where one decides. Audited, refusals too: `approvals.ask`, `.approve`, `.decline`, `.withdraw`,
`.info`, `.reply`, `.comment`, `.unsent`. What happened reads those audit rows; the
audit archive moves older ones out.

## Table and errors

Baseline `approvals_requests` (place, title, details, needed by, state, asker, the answer); `0167`
adds kind, amount, currency, vendor, link, info_asked, decider. Block `30xx`: `KIT-E-3001` not
one's own, `3002` no longer waiting, `3003` a rule gives it to someone else. Bad input or a no without a
reason is `KIT-E-0422`, no capability `KIT-E-0403`.

**Home.** Needs you offers Approve in one press when exactly one waits.

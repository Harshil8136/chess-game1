# @oltrem/approvals

Someone asks for a yes and someone else gives it or not ("A new laptop for the front desk"). A
request belongs to a place, whose roles decide who asks and who answers. Nobody answers their own
(save an Owner or the Vendor alone there); an answer is final and a no says why. Deciders see what
waits on Home; the asker is emailed the answer. An automation can follow each step.

## Using it

```ts
const approvals = createApprovals<Env>({
  bindings: (env) => ({ db: env.DB }),
  send: async (env, m) => {
    await email.send(env, {
      tenantId: m.tenantId,
      template: APPROVAL_MESSAGE.id,
      to: [{ email: m.to }],
      data: { subject: m.subject, text: m.text },
      messageKey: m.key,
    });
  },
});
const modules = [iam.module, /* ... */ withPages(approvals.module, approvalsPages)];
```

It returns `store` and the manifest and stands on IAM and the audit log; without `send` nobody is
emailed. No binding, secret or variable.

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

**Rules** (`approvals.rules`, set on `/approvals/rules` by someone who decides at the company's top
place): a type (or any) at or over an amount names one person; the highest amount met wins; the
row keeps `decider`. Only they, or their stand-in (`approvals.stand_ins`, each sets their own, until
a day), answer it, and must still decide at the place (`KIT-E-3003`); an Owner or the Vendor may
answer in their place (the row says `inPlaceOf`), so a decider away or gone never leaves one stuck.
`approvals.tell_deciders` (section Settings, off) emails them on a new request; its link opens the
request with Approve asked (`?open=approval-approve`), so one press answers, and opening it changes
nothing (mail scanners open links).
`approvals.reminders` (section Settings, off) runs the daily job `approvals.reminders`: the person a
rule names, or their stand-in, is emailed once on the day a request is needed, once the day after,
and once three days after asking when it has no day (all of them, the oldest first, read
`LIMITS.reminders` at a time; addresses match whatever their capitals; key
`approvals.remind:<id>:<day>`); one waiting on more information is skipped.

**Asking from a record.** A quote, an invoice and a deal have **Ask for approval** under More:
`askApprovalPath` (`@oltrem/core-module`) opens `/approvals` with the Ask dialog filled in (type
other, title, amount, currency, link back); each field is checked again, and someone who may not
ask is told to contact their administrator. A receiving item on order asks as a purchase, with its
vendor. On a request, **Ask again** opens the dialog filled from it, and the asker's **Change it**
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
| `/approvals` | Chips For you (own ones too where they may answer alone), Asked by you, Answered; search and Filter (asked by, days asked), kept across chips; **Ask for approval** and **Rules** on the title's line; one card of rows (mark, title on one line, type and amount, asker or the key's name, how long ago, needed by, late in red); on For you, tick and **Approve** several in a bar shown once a row is ticked (asked first; AI changes left for their own page) |
| `/approvals/rules` | The rules as rows (two spare to add), read-only to others; **While you are away** to name a stand-in |
| `/approvals/:id` | Title with its mark and one line (type, amount, place); a Summary card beside the work (amount, then status, type, location, asker, asked, needed by, decider, vendor, link, answer); a Needs info notice with the reply box; notices for one's own or nobody to answer; an AI change as **What will change** (its fields, raw call under Technical details, until when it may be sent); Activity timeline (its audit rows) with a comment box; **More info**, **Decline** (a quick reason, a note for Other) and **Approve** (confirmed) in a bar along the foot; **Withdraw it** (confirmed) in the head |

| Route | Needs | What it does |
|---|---|---|
| `GET /requests` (`view` `VIEWS`: waiting, mine, answered; `q`, `who`, `from`, `to`) | `approvals.self` | `listed` (100) from `scanned` (500), narrowed, with places and counts (not narrowed); by default waiting for a decider, else their own |
| `POST /requests` | `approvals.ask` at the place | Asks |
| `GET /requests/:id` | `approvals.self`, asker or decider | One, with what the person may do and `change` (an AI change read back) |
| `POST /requests/:id/answer` | `approvals.decide` at its place (one's own as above) | Approve or decline, a no with its note; the asker emailed unless their own |
| `GET /rights?cap=`, `POST /rights` (`cap`, `days` 1, 7 or 0, `why`, `chat`) | `approvals.self` | A request for one right (`rights.ts`), as Ask AI fills it: a yes gives it through IAM for the days the answerer picks, only what they hold; never by bulk |
| `POST /requests/:id/info`, `/reply`, `/comment` (`text`) | decider; asker; either | Ask for more (asker emailed); reply (the questioner emailed); comment |
| `GET /settings`, `PUT /settings` (`rules`), `PUT /stand-in` | self; decider at the top; decider | The rules and stand-ins; change the rules; name one's own stand-in or none |
| `POST /requests/:id/withdraw` | `approvals.self`, asker | While it waits |
| `POST /bulk/approve` (`ids`) | `approvals.decide` | `approveMany`: each as one answer, `approvedAtOnce` (5) a press; an AI change refused |

Module parts: Needs you (waiting, and needed by today or earlier) and search (titles of one's own
and where one decides). Audited, refusals too: `approvals.ask`, `.approve`, `.decline`, `.withdraw`,
`.info`, `.reply`, `.comment`, `.unsent`. The page's steps are those audit rows (no table of its own); with the
audit archive on, older ones move to the archive.

## Table and errors

Baseline `approvals_requests` (place, title, details, needed by, state, asker, the answer); `0167`
adds kind, amount, currency, vendor, link, info_asked, decider. Block `30xx`: `KIT-E-3001` not
one's own, `3002` no longer waiting, `3003` a rule gives it to someone else. Bad input or a no without a
reason is `KIT-E-0422`, no capability `KIT-E-0403`.

Not built: two answers or answers in a row; reminders; files (a link does it); an email to every
decider at a place (only the person a rule names is told).

## Tests

| File | Covers |
|---|---|
| `test/approvals.test.ts` | The manifest; who may ask, refusals audited; what waits for each decider and Needs you; one request seen by asker and deciders only; answered once, a no with its reason, the email; withdrawn by the asker; search; an Owner, then the Vendor, answering their own alone (`self`); a request nobody can answer |
| `test/pages.test.ts` | Approve behind a confirmation; the two notices |
| `test/rights.test.ts` | A right asked for and given |

**Home figures (round 17 v2).** `home:` is `waiting` (requests at places the person decides, never their own). Needs you offers Approve as one press when exactly one request waits; a no says why, so Decline opens the page.

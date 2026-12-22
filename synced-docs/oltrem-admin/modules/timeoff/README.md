# @oltrem/timeoff

People ask for days off (vacation, sick leave, personal time) and someone else says yes or no. A
request belongs to a place, whose roles decide who asks and who answers. Nobody answers their own
while someone else decides there; an answer is final and a no says why. Nobody has two requests on
one day. With vacation days a year set, each person and the deciders see what was taken, asked and
left. Colleagues see who is off soon, never why.

## Using it

```ts
const timeoff = createTimeOff<Env>({
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // timeoff.days_per_year
  timeZone: clock, // the company clock (regionOf, timeZoneFor)
  send: async (env, m) => {
    await email.send(env, {
      tenantId: m.tenantId,
      template: TIMEOFF_MESSAGE.id,
      to: [{ email: m.to }],
      data: { subject: m.subject, text: m.text },
      messageKey: m.key,
    });
  },
});
const modules = [iam.module, /* ... */ withPages(timeoff.module, timeoffPages)];
```

It returns `store` and the manifest and stands on IAM, the audit log and settings; without `send`
nobody is emailed.

Bit plane 22, read at the location: `timeoff.ask` (ask, see who is off) and `timeoff.decide`
(answer, with kind and note; holidays and working days). Askers see and may withdraw their own
(`timeoff.self`); only they and deciders see kind, note and reason.

**One's own request.** An Owner or the Vendor answers their own when no other person who is on may
decide at its place, so a company of one is never stuck; at most ten possible deciders are checked
(with more, it waits). The audit row says `self: true` and nobody is emailed. Once someone else
decides there, it waits for them (`KIT-E-3201`). Who decides is read from compiled access.

## A request

Limits are `LIMITS` in `src/timeoff.ts`.

| Part | What it is |
|---|---|
| Kind | `KINDS`: vacation, sick, personal, other; only vacation counts against the days a year |
| Days | First and last, `span` (366) at most; counted when read; 0 refused, bar weekends |
| Note | `note` (1,000), for the deciders |
| State | `STATES`: waiting, approved or declined once, withdrawn |
| The answer | Who, when, a reason (always for a no, `reason` 1,000) |

A day already waiting or approved is refused in the statement that writes the row (`KIT-E-3202`);
only a waiting request is answered, so two answers give one (`KIT-E-3203`). Withdrawn while waiting,
or once approved until its first day, on the company's clock.

`timeoff.days_per_year` (`0`, none counted): vacation working days a calendar year. A request across
New Year counts in each; one past the days left is not refused, the count shows below zero in red.

## Holidays and working days

A holiday counts at its location and beneath. A person works Monday to Friday until a decider with
them at a location sets their days, from a day on. Lists (`src/holiday-lists.ts`): Canada (Ontario),
United States and Mexico federal; no weekend day is moved, Mexico's election days are left out.

## Pages and routes

| Path | Shows |
|---|---|
| `/timeoff` | Chips For you, Yours, Who is off (next `window` 14 days, with holidays), Holidays (a year's; add, fill, remove, working days); **Ask for time off**; this year's vacation |
| `/timeoff/:id` | One request; **Approve**, **Decline**, **Withdraw it** |

| Route | Needs | What it does |
|---|---|---|
| `GET /requests` (`view`: `VIEWS`) | `timeoff.self` | `listed` (100) from `scanned` (500); waiting for a decider, else their own |
| `POST /requests` | `timeoff.ask` at the place | Asks |
| `GET /requests/:id` | `timeoff.self`, asker or decider | One, with the asker's vacation and what the reader may do |
| `POST /requests/:id/answer` | `timeoff.decide` at its place (one's own as above) | Approve or decline, a no with its reason; the asker emailed unless their own |
| `POST /requests/:id/withdraw` | `timeoff.self`, asker | While waiting, or approved until it begins |
| `GET /holidays?year=` | `timeoff.self` | Those where they ask or decide |
| `POST /holidays`, `/fill`, `/:id/remove` | `timeoff.decide` there | Add, fill a list, remove |
| `GET`, `POST /weeks` | `timeoff.decide` | Working days (bit 0 Sunday) |

Also: Needs you, the privacy answer, `store.calendar` (own approved days and holidays, for
`@oltrem/connect`), `store.away` (CRM's shared leads) and `store.daysOff` (pay sheets). Changes are
audited, refusals too.

## Tables and errors

`timeoff_requests` (migration `0032`); `timeoff_holidays` and `timeoff_weeks` (`0234`).

Block `32xx`: `KIT-E-3201` not one's own while someone else decides, `3202` those days are already
asked for, `3203` it can no longer change, `3204` a holiday already. Bad input or a no without a reason is `KIT-E-0422`, no
capability `KIT-E-0403`.

Not built: half days and hours; days by person or
role, carried over; a shared calendar of who is off.

## Tests

| File | Covers |
|---|---|
| `test/timeoff.test.ts` | The manifest; who may ask, days and kind checked, never twice a day, refusals audited; what waits for each decider (never their own); who is off; answered once, a no with reason, the email; withdrawn until it begins; privacy; an Owner's own with nobody else deciding (`self: true`, no email); calendar items |
| `test/days.test.ts` | Real dates; own days and holidays counted |
| `test/holidays.test.ts` | Lists, permissions, inheritance, dated weeks, pay sheet |

The client template's screens test asks for time off as the Owner and withdraws it.

**Home figures (round 17 v2).** `home:` is `off` (people with approved time off from today through six days) and `today` (the person's own day off as a Today row).

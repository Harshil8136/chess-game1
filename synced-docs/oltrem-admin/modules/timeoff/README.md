# @oltrem/timeoff

People ask for days off and someone else says yes or no. A request belongs to a place, whose roles decide who asks and who answers. Nobody answers their own
while someone else decides there; a no says why, and an answer may be taken back for 10 minutes.
Nobody has two requests on one day. With vacation days a year set, each person and the deciders see what was taken, asked and
left. Colleagues see who is off, never why.

## Using it

`createTimeOff({ bindings, config, timeZone, send, shifts })`: the settings (`timeoff.days_per_year`),
the company clock, and, each optional, the messages and the weeks' shifts.

Bit plane 22, read at the location: `timeoff.ask` (ask, see who is off) and `timeoff.decide`
(answer, with kind and note; holidays and working days, never their own unless Owner or Vendor). Askers see and may withdraw their own
(`timeoff.self`); only they and deciders see kind, note and reason.

**One's own request.** An Owner or the Vendor answers their own when nobody else who is on may
decide at its place (ten possible deciders are checked; with more, it waits). The audit row says
`self: true` and nobody is told. Otherwise it waits for them (`KIT-E-3201`).

## A request

Limits are `LIMITS` in `src/timeoff.ts`.

| Part | What it is |
|---|---|
| Kind | `KINDS`: vacation, sick, personal, other; only vacation counts against the days a year |
| Days | First and last, `span` (366) at most; counted when read; 0 refused, bar weekends |
| Half | `am` or `pm` of one day, counted 0.5 everywhere |
| Note | `note` (1,000), for the deciders |
| State | `STATES`: waiting, approved or declined once, withdrawn |
| The answer | Who, when, a reason (always for a no, `reason` 1,000); its giver takes it back within `undo` minutes, unless the days were asked for again |

A day already waiting or approved is refused in the statement that writes the row (`KIT-E-3202`);
only a waiting request is answered (`KIT-E-3205`, with who answered first). Withdrawn while waiting,
or once approved until its first day, on the company's clock.

`timeoff.days_per_year` (`0`, no yearly number): vacation working days a calendar year. A request across
New Year counts in each; one past the days left is not refused, the count shows below zero in red.

## Holidays and working days

A holiday counts at its location and beneath. A person works Monday to Friday until a decider with
them at a location sets their days, from a day on. Lists (`src/holiday-lists.ts`): Canada (Ontario),
United States and Mexico federal; no weekend day is moved, no Mexican election days.

## Pages and routes

`/timeoff`: whoever decides gets a card per waiting request, with what an answer changes (shifts
that need someone, who else is off, days left), Approve and Decline; then five weeks of who is off.
An answer moves only its card, bar and counts (`data-glide`), with Undo. **Ask** (`?view=ask`, the page itself for who only asks) picks days with two
presses, each a link, counted by the server. `?view=holidays`; `/timeoff/:id`.

| Route | Needs | What it does |
|---|---|---|
| `GET /board`, `/ask` | `timeoff.self` | What the two pages show |
| `GET /requests` (`view`: `VIEWS`) | `timeoff.self` | `listed` (100) from `scanned` (500); waiting for a decider, else their own |
| `POST /requests` | `timeoff.ask` at the place | Asks; up to 3 deciders told (`src/telling.ts`) |
| `GET /requests/:id` | `timeoff.self`, asker or decider | One, with the asker's vacation and what the reader may do |
| `POST /requests/:id/answer` | `timeoff.decide` at its place (one's own as above) | Approve or decline; the asker told unless their own |
| `POST /requests/:id/undo` | who answered | It waits again; the asker told |
| `POST /requests/:id/withdraw` | `timeoff.self`, asker | While waiting, or approved until it begins |
| `GET /holidays?year=` | `timeoff.self` | Those where they ask or decide |
| `POST /holidays`, `/fill`, `/:id/remove` | `timeoff.decide` there | Add, fill a list, remove |
| `GET`, `POST /weeks` | `timeoff.decide` | Working days (bit 0 Sunday) |

Also: Needs you, the privacy answer, `store.calendar` (own approved days and holidays, for
`@oltrem/connect`), `store.away` (CRM's shared leads), `store.daysOff` (pay sheets) and `store.daysOut` (a project's plan). Changes are
audited, refusals too.

## Tables and errors

`timeoff_requests` (`0000`; `half`, `0268`); `timeoff_holidays`, `timeoff_weeks` (`0234`).

Block `32xx`: `KIT-E-3201` not one's own while someone else decides, `3202` those days are already
asked for, `3203` it can no longer change, `3204` a holiday already, `3205` somebody answered first. Bad input or a no without a reason is `KIT-E-0422`, no
capability `KIT-E-0403`.

Not built: hours; days by person or role, or carried over.

Home: `off`, who has approved time off in the next seven days, and `today`, the person's own.

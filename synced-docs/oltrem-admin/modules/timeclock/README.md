# @oltrem/timeclock

People clock in and out from their phone at a place; the time between is theirs for the week, on the
company's clock with the week's total. A manager sees everyone's hours there, adds forgotten time
and fixes a missed clock-out (always saying why), and downloads the hours for payroll. Who is still
clocked in after a long day shows in Needs you.

## Using it

```ts
const timeclock = createTimeClock<Env>({
  bindings: (env) => ({ db: env.DB }),
  timeZone: clock, // the company clock (regionOf, timeZoneFor)
});
const modules = [iam.module, /* ... */ withPages(timeclock.module, timeclockPages)];
```

It returns `store` and the manifest, stands on IAM, the audit log and the company's clock, adds no
binding, secret or variable, and sends no email. Its one setting, `timeclock.overtime`, is read
through the optional `config` option (`config: settingsFor`); without it the rule is Ontario's.

Two capabilities on bit plane 25, read at the stretch's place: `timeclock.clock` and
`timeclock.manage` (everyone's hours, add, fix (closing an open one), download). Everyone sees their
own hours and clocks out (`timeclock.self`); anyone else cannot open a stretch.

## A stretch of work

Limits are `LIMITS` in `src/timeclock.ts`.

| Part | What it is |
|---|---|
| Place, person | Where and who |
| Start, end | Kept in UTC, shown on the company's clock; no end while clocked in |
| Note | `note` (500) at clock-in; one at clock-out is added below |
| Break, billable, client | `breakMinutes` (taken out of the hours), `billable`, `client` (120) |
| Invoice | The draft it was billed on; then it is not fixed (`KIT-E-3508`) |
| Fix | Who added or fixed it, when, why (`reason` 500) |
| Exported | When a payroll download last held it (`exported_at`, ended ones only); one fixed after that shows "Changed after export" until downloaded again. Fixing stays open |

One open stretch a person, refused by the clock-in statement and a unique index (`KIT-E-3501`);
clocking out when not in is `KIT-E-3502`. A manager types a day and two times (an end before the
start is the next day, so under 24 hours; the same time twice is refused); it must have ended and not overlap the person's others
(`KIT-E-3504`). Nobody adds or fixes their own while someone else manages the place (`KIT-E-3503`);
an Owner or the Vendor may when nobody else who is on manages it (`self: true` in the audit; at most
ten possible managers checked, from compiled access).

## Pages and routes

| Path | Shows |
|---|---|
| `/timeclock` | "Clocked in" with time so far, where, since when, and **Clock out** (a note folded away), or **Clock in** (place as chips when several); chips Mine and Team for managers; the week before and after, This week; **Add hours** (addresses offered, the manager first) and **Download hours** in dialogs; the week's figures; the team's hours by person; each stretch by day, its hours, place and whether fixed |
| `/timeclock/:id` | Who, where, day, times, hours; **Fix the times** (or **Clock them out** while open) for a manager who did not work it; the note; the fix |

| Route | Needs | What it does |
|---|---|---|
| `GET /entries` (`view` `VIEWS`: mine, team; `week`) | `timeclock.self`; team needs `timeclock.manage` somewhere | The week from Monday, `listed` (500; past it `more`, and the page says the totals count only those shown), totals by person, places, the open stretch |
| `POST /in`, `POST /out` | `timeclock.clock` at the place; `timeclock.self` | Clock in or out, with a note; out also takes `breakMinutes` |
| `POST /entries` | `timeclock.manage` at the place (one's own as above) | Adds a stretch for a person who is on, with why, and `breakMinutes`, `billable`, `client` |
| `GET /people` | `timeclock.manage` somewhere | People who are on, the reader first, `people` (200) |
| `GET /entries/:id` | `timeclock.self`, worker or manager | One, with whether the reader may fix it |
| `POST /entries/:id/fix` | `timeclock.manage` at its place (one's own as above) | Sets day and times with why, closing an open one; the break, billable and client too, kept when left out |
| `POST /invoice` | `timeclock.manage` at the place | A draft invoice of one client's hours (see Bill hours) |
| `GET /export?from=&to=` | `timeclock.export` | Stretches started in the range where the person manages, by person, as CSV (decimal hours net of the break, formulas defused, ending with Break minutes, Billable, Client, Project and Changed after export), `exportDays` (62); refused past `exported` (5,000) entries. Marks the ended stretches it holds |

Module parts: Needs you ("N entries of hours changed after export", and still in after `longHours` 12 hours where the person manages) and the
privacy answer (every stretch a person worked). Audited, refusals too: `timeclock.in`, `.out`,
`.add`, `.fix`, `.export` (days and rows); an automation can follow them.

## Table and errors

Migration `0035`: `timeclock_entries` (place, person, start, end, note, the fix), with a unique index
holding one open stretch a person. Migration `0199` adds `break_minutes`, `billable` and `client`; `0201` adds `invoice_id`; `0221` adds `project_id`; `0222` the index for a week by start; `0231` `exported_at` and the billing indexes.

Block `35xx`: `KIT-E-3501` clocked in already, `3502` not clocked in, `3503` not one's own while
someone else manages, `3504` the times do not work (ahead of now or overlapping), `3505` a break longer than the stretch,
`3506` nothing to bill, `3507` invoicing not available, `3508` already on an invoice. Bad input, an
unknown address or a fix without a reason is `KIT-E-0422`, no capability `KIT-E-0403`.

## Breaks, overtime and billable hours

A stretch's `minutes` are the time between its start and end minus `breakMinutes`, never below 0; a
break longer than the stretch is `KIT-E-3505`. At clock-out the stretch is as long as it has run.
A manager's add or fix gives all three; a fix that leaves one out keeps what the stretch had.

The week's totals per person split into `regular`, `overtime` and `billable` minutes (`src/overtime.ts`,
a pure calculation): in each day, the minutes above the day's cap are overtime; then the week's
regular minutes above the week's cap become overtime too. A cap of 0 is no limit. The rule is the
setting `timeclock.overtime`, `{ day: 0 to 24, week: 0 to 168 }` hours, default `{ day: 0, week: 44 }`
(Ontario, the kit's default region), set by an Owner in Settings, Company; `EntryList.rule` returns
the rule in force. The week page shows Regular, Overtime (coloured when there is some) and
Billable under each person.

**Bill hours** (`/timeclock`, with Invoices on, `timeclock.manage` and `invoices.make` at the
place) takes `scopeId`, `client`, `from`, `to` (92 days at most), `email`, `rate` and `dueOn`; the
dialog lists clients with hours waiting. Each ended, billable, unbilled stretch of that client (any
case, accents too) becomes a line of day and times, never who worked. Nothing is sent. Lines are rounded on the running total, so they add up to the hours of the total
minutes (three of 20 minutes bill 1.00). Past
`exported` stretches it is refused. An unfinished press's claim expires after 15 minutes; voiding
the invoice, a draft too, frees its hours.

Not built: hours against planned [shifts](../shifts/README.md); rounding; paid breaks and break
rules; location
at clock-in (it needs a script); a person asking for a fix.

## Pay sheet

`/timeclock?tab=pay`: hours and days off per person, 31 days at most. `GET /paysheet`, and
`/paysheet/export` (CSV). Days off come from the `daysOff` option.

## Projects

The app may offer projects (`projects` option: `(env, session, keep)`, the open ones plus any in
`keep`). Then clock-in, Add hours and Fix show an optional Project select, a write refuses an id
that is not open (a fix that says nothing keeps the one there), and the list, the stretch page and
the CSV name it. `store.projectMinutes(env, session, ids)` answers `{ [id]: { logged, billable } }`
in minutes of ended stretches, at the places where the person holds `timeclock.manage`, 200 ids at
most. In a client, `timeProjects` and `projectHours` (src/time-projects.ts) join it to the CRM.

## Tests

`test/overtime.test.ts` holds the pure calculation and a stretch's extras. `test/timeclock.test.ts`, on the Mexico City clock: the manifest and a week's Monday; clock in and out once, only where allowed; own and team weeks, team refused to non-managers; Needs you after 12 hours; fixes with a reason; added hours refused when overlapping or for the wrong person or place; the download by place (capability, 62 days, audited); privacy; an Owner's own hours (`self: true`); breaks at clock-out, add and fix, the week's overtime under two rules, and billing a client's hours once, and a stretch's project and a project's minutes. The client template's screens journey clocks the Owner in and out and bills the hours.

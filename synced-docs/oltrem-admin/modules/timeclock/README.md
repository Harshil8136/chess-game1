# @oltrem/timeclock

People clock in and out from their phone at a place; the time between is theirs for the week, on the
company's clock with the week's total. A manager sees everyone's hours there, adds forgotten time,
fixes a missed clock-out (always saying why) and downloads the hours for payroll.

## Using it

`createTimeClock({ bindings, timeZone })` takes the database and the company clock (`timeZoneFor`).
The optional `shifts`, `away`, `vacation`, `send` and `fixAsk` (`src/neighbours.ts`) answer nothing
while their part is off. `timeclock.overtime` is read through `config: settingsFor`.

Two capabilities on bit plane 25, read at the stretch's place: `timeclock.clock` and
`timeclock.manage` (everyone's hours, add, fix (closing an open one), download). Everyone sees their
own hours and clocks out (`timeclock.self`); anyone else cannot open a stretch.

## A stretch of work

Limits are `LIMITS` in `src/timeclock.ts`. Kept in UTC, shown on the company's clock.

| Part | What it is |
|---|---|
| Break in progress | `break_started_at`, on the open stretch only; its minutes join `breakMinutes` on going back, clock-out and a fix (a typed break replaces them) |
| Invoice | The draft it was billed on; then it is not fixed (`KIT-E-3508`) |
| Exported | When a payroll download last held it; one fixed after that shows "Changed after export" until downloaded again |

One open stretch a person, refused by the clock-in statement and a unique index (`KIT-E-3501`);
clocking out when not in is `KIT-E-3502`. A manager types a day and two times (an end before the
start is the next day, so under 24 hours; the same time twice is refused); it must have ended and not overlap the person's others
(`KIT-E-3504`). Nobody adds or fixes their own while someone else manages the place (`KIT-E-3503`);
an Owner or the Vendor may when nobody else who is on manages it (`self: true` in the audit; at most
ten possible managers checked, from compiled access).

## Pages and routes

| Path | Shows |
|---|---|
| `/timeclock` (Today) | The clock (`/ui/clock.js` counts), **Clock in** or **out** with Undo, **Break**, project, note; your week, worked inside planned. A manager gets a line a person who works today or is in (late after `LATE_AFTER` 10 minutes, off without saying why) with **Ask**; everyone else their days, next and open shifts and vacation days |
| `?view=week` | Managers: people by days with totals, hours, regular, overtime, billable, "N to fix first" (no end after 12 hours); a cell opens the day's stretches, fixed in place; **Bill hours**, **For payroll** (the download), **Pay sheet** |
| `?add=1&say=` | **Add hours**: one sentence ("Sam yesterday 10 to 6, 30 min break", `src/sentence.ts`) shows what was understood before it is saved |
| `/timeclock/:id` | Who, where, day, times; **Fix the times** (or **Clock them out**) for a manager who did not work it; on one's own, with Tasks on, "Something wrong? Say what it should be" |

| Route | Needs | What it does |
|---|---|---|
| `GET /entries` (`view` `VIEWS`: mine, team; `week`) | `timeclock.self`; team needs `timeclock.manage` somewhere | The week from Monday, `listed` (500; past it `more`, and the page says the totals count only those shown), totals by person, places, the open stretch |
| `POST /in`, `POST /out` | `timeclock.clock` at the place; `timeclock.self` | Clock in or out, with a note; out also takes `breakMinutes` |
| `GET /board` (`week`, `view`) | `timeclock.self` | What the page draws; `view=week` adds what billing offers |
| `POST /break`, `/open`, `/undo` | `timeclock.self`; `/open` `timeclock.clock` | Start or end a break (two presses count once); set the open stretch's project or note; take back a clock-in or out within 5 minutes unless it was fixed, billed or downloaded |
| `POST /ask` (`email`) | `timeclock.manage` at the shift's place | One message to someone late, once a day a person (`KIT-E-3509`); no button without Shifts and a way to send |
| `POST /entries/:id/say` | `timeclock.self`, one's own | A task for someone who manages the place; only with Tasks on |
| `POST /entries` | `timeclock.manage` at the place (one's own as above) | Adds a stretch for a person who is on, with why, and `breakMinutes`, `billable`, `client` |
| `GET /people` | `timeclock.manage` somewhere | People who are on, the reader first, `people` (200) |
| `GET /entries/:id` | `timeclock.self`, worker or manager | One, with whether the reader may fix it |
| `POST /entries/:id/fix` | `timeclock.manage` at its place (one's own as above) | Sets day and times with why, closing an open one; the break, billable and client too, kept when left out |
| `POST /invoice` | `timeclock.manage` at the place | A draft invoice of one client's hours (see Bill hours) |
| `GET /export?from=&to=` | `timeclock.export` | Stretches started in the range where the person manages, by person, as CSV (decimal hours net of the break, formulas defused, ending with Break minutes, Billable, Client, Project and Changed after export), `exportDays` (62); refused past `exported` (5,000) entries. Marks the ended stretches it holds |

Needs you: "N entries of hours changed after export", and still in after `longHours` 12 hours where
the person manages. The privacy answer holds every stretch a person worked. Errors are block `35xx` (`src/errors.ts`). Table:
`timeclock_entries` ([migrations](../../templates/client/docs/_generated/migrations.md)).

## Breaks, overtime and billable hours

A stretch's `minutes` are the time between its start and end minus `breakMinutes`; a longer break is
`KIT-E-3505`.

The week's totals per person split into `regular`, `overtime` and `billable` minutes
(`src/overtime.ts`): in each day, the minutes above the day's cap are overtime; then the week's
regular minutes above the week's cap become overtime too. A cap of 0 is no limit. The rule is the
setting `timeclock.overtime`, `{ day: 0 to 24, week: 0 to 168 }` hours (a box each), default `{ day: 0, week: 44 }`
(Ontario), set by an Owner in Settings, Company.

**Bill hours** (the week, with Invoices on, `timeclock.manage` and `invoices.make` at the
place) takes `scopeId`, `client`, `from`, `to` (92 days at most), `email`, `rate` and `dueOn`; the
dialog lists clients with hours waiting. Each ended, billable, unbilled stretch of that client (any
case, accents too) becomes a line of day and times, never who worked. Nothing is sent. Lines add up to the hours of the total
minutes. Past `exported` stretches it is refused. An unfinished press's claim expires after 15 minutes; voiding
the invoice, a draft too, frees its hours.

Not built: hours against planned [shifts](../shifts/README.md); rounding; paid breaks; location
at clock-in.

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

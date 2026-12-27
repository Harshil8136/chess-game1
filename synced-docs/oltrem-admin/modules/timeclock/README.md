# @oltrem/timeclock

People clock in and out from their phone or the shop's tablet; a manager sees everyone's hours at a
place, adds forgotten time, fixes a missed clock-out (saying why) and downloads them for payroll.

## Using it

`createTimeClock({ bindings, timeZone })` takes the database and the company clock (`timeZoneFor`).
The optional `shifts`, `away`, `vacation`, `send`, `fixAsk` and `work` (`src/neighbours.ts`) answer
nothing while their part is off.

Two capabilities on bit plane 25, read at the stretch's place: `timeclock.clock` and
`timeclock.manage` (add, fix, download, tablets). Everyone sees their own hours and clocks out
(`timeclock.self`).

## A stretch of work

Limits are `LIMITS` in `src/timeclock.ts`.

| Part | What it is |
|---|---|
| Break in progress | `break_started_at`, on the open stretch only; its minutes join `breakMinutes` on going back, clock-out and a fix (a typed break replaces them) |
| Billed, exported | Billed: it is not fixed (`KIT-E-3508`). Exported: when a download last held it; one fixed after shows "Changed after export" |

One open stretch a person, refused by the clock-in statement and a unique index (`KIT-E-3501`);
clocking out when not in is `KIT-E-3502`. A manager types a day and two times (an end before the
start is the next day); it must have ended and not overlap the person's others (`KIT-E-3504`). Nobody adds or fixes their own while someone else manages the place (`KIT-E-3503`);
an Owner or the Vendor may when nobody else who is on manages it (`self: true` in the audit).

## Pages and routes

| Path | Shows |
|---|---|
| `/timeclock` (Today) | The clock (`/ui/clock.js` counts), **Clock in** or **out** with Undo, **Break**, project, note; your week, worked inside planned. A manager gets a line a person who works today or is in (late after `LATE_AFTER` 10 minutes) with **Ask**; everyone else their days, shifts and vacation days |
| `?view=week` | Managers: people by days with totals, hours, regular, overtime, billable, "N to fix first" (no end after 12 hours); a cell opens the day's stretches, fixed in place; **Bill hours**, **For payroll** (the download), **Pay sheet** |
| `?add=1&say=` | **Add hours**: one sentence ("Sam yesterday 10 to 6", `src/sentence.ts`), understood before it is saved |
| `/timeclock/tablets` | **Shop tablet**: a place's tablets and who has a code there |
| `/timeclock/:id` | Who, where, day, times; **Fix the times** (or **Clock them out**) for a manager who did not work it; on one's own, with Tasks on, "Something wrong? Say what it should be" |

Every route is under `/api/timeclock`, its words in `src/module.ts`; those with a rule of their own:

| Route | Needs | What it does |
|---|---|---|
| `GET /entries` (`view` `VIEWS`: mine, team; `week`) | `timeclock.self`; team needs `timeclock.manage` somewhere | The week from Monday, `listed` (500; past it `more`), totals by person, places, the open stretch |
| `POST /break`, `/open`, `/undo` | `timeclock.self`; `/open` `timeclock.clock` | Start or end a break; set the open stretch's project or note; take back a clock-in or out within 5 minutes unless it was fixed, billed or downloaded |
| `POST /ask` (`email`) | `timeclock.manage` at the shift's place | One message to someone late, once a day a person (`KIT-E-3509`) |
| `POST /entries/:id/say` | `timeclock.self`, one's own | A task for someone who manages the place |
| `POST /entries` | `timeclock.manage` at the place (one's own as above) | Adds a stretch for a person who is on, with why, and `breakMinutes`, `billable`, `client` |
| `POST /entries/:id/fix` | `timeclock.manage` at its place (one's own as above) | Sets day and times with why, closing an open one; the break, billable and client too |
| `POST /entries/:id/remove` | the same | Removes them with why, unless invoiced or in a pay file |
| `POST /invoice` | `timeclock.manage` at the place | A draft invoice of one client's hours (see Bill hours) |
| `GET /export?from=&to=` | `timeclock.export` | Stretches started in the range where the person manages, by person, as CSV (decimal hours net of the break), `exportDays` (62); refused past `exported` (5,000) entries. Marks the ended stretches it holds |

Needs you: "N entries of hours changed after export", and still in after `longHours` 12 hours where
the person manages. The privacy answer holds every stretch a person worked. Errors are block `35xx` (`src/errors.ts`).

## Breaks, overtime and billable hours

A stretch's `minutes` leave out its break; a longer break is `KIT-E-3505`. The week's totals per
person split into `regular`, `overtime` and `billable` (`src/overtime.ts`): above the day's cap, then
above the week's. A cap of 0 is no limit. The rule is the
setting `timeclock.overtime`, `{ day: 0 to 24, week: 0 to 168 }` hours (a box each), default `{ day: 0, week: 44 }`
(Ontario), set by an Owner in Settings, Company.

**Bill hours** (the week, with Invoices on, `timeclock.manage` and `invoices.make` at the
place) takes `scopeId`, `client`, `from`, `to` (92 days at most), `email`, `rate` and `dueOn`; the
dialog lists clients with hours waiting. Each ended, billable, unbilled stretch of that client
becomes a line of day and times, never who worked. Nothing is sent. An unfinished press's claim expires after 15 minutes; voiding
the invoice, a draft too, frees its hours.

A press with no signal waits (`data-hold`), the strip goes on to its next state (`/ui/keep-up.js`), and it counts from when it was made (`pressedAt`, `src/pressed.ts`:
16 hours at most, never into other time); the note says so.

## Shop tablet

`/hooks/timeclock/tablet` is outside the sign-in: a browser is connected once with a code (ten
minutes) and keeps a secret of its own, for one place. A name and six digits (four for an older code) give 90 seconds
(`src/tablet.ts`): clock in, out, break, the steps of `work` and its checks, each done as that person with no
more than they hold (`atTablet` of iam; the audit names the tablet). The code gives the turn a token of
its own (a `__Host-` cookie, its hash on the tablet's row) that every press needs. Five wrong codes rest a name for
15 minutes, twenty the tablet. Codes and secrets are kept as hashes and shown once. A code a manager
hands out is kept as `given:<hash>`: the turn it opens takes only a new code of the person's own (other
digits) or **Done**, then goes on. Codes kept before the mark work as they did. A press without
a connection is not kept. Drawn by `screen` (`shopTablet` of screens).

Not built: rounding; paid breaks; location at clock-in.

## Pay sheet

`/timeclock?tab=pay`: hours and days off per person, 31 days at most. `GET /paysheet`, and
`/paysheet/export` (CSV). Days off come from the `daysOff` option.

## Projects

The app may offer projects (`projects` option: `(env, session, keep)`, the open ones plus any in
`keep`). Clock-in, Add hours and Fix then offer them, and the pages and the CSV name the one picked. `store.projectMinutes(env, session, ids)` answers `{ [id]: { logged, billable } }`
in minutes of ended stretches, at the places where the person holds `timeclock.manage`, 200 ids at
most. In a client, `timeProjects` and `projectHours` (src/time-projects.ts) join it to the CRM.

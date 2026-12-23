# @oltrem/bookings

Rooms, vehicles and equipment at the company's places, booked by the hour. A place's roles
decide who books its resources and who changes them. Times are on the company's clock, kept in UTC, never booked twice.

## Using it

```ts
const bookings = createBookings<Env>({ bindings: (env) => ({ db: env.DB }), config: settingsFor });
const modules = [iam.module, /* ... */ withPages(bookings.module, bookingsPages)];
```

Two capabilities on bit plane 21, read at the resource's place: `bookings.book`
(see, book, move and cancel one's own) and `bookings.manage` (add, change and remove resources, cancel anyone's).

| Setting | Default | What it is |
|---|---|---|
| `bookings.time_zone` | empty | Own clock, else `settings.time_zone` |

## A booking

Limits are `LIMITS` in `src/base.ts`.

| Part | What it is |
|---|---|
| What | A resource: `name` (100), `notes` (1,000), `kind` (`room`, `vehicle`, `tool`, `time`), changed under **Name and kind**. `time` is a person's own: its page is on at once, Monday to Friday 9 to 5, for whoever added it |
| Broken or away | `away_until`: refused before it (`3109`), on the public page too; who has it booked then is emailed once |
| Repeats | Each day until Friday or each week, 2 to 26 times, sharing `series`. Taken days are named first, nothing booked (`3110`); then `skipTaken` books the free ones |
| When | A time on the company's clock, 15 minutes to `minutes` (1,440) in steps of 15 (pages offer `LENGTHS`), up to `ahead` (365) days. A skipped time lands an hour later, a repeated one takes the first |
| What for, who | `title` (120); the booker, seen by anyone who may book there |

A booking is written only when no other of the resource covers its time, in the same statement
(`KIT-E-3101`), and not when `busy` names a reason (the booker's synced Google Calendar, `3103`).
`meet` (0123) keeps a Google Meet tick, offered when `meetTick` says so. Bookings are cancelled,
never deleted; an own cancel is taken back within ten minutes, a client's never (they were told), nor is a client's moved; a resource is removed only with nothing booked from now on (`3102`), its past kept.

## The public booking page

A public resource's link needs no sign-in: plain HTML, no script or cookie, never cached. Hooks under `/hooks/bookings/`:

| Hook | What it does |
|---|---|
| `GET /:key` | A week from the first day with a time left: each day open (how many), full or closed; `?day=` its times, `?at=` a time's form |
| `POST /:key` | Books `at`, `name`, `email`, `note`; honeypot `_hp`, `from` (what brought them, carried by the page's links); a bot check's pass when connected (`403`); 5 a sender per 10 minutes, 5 an address and 50 in all a day, 8 KB (`3106`); re-checked, written by the overlap guard as the host (`3105`); leads to the booking's own link |
| `GET /cancel/:id/:token` | The booking's own link: `?done=` after booking or moving, `?file=ics`, `?pick=1` the page again to move it, else change or cancel; token kept as SHA-256; wrong or begun 404 (`3107`) |
| `POST /cancel/:id/:token` | With `at` moves it under the same guard, 5 times at most; without, cancels once |

A page not ready is a 404 (`3104`): off, unknown key, removed, no hours or title, no active host.
`openTimes` cuts each weekday's window into times, minus notice, past, overlaps.

Settings sit on the resource (`0176`): key, on, title (80), about (500), `slot_minutes` (15 to 120),
`public_hours` JSON `{"tue":{"from":"09:00","to":"17:00"}}`, `notice_hours` (24), `days_ahead`
(30, 90 at most), `host_id` (`booked_by`, told). Guest bookings keep `guest_*`, `cancel_hash`.

After a booking: `send` mails the guest (`src/letters.ts`: booked, moved, tomorrow, opened, cancelled; samples in `src/views.ts`) when
`canSend` allows; else the page gives the link to keep. `tell` notifies the host, by their own choices;
`onBooked` calls CRM `fromBooking` (contact source `booking`, a note, a task "Prepare for <name>:
<title>" at the start; none when CRM or `crm.form_answers` is off). `busyTimes` hides the host's
Google busy times; a staff cancel mails the guest, or says to tell them. A page never saved
is ready to switch on: Monday to Friday 9 to 5, whoever opens it as host.

**The reminder** (`src/remind.ts`, 0310), off until **Reminder the day before** is on under Features: from
9 to 19 the day before, each client who booked before today gets one letter for each start
(`reminded_for`), with a link of its own; its hash joins `remind_hashes`, so older links go on working.

**The waiting list** (`src/waiting.ts`, 0312), off for a page until **Waiting list on full days** is chosen: a full
day takes a name and an address (`/:key/wait`; a booking's limits, 200 a page), with a page that
ends it (`/wait/:id/:token`). While somebody waits, a job looks every 15 minutes, 9 to 19, at up to 8 of the days:
the first in line is emailed the open times (`opened`), the next two hours later. Nothing is held. It also ends
by booking that day, by staff (with Undo), and with the day. Joining starts automations (`bookings.wait`). It needs the portal's own address (`PUBLIC_HOST`).

**A deposit** (`src/deposit.ts`, 0325), off while a page's **Deposit** is empty: the client pays it online, by
the service the company connected. The time is held 40 minutes (`held_until`), staff see **Waiting for payment**, nobody is mailed. Paid: a booking,
and an invoice of the same id, paid, with no tax. Not paid: `bookings.holds` asks that service once more, then lets it go; paid too late, it is booked
again while free, else the host is told to give the money back. No refund is made by itself, at a cancel either.

**Home figures.** `booked` (today's, "N this month") and `today` (one's own by time); own only without Others.

## Pages and routes

| Path | Shows |
|---|---|
| `/bookings` (`?day=`) | The day board: 14 days with how full each is, a line for each resource booked that day, now; the free ones are buttons (`?lines=1`: all lines). A press on an empty hour books it, a drag books longer; an own booking is dragged, or changed in its box; a refusal keeps what was typed; arrows and Enter do both (`/ui/bookings.js`, `data-bk-board`). Undo after each. Empty: four kinds, or several names at once |
| `/bookings/coming` | **Coming up**: what is still to come today, and one's own after that |
| `/bookings/:id` (`?day=`) | Its week, hours by person that month, **Good to know**, **Broken or away**; the rest under More |
| `/bookings/clients` (`?thing=`) | **Clients book**: the switch, the link, hours as bars, three choices saved at once with Undo, the rest under More; the real page beside them |

| Route | Needs | What it does |
|---|---|---|
| `GET /resources` | `bookings.book` | Resources by place and own bookings to come, `mine` (50) |
| `POST /resources`, `PUT`, `DELETE /resources/:id` | `bookings.manage` at the place | Add (`also`: 19 more names); name, kind, notes, `away` (a day, `always`, empty); remove once nothing is to come |
| `GET /board` (`day`), `GET /resources/:id/week` | `bookings.book` | What the two pages draw, minutes on each day's clock |
| `GET`, `PUT /bookings/:id`, `POST .../restore` | `bookings.book`, booker or manager | Moves one, or its `title` alone; a client's only by `POST .../letter`, which emails them what `GET .../letter` says; takes a cancel back |
| `GET /public` | `bookings.manage` | Clients book |
| `GET /public/page` | `bookings.book` | A page that takes bookings now, to send: title, path |
| `GET /resources/:id` (`day`) | `bookings.book` at its place | A day's bookings (100), its week, the last day allowed |
| `POST /bookings` | `bookings.book` at the place | Books a day, from a time, for minutes |
| `DELETE /bookings/:id`, `DELETE .../series` | `bookings.book`, booker or manager | Cancels one not ended; with `series` the later ones of it too, and `restore` brings back what went together |
| `GET`, `PUT /resources/:id/public`, `POST .../public/key` | `bookings.manage` | The public page's settings; save (on needs title, hours, host); a new key |

Also search, Reports under Work (made, hours, cancelled, busiest) and `store.calendar` (own
bookings, 200, for `@oltrem/connect`). Audited, refusals too: `bookings.add`, `.change`, `.remove`, `.book`, `.move`, `.cancel`, `.restore`, `.public`, `.public-key`.

## Tables and errors

Migrations `0029`, `0176` and `0250` (above): `bookings_resources` (place, name, notes, who added, removed) and `bookings_items`
(resource, what for, from and to in UTC, booker, canceller). Block `31xx`: `KIT-E-3101` already
booked, `3102` bookings to come, `3103` busy in Google, `3104` to `3108` (public page, above; `3108` not ready to switch on), `3109` broken or away, `3110` some days of a repeat taken. Bad input is `KIT-E-0422`, no capability `KIT-E-0403`.

Not built: a yes before a booking; reminders.

## Tests

Each file under `test/` opens with what it covers.

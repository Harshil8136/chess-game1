# @oltrem/bookings

Rooms, vehicles and equipment at the company's places, booked by the hour ("The van, all of
Friday"). A resource belongs to a place, whose roles decide who books it and who adds and removes
it. Times are typed and shown on the company's clock, kept in UTC, and never booked twice at once.

## Using it

```ts
const bookings = createBookings<Env>({ bindings: (env) => ({ db: env.DB }), config: settingsFor });
const modules = [iam.module, /* ... */ withPages(bookings.module, bookingsPages)];
```

It returns `store` and the manifest, on IAM, the audit log and settings; no binding, secret or
variable. Two capabilities on bit plane 21, read at the resource's place: `bookings.book`
(see, book, cancel one's own) and `bookings.manage` (add and remove resources, cancel anyone's).

| Setting | Default | What it is |
|---|---|---|
| `bookings.time_zone` | empty | Own clock, else `settings.time_zone` |

## A booking

Limits are `LIMITS` in `src/bookings.ts`.

| Part | What it is |
|---|---|
| What | A resource: `name` (100), `notes` (1,000) |
| When | A day and time on the company's clock, 15 minutes to `minutes` (1,440) in steps of 15 (the pages offer `LENGTHS`, 30 minutes to 8 hours), up to `ahead` (365) days. A skipped time lands an hour later, a repeated one takes the first |
| What for, who | `title` (120); the booker, seen by anyone who may book there |

A booking is written only when no other of the resource covers its time, in the same statement
(`KIT-E-3101`), and not when `busy` names a reason (the booker's synced Google Calendar, `3103`).
`meet` (0123) keeps a Google Meet tick, offered when `meetTick` says so. Bookings are cancelled,
never deleted; a resource is removed only with nothing booked from now on (`3102`), its past kept.

## The public booking page

A public resource's link needs no sign-in: plain HTML, no script or cookie, never cached. Hooks under `/hooks/bookings/`:

| Hook | What it does |
|---|---|
| `GET /:key` | Open times by day (14 days with any), company clock; `?at=` a time's form, `?from=` later |
| `POST /:key` | Books `at`, `name`, `email`, `note`; honeypot `_hp`; 5 a sender per 10 minutes, 50 a day, 8 KB (`3106`); re-checked, written by the overlap guard as the host (`3105`) |
| `GET`, `POST /cancel/:id/:token` | Asks, then cancels once before it begins; token kept as SHA-256, compared in constant time; any wrong link 404 (`3107`) |

A page not ready is a 404 (`3104`): off, unknown key, removed, no hours or title, no active host.
`openTimes` cuts each weekday's window into times, minus notice, past and overlaps.

Settings sit on the resource (`0176`): key, on, title (80), about (500), `slot_minutes` (15 to 120),
`public_hours` JSON `{"tue":{"from":"09:00","to":"17:00"}}`, `notice_hours` (24), `days_ahead`
(30, 90 at most), `host_id` (`booked_by`, told). Guest bookings keep `guest_*`, `cancel_hash`.

After a booking (out of the wait, failures reported): `send` mails guest (cancel link) and host;
`onBooked` calls CRM `fromBooking` (contact source `booking`, a note, a task "Prepare for <name>:
<title>" at the start; none when CRM or `crm.form_answers` is off). `busyTimes` hides the host's
Google busy times; a staff cancel mails the guest.

**Home figures (round 17 v2).** `home:` is `booked` (today's bookings in the company's zone, note "N this month") and `today` (a Today list of the person's own bookings by time); own bookings only without Others.

## Pages and routes

| Path | Shows |
|---|---|
| `/bookings` | **Add a room or item** (a dialog); the week's count and the next booking; own bookings to come, or **Today** at the places you manage (`?today=1`); resources by place; the clock as "Toronto time" |
| `/bookings/:id` | The week's days and **Another day** (365 ahead) on one row; the day as a time line, a free hour opens **Book it**; **Remove it** under More; a booking's x cancels it; **Public booking page** for managers. A refusal redraws the same day |

| Route | Needs | What it does |
|---|---|---|
| `GET /resources` | `bookings.book` | Resources by place and own bookings to come, `mine` (50) |
| `POST /resources`, `DELETE /resources/:id` | `bookings.manage` at the place | Add; remove once nothing is to come |
| `GET /resources/:id` (`day`) | `bookings.book` at its place | A day's bookings (`day` 100), the week's days, how far ahead and the last day allowed |
| `POST /bookings` | `bookings.book` at the place | Books a day, from a time, for minutes |
| `DELETE /bookings/:id` | `bookings.book`, booker or manager | Cancels one not ended |
| `GET`, `PUT /resources/:id/public`, `POST .../public/key` | `bookings.manage` | The public page's settings; save (on needs title, hours, host); a new key |

Also search, Reports under Work (made, hours, cancelled, busiest) and `store.calendar` (own
bookings, 200, for `@oltrem/connect`). Audited, refusals too: `bookings.add`, `.remove`, `.book`, `.cancel`, `.public`, `.public-key`.

## Tables and errors

Migrations `0029` and `0176` (above): `bookings_resources` (place, name, notes, who added, removed) and `bookings_items`
(resource, what for, from and to in UTC, booker, canceller). Block `31xx`: `KIT-E-3101` already
booked, `3102` bookings to come, `3103` busy in Google, `3104` to `3108` (public page, above; `3108` not ready to switch on). Bad input is `KIT-E-0422`, no capability `KIT-E-0403`.

Not built: weekly repeats; a yes before a booking; a week view across resources; reminders.

## Tests

`test/bookings.test.ts` (Mexico City clock), `test/public.test.ts` (open times, booking, limits, cancel tokens, every refusal), `test/pages.test.ts` and the template's screens test (add, book, refused, cancel, remove).

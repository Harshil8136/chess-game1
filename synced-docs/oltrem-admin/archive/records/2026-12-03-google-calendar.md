---
title: "Two-way Google Calendar"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [modules/connect/src/gcal.ts, packages/relay/src/providers.ts, modules/bookings/src/bookings.ts]
---

# Two-way Google Calendar

**Changed.** The Google Calendar card on Apps has **Continue with Google**. Signed in, the portal
makes one calendar of its own in the person's Google account and keeps their bookings, shifts,
days off and tasks in it, checked every 15 minutes or at **Sync now**. A time they are busy in
their own Google calendar refuses a booking they make in the portal (`KIT-E-3103`). The relay's
Google app is reused with two more scopes, `calendar.app.created` and `calendar.freebusy`: no new
secret, and the portal can touch nothing else in their account. Phone tests P1306-P1308.

**Why.** The owner's pick on 3 December, "Google Calendar sign-in", after the review ranked
two-way calendars third; calendars were subscribe links Google read about once a day.

```mermaid
flowchart LR
  A[Continue with Google] --> B[Relay: Google sign-in] --> C[Portal keeps tokens sealed]
  C --> D[Portal makes its calendar in Google]
  J[Job every 5 min, one person due] --> E[List the calendar] --> F[Put, change or remove events to match]
  K[Book in the portal] --> L{Busy in Google?} -- yes --> M[Refused]
  L -- no, or Google silent --> N[Booked]
```

**Before → after.** A secret link Google Calendar read when it chose → a calendar the portal
writes itself within 15 minutes, and Google's busy times kept in mind. The link stays as the other
way and for Apple Calendar and Outlook.

**Checked.** connect tests (the sign-in, the calendar made and filled, changes and removals, a
deleted calendar made again, renewal, an ended sign-in, busy or not, Google silent or slow, Disconnect
with the sign-in revoked, an Owner's sign-out, a block, an unreadable seal, the card), a
security review (its fixes: the company in the busy query, a job that never stalls on one row), bookings (refused when busy), relay (the scopes), `pnpm verify`. Not
checked: a real Google account (P1306-P1308); Google lists both scopes as sensitive, so until the
app is verified people see "Google hasn't verified this app".

---
title: "First reply time, a public booking page and CRM email"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [the commits that add migrations 0175, 0176 and 0177]
---

# First reply time, a public booking page and CRM email

**Changed.** Three pieces the owner's approved sales plan asked of the kit (its suggestion 12).
Website forms show how fast answers get their first reply, from the answer page or from Mail. A
bookable thing can open a public page where a stranger picks a free time, and the booking lands in
the CRM as a contact and a task. The CRM writes email through Mail's Write, shows email on deals,
and can draft follow-ups that a person sends with one press. **Why.** The plan sells on unanswered
enquiries and a free check booked online, and it leans on the CRM for replies, all on a zero
budget: nothing here needs a paid key, a new binding or a new table.

**Before → after.**

| | Before | After |
|---|---|---|
| Reply speed | Not measured | Website forms: half replied within, share within an hour, waiting (30 days) |
| Booking by a stranger | Staff only | A public page per resource: weekly hours, notice, days ahead, cancel link |
| Email from a record | A `mailto:` link | Mail's Write, addressed; deals show their contacts' email |
| Follow-ups | None | Off by default; when on, a daily task with a drafted email, sent by a person |

**Choices.** The owner chose drafted follow-ups over automatic sequences: nothing sends by
itself, so the consent check and the mail laws stay in Mail's send path. A guest's booking is held
by a host the business names, since a booking needs someone who booked it. Reply times count wall
time, as the study the plan cites does.

**Checked.** Module tests (forms, bookings, crm), the client template's tests, typecheck, lint and
`pnpm verify` (summary in the commit). Not checked: a live portal; phone tests P1885-P1887,
P1864-P1868 and P1890-P1894.

---
title: "Phone tests owed"
status: living
owner: vendor
last_verified: 2026-11-03
sources: [the records under oltrem-docs records/ from 2026-10-21 to 2026-11-03, their "not verified" lines; the verification log]
---

# Phone tests owed

> **In plain words.** What is still owed on a real phone, by page. A passed line moves to "Passed"
> with its date; a failed one becomes a fix. A change adds its line in the same commit (Email in
> [its list](phone-tests-email.md), Users in [theirs](phone-tests-users.md), System in
> [theirs](phone-tests-system.md)).

Owed from before 2026-11-19: [the archived list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests.md).

**How to run them.** On one portal, open each page on the phone (light and dark if you can). A
line passes when you see what it says, with nothing cut off, overlapping or scrolling the whole
page sideways.

## Owed

### Home and the frame

Owed in [their own list](phone-tests-frame.md).

### People and access

Owed in their own list, [Users and access](phone-tests-users.md).

### Backups and System status

Owed in their own list, [Backups and System status](phone-tests-system.md).

### Lists, 22 December

Owed in [their own list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests.md), P4020-P4027.

### The Files page, 23 November

Owed in [their own list](phone-tests-files.md).

### The flows fixed on 15 November

Owed together in [their own list](phone-tests-flows.md).

### The CRM

Owed in [their own list](phone-tests-crm.md).

### Reports

Owed in [their own list](phone-tests-reports.md), P5200-P5204.

### The Apps page

Owed in [their own list](phone-tests-apps.md), P376-P385, P468-P474, P512-P514, P797-P798, P910-P916, P930-P947, P998-P999, P1423-P1429, P1465-P1470, P1486-P1487.

### Email and Mail

Owed in [their own list](phone-tests-email.md).

### The Wiki

Owed in [their own list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-wiki.md), P2560-P2567.

### Stock and Staff documents

Owed in [their own list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-stock.md).

### Field jobs, Time clock, Bill hours and Onboarding

Owed in [their own list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-staff.md), P2630-P3065 and P4100-P4123.

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-21-settings-tiles-live.md):

| # | Open | You should see |
|---|---|---|
| P4792 | Bookings, Clients book, More, Deposit 5, Save (Stripe or Square connected); its link, book a time, pay | The time waits for payment on the day board, then is booked; its invoice is under Invoices, paid |
| P4794 | Automations, a new one, step Change a row in a table: a database with editing on, a table, Which row `email: …` and What changes `status: Paid`; run it | That one row says Paid, with a link to it on the run; Data, Changes undoes it. An address two rows have changes none and says so |
| P4890 | Ask AI: “every Monday email me the unpaid invoices”; then “text the customer when an invoice is late” | Both cards, asking only what is missing |
| P4803 | Sales, Bin: tick two, Put back, Undo; then one person alone | Both return, then go again; the note offers the company |
| P4835 | Contacts, "…", Paste rows: rows of a spreadsheet, one you have among them | Tinted, one question for that person; Undo takes all back |
| P4860 | Projects, "…", Timeline: press an amber week, Give it to, Undo | The step is theirs, then back |

## Passed

None yet. A line moves here with the date it passed and the phone it was run on.

## Failed, to fix

None yet.
| P4792 | Automations, New, Text back when a call is missed (with a text and a phone service connected): switch on, then ring from a client’s phone and let it ring out | Within 20 minutes that phone gets the text, once, and it stands with their texts |
| P4793 | Ring or text from a number nobody in Contacts has; then Sales, Today, See who | It waits under New callers; Add with a name makes the contact with what was said; Not a client takes it off, with Undo |
| P4800 | Servers, a server, Terminal: press an account; Files; Terminal again | It goes on where it was; Files opens too |
| P4801 | Same server: Databases, press one, a table, a row | It reads whole, passwords hidden; Back leads back |
| P4802 | Same page: Back up now, press, then hold the button | Only holding starts it |
| P4803 | Same page: a database, star a table, a row; Terminal, `df -h` | Starred first; in colour |
| P4804 | Servers, a server, Settings | One line: the same people as before; Change who opens them |
| P4805 | Your own portal: Users and access, Platform; press a person, then a server's arrow, one right, Undo | Each press saves at once and is said; Undo puts it back |
| P4806 | Same page: Give access, a person, two boxes, One week | Both stand on their line, under Ends soon too |
| P4850 | Your own portal, Settings, Client portals, **Usage and cost**; press a client | Cost and use this month; press a measure and its month is drawn; Add what you pay keeps an amount |
| P4853 | The same client: Send usage notice; write a line of your own, Send | The letter as it will arrive, redrawn as you type; after it, “notice sent” with the day and name |
| P4870 | A client, When it passes an amount: Stop AI and bulk email | Kept at once; within 6 hours in its portal. Past the amount: Held at the plan, and Let it go on |

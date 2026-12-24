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

Owed in [their own list](phone-tests-reports.md), P3316-P3321.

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
| P4815 | Billing, Products: press Cost, a product, type what it costs you, Save and next | The next product opens; each says what you keep. On a computer, paste a column from Excel |
| P4855 | Audit log, Archive; press a month; switch Keep everything | Each log with its size and a download; a month under 24 months has no Delete |
| P4803 | Sales, Bin: tick two, Put back, Undo; then one person alone | Both return, then go again; the note offers the company |
| P4835 | Contacts, "…", Paste rows: rows of a spreadsheet, one you have among them | Tinted, one question for that person; Undo takes all back |
| P4860 | Projects, "…", Timeline: press an amber week, Give it to, Undo | The step is theirs, then back |

## Passed

None yet. A line moves here with the date it passed and the phone it was run on.

## Failed, to fix

None yet.
| P4792 | Automations, New, Text back when a call is missed (with a text and a phone service connected): switch on, then ring from a client’s phone and let it ring out | Within 20 minutes that phone gets the text, once, and it stands with their texts |
| P4793 | Ring or text from a number nobody in Contacts has; then Sales, Today, See who | It waits under New callers; Add with a name makes the contact with what was said; Not a client takes it off, with Undo |
| P4800 | Servers, a server, Terminal; then Files | Each asks which account first |
| P4801 | Same server: Databases, press one, Look inside, a table | 50 rows at a time, passwords as [masked] |
| P4817 | Same server: Settings, a person’s Terminal off, Undo | Their open Terminal closes; Undo gives the right back |
| P4812 | Same server: Terminal, root | It asks what for, for the audit log. Two pasted lines are shown first |
| P4811 | Same server, Overview: press CPU, press it again; drag over a graph | It opens and closes; one line reads all graphs |
| P4818 | Same server, Overview: type “space” in the search | Free up disk and See what fills the disk are left; the empty box shows all |
| P4819 | Same server, Running, Web addresses: Details of one | Its requests by the hour, errors and the pages asked most |
| P4861 | Same server, Running, Jobs: press one; Make a job, Free up disk | How its last times went; the new one stands in the list with its next time |
| P4862 | Same page, Scripts: New script, Save on this server, Run | What it printed shows above the list; Edit keeps each version |
| P4863 | Same server, Databases: Back up all now, then Bring it back, Beside it; Try them now | A second database with the day in its name; how many came back |
| P4864 | Same server, Running, Apps: Look for updates; Add an app, Umami | What is newer shows beside each app; Umami opens at its name with its first sign-in |
| P4865 | Same server, Logs: What was done; Terminals; Not through Oltrem | Who did what, by day; Play on a Terminal; SSH sign-ins |
| P4810 | Same server: Terminal, Recorded Terminals, Play | Unchanged: what the Terminal showed |
| P4830 | System, Alerts: press a row with several alerts, one of them, then Back | One row for each cause; the alert opens from below with What to do and one button; Back leaves the row open |
| P4831 | System, Status: press the first thing to put right; Back; press a part | It opens the page it is done on (the Cloudflare key opens its steps there); the part shows its checks, problems first |
| P4850 | Your own portal, Settings, Client portals, **Usage and cost**; press a client | Cost and use this month; press a measure and its month is drawn; Add what you pay keeps an amount |
| P4851 | Same page: Plan amounts and prices; open one, type a price; Undo; then Save | Each client on a line, and what the price means as you type. A higher amount counts at once, a price from the 1st |
| P4852 | A client past an amount with a price: Invoice extra use | The draft is in Invoices on the 1st, unsent |
| P4853 | The same client: Send usage notice; write a line of your own, Send | The letter as it will arrive, redrawn as you type; after it, “notice sent” with the day and name |
| P4854 | Invoice extra use, On the monthly invoice | The lines join the client's next draft, never twice |
| P4870 | A client, When it passes an amount: Stop AI and bulk email | Kept at once; within 6 hours in its portal. Past the amount: Held at the plan, and Let it go on |

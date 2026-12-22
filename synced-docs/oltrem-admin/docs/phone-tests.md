---
title: "Phone tests owed"
status: living
owner: vendor
last_verified: 2026-11-03
sources: [the records under archive/records/ from 2026-10-21 to 2026-11-03, their "not verified" lines; the verification log]
---

# Phone tests owed

> **In plain words.** The one list of what is still owed on a real phone, grouped by page, each a
> few taps with what you should see. A line that passes moves to "Passed" with its date; one that
> fails becomes a fix. A new change adds its line in the same commit (Email or Mail pages in
> [their own list](phone-tests-email.md), Users and access in [theirs](phone-tests-users.md),
> backup or System status in [theirs](phone-tests-system.md)).

Owed from before 2026-11-19: [the archived list](../archive/phone-tests/phone-tests.md).

**How to run them.** Use one portal you can sign in to, open each page on the phone (light and dark
if you have time). A line passes when what it says is what you see and nothing is cut off,
overlaps, or needs a sideways scroll of the whole page (a row of chips may scroll sideways).

## Owed

### Home and the frame

Owed in [their own list](phone-tests-frame.md).

### Settings

From [record](../archive/records/2026-12-03-add-ons.md):

| # | Open | You should see |
|---|---|---|
| P1173 | Vendor: Features, Add-ons, untick one, Save add-ons | Removed at the next update |
| P3016 | Home at 390 and 360, light and dark | The period chips never run under the change-tiles button; the chart dates sit clear of "The 7 days before" |

### People and access

Owed in their own list, [Phone tests owed: Users and access](phone-tests-users.md), split on
2026-11-14 like the Email list.

### Backups and System status

Owed in their own list, [Phone tests owed: Backups and System status](phone-tests-system.md),
split on 2026-11-15 like the Email list.

### The Files page, 23 November

Owed in [their own list](phone-tests-files.md): the Files page, P447 to P603 (100 rows).

### The flows fixed on 15 November

Owed together in [their own list](phone-tests-flows.md).

### The CRM

Owed in [their own list](phone-tests-crm.md), P1391-P1401, P1410-P1416, P1430-P1434, P1460-P1464.

### Reports

Owed in [their own list](phone-tests-reports.md), P900-P905, P970-P974, P976-P989, P1000-P1002.

### The Apps page

Owed in [their own list](phone-tests-apps.md), P376-P385, P468-P474, P512-P514, P797-P798, P910-P916, P930-P947, P998-P999, P1423-P1429, P1465-P1470, P1486-P1487.

### Email and Mail

Owed in their own list, [Phone tests owed: Email and Mail](phone-tests-email.md), kept apart so
each list stays small enough to read whole.

### Website forms

From [record](../archive/records/2026-12-01-sturdier-and-lighter.md):

| # | Open | You should see |
|---|---|---|
| P1170 | A form's public address on a phone set to dark, send it | the thank-you page is dark, its text and link easy to read |

### The Wiki

Owed in [their own list](../archive/phone-tests/phone-tests-wiki.md), P2560-P2567.

### Stock and Staff documents

Owed in [their own list](../archive/phone-tests/phone-tests-stock.md).

### Goals

From [record](../archive/records/2026-12-21-goals.md). First tick Goals on the Parts page.

| # | Open | You should see |
|---|---|---|
| P2600 | Goals, Refresh figures | "Figures read" with the time; New goal lists figures with their values |
| P2601 | New goal: a figure, a target | One row: value / target, a bar, the pace, a small chart |
| P2602 | A goal behind after the 10th | "Behind" in the warning colour; it is in Needs you |
| P2603 | The goal | A chart of each day this month; Edit, Archive |

### Time clock: breaks, overtime, billable

From [record](../archive/records/2026-12-21-timeclock-breaks.md):

| # | Open | You should see |
|---|---|---|
| P2610 | Time clock, clocked in, Break (minutes) 30, Clock out | The stretch's hours are 30 minutes shorter; "break 30 min" beside the place |
| P2611 | Clock out with a break longer than the stretch | A refusal, "Break too long"; you stay clocked in |
| P2612 | Team, Add hours: Break 60, Billable ticked, Client "Example Co" | The stretch shows "break 60 min" and "billable to Example Co" |
| P2613 | Team, a person with over 44 hours in the week | Regular, Overtime (amber) and Billable under their name; Overtime reads "none" otherwise |
| P2614 | Settings, Company, Overtime: day 8, week 40 | The week's Overtime changes at once; 0 and 0 shows none |

### Survey

From [record](../archive/records/2026-12-21-survey.md). First tick Survey on the Parts page.

| # | Open | You should see |
|---|---|---|
| P2620 | Survey, Ask for a rating: your own address, About Invoice | "The email is on its way"; an email with "How did we do with ..." and a link |
| P2621 | The same again, within a week | A refusal, "Already asked"; no second email |
| P2622 | The link on your phone | The label and five big buttons, 1 to 5; nothing about the customer |
| P2623 | Tap 4 | "Thank you" and an optional comment box; the link then shows nothing |
| P2624 | Write a comment, Send | "Your comment is in"; sending another shows nothing |
| P2625 | Survey | The figures, a column for each month, your answer in the table with a coloured word |
| P2626 | As a member without Survey | The page is not offered |

### Time clock: bill hours

From [record](../archive/records/2026-12-21-timeclock-invoice.md):

| # | Open | You should see |
|---|---|---|
| P2630 | Time clock as a manager, Bill hours: a client with billable hours, an email, 100 an hour, dates | A draft invoice, one line a stretch, the total; nothing sent |
| P2631 | The same again | A refusal, "Nothing to bill" |
| P2632 | A billed stretch | "On invoice: open it"; no Fix the times |
| P2633 | Parts, Invoices off, then Time clock | No Bill hours |

### Staff documents: onboarding

From [record](../archive/records/2026-12-21-onboarding.md):

| # | Open | You should see |
|---|---|---|
| P3060 | Staff documents, Onboarding, Checklist: two steps, one ending "\| ID", Save | "The checklist is saved." |
| P3061 | Start onboarding: a location and a person | The person with a bar, 0/2, and both steps |
| P3062 | Done beside a step | 1/2; the step leaves the list |
| P3063 | Add that person an ID document | The ID step is done; "All done" |
| P3064 | As that person, Onboarding | Your checklist; "Done: " and the document |
| P3065 | Needs you, with a step still open | One line about onboarding, to this tab |
From [record](../archive/records/2026-12-21-visual-run-2-home.md):

| # | Open | You should see |
|---|---|---|
| P3140 | Home | No title band: the date, a big greeting, counts with a coloured number, then tiles |
| P3141 | Home on a phone | No Today / 7 days chips; one button to change tiles beside the greeting |
| P3142 | Home | The chart in a card headed like "Sales in the last 7 days" with its sum |
| P3143 | Home, Needs you and Today | Each row has its part's icon; Today's items say no "hours ago" |
| P3144 | Home, set up | One card: the meter, the kind of business and Start |
| P3145 | Settings | People and access first; "Name it" on Needs you; short words under each switch |
| P3146 | Settings, Features | "Ready sets" with "Yours · N of M on"; search before All, On, Off |
| P3147 | Billing, Settings, Follow-up emails | Off, 3 days, 3 and 7, 7 and 14; links read "Open ..." |
| P3148 | Email, Sent with nothing sent | A short box: icon and words on one row, the link under them |

From [record](../archive/records/2026-12-21-settings-tiles-live.md):

| # | Open | You should see |
|---|---|---|
| P3207 | Settings, Health and safety tile | "N of M checks OK" or "N checks need a look", then the newest backup's age |
| P3208 | Settings, System tile | The number of jobs (or "Jobs need a look") and how long ago the last release was |
| P3209 | Settings, Apps and connections tile | "N connected"; a service that refuses its key or does not answer is named, in the attention colour |

## Passed

None yet. A line moves here with the date it passed and the phone it was run on.

## Failed, to fix

None yet.

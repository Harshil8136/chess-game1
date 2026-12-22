---
title: "Phone tests owed: owed before 2026-11-19"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests.md, which held these lines until 2026-12-03]
---

# Phone tests owed: owed before 2026-11-19

> **In plain words.** The phone tests of changes made before 2026-11-19, moved here from
> [the living list](../../docs/phone-tests.md) on 2026-12-03 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

### Lists, saved views and bulk actions

From [record](../records/2026-11-03-saved-views.md):

| # | Open | You should see |
|---|---|---|
| P6 | Tasks, pick "Open", name it, Save view | a chip with the name above the list; tapping All and back to it works; Remove takes it away |
| P7 | A records list, filter by a choice | the filters and the list fit; the save field sits under the chips |

From [record](../records/2026-11-03-bulk-actions.md):

| # | Open | You should see |
|---|---|---|
| P29 | Tasks, Open, with two tasks or more: tick two, press Mark done | the bar says "2 tasks chosen" and its buttons wake only once something is ticked; after the press, "Mark done: done for 2 rows" and both are on Done |
| P30 | Tasks, Done: tick the box at the top on a computer, or each task on a phone, press Remove | a dialog asks first; Cancel leaves them; Remove takes them all away |

### Settings

From [record](../records/2026-11-12-quiet-portal.md):

| # | Open | You should see |
|---|---|---|
| P151 | Admin, Scheduled jobs, a day after the deploy | Jobs with nothing to do (alerts, webhooks, automations, usage) show a next run hours away, not minutes; **Run now** on one still runs it within a minute |

From [record](../records/2026-11-03-optional-extras.md):

| # | Open | You should see |
|---|---|---|
| P8 | Settings, then the Modules page | each module a tile with its switch; the extras (daily audit seal, reminders, Get started) as smaller switches inside their tile |

From [record](../records/2026-11-03-get-started.md):

| # | Open | You should see |
|---|---|---|
| P9 | Settings, switch Get started off and save | Home without the card; on again, it is back |

From [record](../records/2026-10-31-access-settings-redesign.md):

| # | Open | You should see |
|---|---|---|
| P10 | Access, Roles, a role | the redesign at phone width: its permissions in groups, Save at the foot |

### Alerts, audit and errors

From [record](../records/2026-11-03-error-log.md):

| # | Open | You should see |
|---|---|---|
| P13 | Alerts | open alerts, the worst first; a server error listed with where, how often and its stack |

From [record](../records/2026-10-21-audit-seal-and-export.md):

| # | Open | You should see |
|---|---|---|
| P14 | Audit log, filter, Download | the list, the filters as chips; the file downloads on the phone |

### Work modules

From [record](../records/2026-10-27-tasks-module.md):

| # | Open | You should see |
|---|---|---|
| P18 | Tasks: make one, mark it done | it shows on Home's Needs you, then leaves |

From [record](../records/2026-10-27-files-module.md):

| # | Open | You should see |
|---|---|---|
| P19 | Files: upload a photo, share a link | the upload from the camera roll, the link copied |

From [record](../records/2026-10-27-expenses-module.md):

| # | Open | You should see |
|---|---|---|
| P20 | Expenses: add one with a receipt photo | the camera opens; the claim goes to approval |

From [approvals](../records/2026-10-27-approvals-module.md), [announcements](../records/2026-10-27-announcements-module.md), [equipment](../records/2026-10-27-assets-module.md):

| # | Open | You should see |
|---|---|---|
| P21 | Approvals, Announcements, Equipment | each list and form fits; a decision is two taps |

From [bookings](../records/2026-10-27-bookings-module.md), [time clock](../records/2026-10-27-timeclock-module.md), [shifts](../records/2026-10-27-shifts-module.md):

| # | Open | You should see |
|---|---|---|
| P22 | Bookings, Time off, Time clock, Shifts | the week or day views fit; clock in and out in one tap each |

From [quotes](../records/2026-10-27-quotes-module.md), [invoices](../records/2026-10-27-invoices-module.md):

| # | Open | You should see |
|---|---|---|
| P23 | Quotes and Invoices: make one, send it | the lines readable; the customer's page shows it |

From [record](../records/2026-10-27-privacy-module.md):

| # | Open | You should see |
|---|---|---|
| P24 | Privacy: search an address | the rows found, grouped by module |

### Customers

From [sign-in](../records/2026-10-27-customer-sign-in.md), [sections](../records/2026-10-27-customer-account-sections.md):

| # | Open | You should see |
|---|---|---|
| P25 | The customer sign-in page, as a customer | the code arrives by email; the account page lists their sections |

From [record](../records/2026-10-27-files-shared-with-customers.md):

| # | Open | You should see |
|---|---|---|
| P26 | A customer's account, Files | the files shared with them open |

From [record](../records/2026-12-03-add-ons.md):

| # | Open | You should see |
|---|---|---|
| P1173 | Vendor: Features, Add-ons, untick one, Save add-ons | Removed at the next update |
| P3016 | Home at 390 and 360, light and dark | The period chips never run under the change-tiles button; the chart dates sit clear of "The 7 days before" |

From [record](../records/2026-12-01-sturdier-and-lighter.md):

| # | Open | You should see |
|---|---|---|
| P1170 | A form's public address on a phone set to dark, send it | the thank-you page is dark, its text and link easy to read |

From [record](../records/2026-12-21-timeclock-breaks.md):

| # | Open | You should see |
|---|---|---|
| P2610 | Time clock, clocked in, Break (minutes) 30, Clock out | The stretch's hours are 30 minutes shorter; "break 30 min" beside the place |
| P2611 | Clock out with a break longer than the stretch | A refusal, "Break too long"; you stay clocked in |
| P2612 | Team, Add hours: Break 60, Billable ticked, Client "Example Co" | The stretch shows "break 60 min" and "billable to Example Co" |
| P2613 | Team, a person with over 44 hours in the week | Regular, Overtime (amber) and Billable under their name; Overtime reads "none" otherwise |
| P2614 | Settings, Company, Overtime: day 8, week 40 | The week's Overtime changes at once; 0 and 0 shows none |

### Goals

From [record](../records/2026-12-21-goals.md). First tick Goals on the Parts page.

| # | Open | You should see |
|---|---|---|
| P2600 | Goals, Refresh figures | "Figures read" with the time; New goal lists figures with their values |
| P2601 | New goal: a figure, a target | One row: value / target, a bar, the pace, a small chart |
| P2602 | A goal behind after the 10th | "Behind" in the warning colour; it is in Needs you |
| P2603 | The goal | A chart of each day this month; Edit, Archive |

### Survey

From [record](../records/2026-12-21-survey.md). First tick Survey on the Parts page.

| # | Open | You should see |
|---|---|---|
| P2620 | Survey, Ask for a rating: your own address, About Invoice | "The email is on its way"; an email with "How did we do with ..." and a link |
| P2621 | The same again, within a week | A refusal, "Already asked"; no second email |
| P2622 | The link on your phone | The label and five big buttons, 1 to 5; nothing about the customer |
| P2623 | Tap 4 | "Thank you" and an optional comment box; the link then shows nothing |
| P2624 | Write a comment, Send | "Your comment is in"; sending another shows nothing |
| P2625 | Survey | The figures, a column for each month, your answer in the table with a coloured word |
| P2626 | As a member without Survey | The page is not offered |

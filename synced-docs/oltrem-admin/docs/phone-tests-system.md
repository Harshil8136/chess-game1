---
title: "Phone tests owed: Backups and System status"
status: living
owner: vendor
last_verified: 2026-11-15
sources: [docs/phone-tests.md, which held the older lines until 2026-11-15; the records each line links]
---

# Phone tests owed: Backups and System status

> **In plain words.** The phone tests still owed on backups and the System pages (status, jobs,
> alerts, the Audit log). [Phone tests owed](phone-tests.md) says how to run them and where a
> passed or failed line goes.

Owed from before 2026-11-19: [the archived list](../archive/phone-tests/phone-tests-system.md); from
19 to 24 November: [the second](../archive/phone-tests/phone-tests-system-2.md).
The CRM's (Sales: deals, contacts, companies) are in [their own list](phone-tests-crm.md).

## Owed

From [record](../archive/records/2026-12-06-dialogs-centred.md):

| # | Open | You should see |
|---|---|---|
| P854 | Any Delete or Remove button | A card mid-screen, not at the bottom; grows in; red Delete last |
| P855 | A New pop-up, then Cancel | Grows in, shrinks out smoothly |
| P856 | Filters, or the bell | Still slides in from the side |

From [record](../archive/records/2026-12-04-crm-phase-0-room.md):

| # | Open | You should see |
|---|---|---|
| P1390 | Admin, System, Status | A Storage box above the budgets: a bar and "N MB of 500.0 MB used, … left" |

From [record](../archive/records/2026-11-26-scheduled-jobs-side-panel.md):

| # | Open | You should see |
|---|---|---|
| P960 | Admin, Scheduled jobs, phone then computer | Four tiles (Jobs, Last 24 hours, Next tick, Plan allowance); Up next and Just ran; a row per job |
| P961 | Tap a job's row | It opens in a panel from the right (the whole screen on a phone), the list behind it; X, Escape or a tap outside closes it |
| P965 | In the panel: a tab, Run now, then Open as a page | Tabs change in the panel; Run now's green note shows there; Open as a page opens the full page |

From [record](../archive/records/2026-11-26-scheduled-jobs-panel-polish.md):

| # | Open | You should see |
|---|---|---|
| P966 | Open a job; press J and K, or the arrows under its name; swipe sideways in the panel | J opens the next job, K the one before; no sideways move |

From [record](../archive/records/2026-11-26-scheduled-jobs-notes-and-pause-all.md):

| # | Open | You should see |
|---|---|---|
| P967 | Pause all for 1 hour with a reason, then Resume all | A green note each time; History lists each change with the reason |
| P968 | A job: Run now with a reason, then Pause with one | The reason shows in Runs and History; the paused card says "Why:" |
| P969 | Watch Next tick, and a job due within the hour | Seconds count down without a reload and roll on after 0 |

From [record](../archive/records/2026-12-01-scheduled-jobs-late-and-stopped.md):

| # | Open | You should see |
|---|---|---|
| P1140 | Scheduled jobs, a normal day | No job Late; Next tick counts |
| P1141 | A job 15 min past due | Late in red under Needs you; all late: Next tick reads Stopped |

From [record](../archive/records/2026-11-26-scheduled-jobs-panes.md):

| # | Open | You should see |
|---|---|---|
| P962 | All jobs | One list, grey head, a part's jobs together; each row's schedule, last and next run, 24-hour strip, state |
| P963 | A job's page: Run now, confirm; then Pause for a day, then Resume | A card in the part's colour at the top with the buttons; a green note after Run now; the dot turns amber, "Paused", and back |
| P964 | The job's tabs: Overview, Runs, Schedule, Access, About | Every tab's content in boxes with a coloured icon; Runs and Access show dots and words |

From [record](../archive/records/2026-12-05-needs-you-watcher.md):

| # | Open | You should see |
|---|---|---|
| P1500 | Home, with a problem open on Status | What failed, What to do, a Check again button |
| P1501 | Press Check again twice | The second says checked less than a minute ago |
| P1502 | Assign to me on an alert; Home | It stays below the rest, "Taken by you" |
| P1503 | Features, Email services: switch on Email domain checks; Status, Check again | A domain missing SPF or DMARC is named, with what to do |

From [record](../archive/records/2026-12-04-fleet-installs-new-clients.md):

| # | Open | You should see |
|---|---|---|
| P1405 | New portal, as Vendor: Backups | A Backup key card, Download the backup key; no command |
| P1406 | Press it; open Backups again | A file downloads; the card is gone; the database can be ticked |

From [record](../archive/records/2026-11-25-alerts-page-remade.md):

| # | Open | You should see |
|---|---|---|
| P810 | Admin, System, Alerts, on a phone | One search, a Show row and a Kind row that scroll sideways, then one line on who is emailed; no big number boxes; each alert one row with a red or amber edge |
| P813 | Alerts: add a note, Save note | The row says Has a note; opened, it shows your note, your name and the time |
| P814 | Alerts: Mute emails, 7 days | The row says Emails muted; opened, Muted until a week from now; Unmute emails turns it back |
| P816 | Sign in from another browser, then Alerts | The access alert opens and the person gets the email; no new "Check what you entered" alert |
| P819 | Computer: the sidebar, then « and » | Portal name, its line and your address in full; folds to icons and back |
| P820 | Phone menu, tap your name at the foot | Full-width drawer: full email, Look and colours, every colour dot (wrapping) and the three theme buttons |
| P1598 | Look and colours, dark: Graphite, then Midnight | Grey page, blue button; then navy again |
| P1601 | Audit log, 90 days, scroll to the end | Older entries load on their own, one day heading each |
| P821 | Search with nothing typed (sidebar, folded icon or phone bar) | A pop-up, not a page: the box, then Opened last (or Go to), rows with an icon tile and the page over its section; key hints on a computer |
| P822 | Type set in the pop-up | Pages first, then what the portal finds (Settings, Roles), each with its section's icon; no Search everything row; tap one and the pop-up closes on that page |
| P823 | Press Ctrl K, then Esc; open it again and tap outside it | It opens and closes both ways; the page under it never changed |
| P1301 | Computer, Automations: J, J, Enter; ? | Row 2 marked, opens; keys sheet |
| P1302 | Users, a session's "5 min ago": hover or tap | The exact time |
| P824 | Open an old link to /search | It lands on Home |
| P825 | Files: search a folder for a word that is elsewhere, tap Search all of Files | The pop-up opens with the word already typed |
| P841 | Alerts: a row | Severity · kind, title, state and owner; time in your zone |
| P842 | Open an alert | Observed activity, Recommended response, one band of facts; Technical details folded |
| P843 | A new-place sign-in alert | Steps if it was them and if not, with Users and Sign-in history links |
| P844 | Resolve as Other, no words; then with words | Refused; then "Other: your words" |
| P845 | Add a note, then Remove note | Shown with your name and time; then gone |
| P846 | Tick two alerts | A foot bar: Selected: 2, assign, resolve, Clear selection |
| P847 | Mute emails 1 day; then Unmute | Muted until (date) with Unmute; then the 1, 7, 30 days track |
| P848 | A table in Data; Home | One back link (‹ Data) above the title; figures read label then number |
| P849 | Computer: point at the bell | Tooltip Notifications, with the unread count |
| P850 | Alerts: look at the tick boxes | Each box is clear of the row's coloured edge |
| P851 | A sign-in alert on a computer | Fits one screen |

From [record](../archive/records/2026-12-01-alerts-tick-gutter.md):

| # | Open | You should see |
|---|---|---|
| P852 | Alerts on a phone: open an alert | The tick box is inside the row's head; the open alert uses the full width; the edge runs the full height |
| P853 | Alerts on a phone: an open alert's mute track | Mute emails and 1, 7, 30 days fit with no sideways scroll |

From [record](../archive/records/2026-11-25-audit-log-days-and-words.md):

| # | Open | You should see |
|---|---|---|
| P780 | Audit log, When: 30 days | A column a day, red where refused; tap one: that day only |
| P781 | Sign in from a browser you have not used before, then open the Audit log | Your sign-in row says New browser in amber |
| P782 | Audit log, search for "approval" or "invoice" | Every row reads as a sentence; no row shows a dotted code like invoices.pay |

From [record](../archive/records/2026-11-25-audit-log-for-investigations.md):

| # | Open | You should see |
|---|---|---|
| P786 | Audit log | Signals with counts; tap one: only those rows |
| P1770 | Audit log, Sign-ins; open a row | Every sign-in; refused say why; opened: Signed in with, Network, Address |
| P1771 | Sign in with Google, press Cancel at Google; Audit log, Sign-ins | Refused row: the person cancelled the sign-in; Step: Returning from Google |
| P787 | Open any row you made today | What changed first; then When, Who, Device beside Place, Network, Request; the rest under Technical details |
| P788 | Download a list as CSV; open the Audit log | "downloaded <file>"; File and Size |
| P789 | Change a setting, then open its row | What changed: old value muted, new in green |
| P790 | With an API key, call the portal once with a wrong secret | A red row naming the key and the reason; Show all beside API key narrows to it |
| P791 | Open a row; Show all beside Address, then Network | The log narrows to each, "(show all)" returns |
| P1260 | AI app reads a few pages; open the Audit log | One row "<key> made N reads in <sections>"; open: each read, its time |
| P1261 | Open an AI assistant call's row | Came in: Through the AI assistant door |
| P1262 | Open a webhook or form row | Request: address, secrets cut; Sent: field names only |
| P1263 | Open two made-up /hooks/ addresses | One red row listing both; Probes 2 |
| P1264 | Open a refused row | "403 Not allowed (KIT-E-0403)", meaning, fix |
| P1265 | Tap Integrity check, then Export | Pop-ups: daily hashes; From, To, CSV |
| P1266 | As staff, then a manager (Filters) | Own rows; the section's |
| P1267 | Watch the Audit log on; open 20 made-up /hooks/ | An alert names you |
| P1291 | Tap Sensitive; change a role | Only those; an alert |
| P1292 | Audit log on a phone; scroll | The day stays on top; initials |
| P1293 | Audit log on a computer | A row a line: time, code |
| P1330 | Audit log, bad link | `/audit?module=Nope`: log, no error |
| P1690 | Open an AI app token row | "<key> refreshed its access token" |
| P1290 | Open a booking; History | Its name, each change |
| P1490 | Settings, Company | CAD, CA, America/Toronto, en-CA |
| P1491 | USD; Add a deal | In USD; old deals keep theirs |
| P1492 | Format en-GB; a list | 5 Dec 2026 |
| P1493 | Add a company | Canada |
| P1494 | Company: tap United States | USD, New York, en-US |

From [record](../archive/records/2026-12-11-servers-and-claude-sessions.md):

| # | Open | You should see |
|---|---|---|
| P1900 | Servers, Connect a server; run the line on a server | One line to copy; Waiting, then Connected with CPU, memory, disk |
| P1901 | Stop the agent for four minutes | A red Offline since band |
| P1902 | Choose services; Restart one; try SSH | Queued, then Done; SSH is refused |
| P1903 | Claude, New session; Stop; Remove | Working or Idle; each asks first |
| P1904 | Open /servers without access | "Contact your administrator" |
| P1950 | Look, as an Owner: pick a theme card, Save the portal's theme | The portal changes colour on the next page; Look shows the card chosen |
| P1951 | Look, Fine-tune: set the primary to a pale yellow, Save | Refused in words ("too light for white text"); nothing changes |
| P1952 | Look, Dark style: Dim, then Black, then Deep; open a page in dark | Each page keeps its style; Deep has a darker sidebar than the page |
| P1953 | Look, Rows: Roomy, Balanced, Compact | List rows grow or shrink; Balanced is the default |
| P2020 | Settings, Company: type EUR, es-MX | The sample invoice changes with each key (beside the form on a computer, kept in view; below it on a phone); a switched-off row reads Off in amber |
| P2021 | Status | A band in the worst state's colour; problem checks open first |
| P2022 | Apps and connections | The list first; a tapped row opens it |
| P2023 | Scheduled jobs | A table (cards on a phone); a paused or failing job has a band |
| P2024 | Servers, Alerts | No new "A page failed in a browser" |
| P2056 | Audit log, 360 px | A folded row opens its rows; a tap opens a sheet; Download if allowed |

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

Owed from before 2026-11-19: [the archived list](../archive/phone-tests/phone-tests-system.md).

## Owed

From [record](../archive/records/2026-12-04-crm-data-core.md):

| # | Open | You should see |
|---|---|---|
| P1391 | Customers, Sales (Deals) | "Make the sales pipeline first" with one button; pressing it shows stage chips Lead to Lost and "The sales pipeline is made" |
| P1392 | Deals, Add a deal | A dialog with name, amount in USD, close date, stage (with its %) and company; saving opens the deal's page with "Added." |
| P1393 | A deal's page | Move to Proposal: "Moved to the new stage."; Log an activity (a call): it shows under What happened |
| P1394 | Sales, Companies, then Contacts | Add a company with a domain, then a contact whose email has that domain: the contact's page lists the company without picking it |
| P1395 | A contact's page | Unlink the company, then Link a record back; Remove asks first, then the list says "Removed." |

From [record](../archive/records/2026-12-04-crm-record-page.md):

| # | Open | You should see |
|---|---|---|
| P1396 | A deal's page on the phone | Chips About, Activity, Related; Activity is chosen; each chip shows its part alone |
| P1397 | A deal's page on a computer | The three parts side by side, no chips; the timeline says who added the deal and when |
| P1398 | Activity, log a call with a mention | It tops the timeline with "Mentioned" and the address; that person gets a notification |
| P1399 | Attach a file (a photo or PDF) | "The file is attached."; it is listed under Files in Related and opens when tapped |
| P1400 | Deals list, tap a deal's name | It opens in a panel from the side; the arrows go to the next deal; Open as a page works |
| P1401 | Deals, Custom fields, Add a field (Choice) | It is listed; the deal's Change dialog asks for it; saved, it shows under More fields |

From [record](../archive/records/2026-12-04-crm-phase-0-room.md):

| # | Open | You should see |
|---|---|---|
| P1390 | Admin, System, Status | A Storage box above the budgets: a bar and "N MB of 500.0 MB used, … left", with "A warning shows at 80% of the room." |

From [record](../archive/records/2026-11-26-scheduled-jobs-side-panel.md):

| # | Open | You should see |
|---|---|---|
| P960 | Admin, Scheduled jobs, on the phone and then a computer | One strip of four tiles at the top (Jobs, Last 24 hours, Next tick, Plan allowance), each with a coloured icon and a green or red line at its foot; Up next and Just ran in their own boxes; each job a row with a dot, a word and an arrow |
| P961 | Tap a job's row | It opens in a panel from the right (the whole screen on a phone), the list behind it; X, Escape or a tap outside closes it |
| P965 | In the panel: a tab, Run now, then Open as a page | Tabs change in the panel; Run now's green note shows there; Open as a page opens the full page |

From [record](../archive/records/2026-11-26-scheduled-jobs-panel-polish.md):

| # | Open | You should see |
|---|---|---|
| P966 | Open a job; press J and K, or the arrows under its name; swipe sideways in the panel | J opens the next job, K the one before, its row tinted; the panel never moves sideways; its tabs stay at its top |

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

From [record](../archive/records/2026-11-22-lighter-database.md):

| # | Open | You should see |
|---|---|---|
| P348 | Settings, Company, Web addresses to watch: add `https://` and your website, Save; open Admin, System, Status after 15 minutes | A Web addresses row in Services says your site answers, state OK |
| P349 | Settings: add a second line, your website then ` \| ` and words that are not on its page; Status after two runs | The row fails, naming that address with "answered without" and the words, and an alert opens |
| P350 | System status, Email lane | An Email services row says your service answers and accepts its key, checked hourly |
| P351 | Audit log, Export, from a day more than 90 days ago (once the portal is that old) | The file still holds that day's rows |
| P352 | Settings: remove the line of P349, Save; System status after the next run | The Web addresses row is OK again and the alert closes |
| P353 | Privacy: open a request, Find their data | The audit part is titled "What they did in the portal, last 90 days" |

From [record](../archive/records/2026-11-24-public-hooks-rest.md):

| # | Open | You should see |
|---|---|---|
| P510 | Open a shared file's link five times quickly | It opens every time |
| P511 | After the fleet key has Zone WAF Edit and the next push: Cloudflare, the portal's domain, Security, WAF, Rate limiting rules | One rule, `oltrem_hooks` |

From [record](../archive/records/2026-11-24-company-time-zone.md):

| # | Open | You should see |
|---|---|---|
| P529 | Settings, Company: the title reads Company time zone; set America/Mexico_City. After 6 PM there, make an invoice due today | It is taken, not refused as past |

From [record](../archive/records/2026-11-24-audit-log-remade-and-full-width.md):

| # | Open | You should see |
|---|---|---|
| P540 | Admin, System, Audit log | Rows read as sentences under Today, Yesterday and dates, at your own clock's times; the summary line says how many entries and refused |
| P541 | Audit log: type a person's name or a record's name in the search, press Enter | Only rows that mention it; the chips keep the search |
| P542 | Audit log: tap 7 days, then People, then Refused | Each narrows the list; the summary line's count changes with it |
| P544 | Sign in twice, then open the Audit log | Your sign-ins are one row with "2 times" |
| P545 | Users and access, Settings, on a computer | The Options card and the settings card each run the full width, every option with its words |
| P546 | Integrations, Email services, a provider's setup, on a computer | The key steps and the paste form side by side, filling the width; on a phone, one under the other |

From [record](../archive/records/2026-11-24-layout-rules.md):

| # | Open | You should see |
|---|---|---|
| P547 | Users and access, Settings, on a computer, then on a phone | On a computer the setting cards sit side by side and fill the row, with no empty half; on a phone, one under another |
| P548 | Users and access, Roles, open a role with special permissions, on a computer | The permission cards fill the row in as many columns as fit; a module alone takes the whole row |

From [record](../archive/records/2026-11-24-request-charts.md):

| # | Open | You should see |
|---|---|---|
| P560 | A day after the next deploy: System status, Requests | The day's requests and failures, a column an hour, and the slowest routes |

From [record](../archive/records/2026-11-24-backup-second-copy.md):

| # | Open | You should see |
|---|---|---|
| P652 | As an Owner with a bucket joined under Files, Storage: Backups, A second copy outside Cloudflare, pick it, Save, then Back up now | Saved; once the run ends, its row under Runs says a second copy was kept at that bucket and checked by size |

From [record](../archive/records/2026-12-04-fleet-installs-new-clients.md):

| # | Open | You should see |
|---|---|---|
| P1405 | New portal, as Vendor: Backups | A Backup key card, Download the backup key; no command |
| P1406 | Press it; open Backups again | A file downloads; the card is gone; the database can be ticked |

From [record](../archive/records/2026-11-24-audit-log-colour.md):

| # | Open | You should see |
|---|---|---|
| P565 | Admin, System, Audit log | Each row's section shows as a coloured dot and name, the colour of its group in the sidebar; refused rows have a red edge |
| P566 | Sign out and in again, then open the Audit log | Your sign-in row names your browser in a few words, such as Chrome on Android |
| P575 | Audit log on a phone | No label or fact breaks onto a new line inside its words (Tamper check, Chrome on Windows, 4 times); a fact that does not fit moves down whole |

From [record](../archive/records/2026-11-25-alerts-page-remade.md):

| # | Open | You should see |
|---|---|---|
| P810 | Admin, System, Alerts, on a phone | One search, a Show row and a Kind row that scroll sideways, then one line on who is emailed; no big number boxes; each alert one row with a red or amber edge |
| P813 | Alerts: add a note, Save note | The row says Has a note; opened, it shows your note, your name and the time |
| P814 | Alerts: Mute emails, 7 days | The row says Emails muted; opened, Muted until a week from now; Unmute emails turns it back |
| P816 | Sign in from another browser, then Alerts | The access alert opens and the person gets the email; no new "Check what you entered" alert |
| P819 | On a computer, look at the sidebar, then press « and » to fold and open it | It is wide enough that the portal's name, its line and your address read in full, never squeezed; it folds to icons and opens again |
| P820 | On a phone, open the menu, then tap your name at the foot | The drawer keeps its full width; the menu above your name shows the full email, Look and colours in full, every colour dot (wrapping to a second line if needed) and all three theme buttons inside it |
| P821 | Tap Search (sidebar, folded icon or the phone bar's) with nothing typed | A pop-up over the page, not a new page: the box on top, then Opened last (or Go to), each row a coloured icon tile with the page's name over its section; key hints on a computer |
| P822 | Type set in the pop-up | Pages first, then what the portal finds (Settings, Roles), each with its section's icon; no Search everything row; tap one and the pop-up closes on that page |
| P823 | Press Ctrl K, then Esc; open it again and tap outside it | It opens and closes both ways; the page under it never changed |
| P1301 | Computer, Automations: J, J, Enter; ? | Row 2 marked, opens; keys sheet |
| P1302 | Users, a session's "5 min ago": hover or tap | The exact time |
| P824 | Open an old link to /search | It lands on Home |
| P825 | Files: search a folder for a word that is elsewhere, tap Search all of Files | The pop-up opens with the word already typed |
| P841 | Alerts: look at a row | Severity · kind on top, the title, Open or Resolved and who it is assigned to; the time in your zone (EST) |
| P842 | Open an alert | Observed activity, Recommended response, one band of facts in your zone; Technical details folded, with the fingerprint's copy button and UTC times |
| P843 | Open a sign-in from a new place alert | What to do if it was them and if not, with Open Users and Sign-in history links |
| P844 | Resolve incident, pick Other, Resolve with no words; then with words | First refused; then resolved, showing "Other: your words" |
| P845 | Add a note, Save note; then Remove note | The note shows with your name and time; removed, it is gone; an empty box cannot be saved |
| P846 | Tick two alerts | A bar at the foot: Selected: 2, Assign selected to me, Resolve selected, Clear selection (unticks both, bar goes) |
| P847 | Mute emails for 1 day; then Unmute | Emails muted until (date, zone) with Unmute; then the 1, 7, 30 days track. Above the list: the notification settings row |
| P848 | Open a page inside a section, such as a table in Data, and a page with figures, such as Home | Above the title one link with a back arrow (‹ Data), no lone chevron; every figure reads label then number (Open 3) |
| P849 | On a computer, rest the pointer on the bell at the top right | A tooltip says Notifications, with how many are unread when some are; the count stays on the bell's corner |
| P850 | Alerts: look at the tick boxes | Each box is clear of the row's coloured edge |
| P851 | Open a sign-in alert on a computer | It fits one screen: two panels, one band of facts, details folded, one note box, the action bar |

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
| P787 | Open any row you made today | What changed first; then When, Who, Device beside Place, Network, Request; the rest under Technical details |
| P788 | Download a list as CSV; open the Audit log | "downloaded <file>"; File and Size |
| P789 | Change a setting, then open its row | What changed: old value muted, new in green |
| P790 | With an API key, call the portal once with a wrong secret | A red row naming the key and the reason; Show all beside API key narrows to it |
| P791 | Open a row; Show all beside Address, then Network | The log narrows to each, "(show all)" returns |
| P1260 | Let an AI app read a few pages, then open the Audit log | One row "<key name> made N reads in <sections>"; open it: each read with its time |
| P1261 | Open a row for an AI assistant call | Came in: Through the AI assistant door |
| P1262 | Open a webhook or form call's row | Request: the address, secrets cut; Sent: field names, never values |
| P1263 | Open two made-up /hooks/ addresses | One red row, each listed; Probes 2 |
| P1264 | Open a refused row | "403 Not allowed (KIT-E-0403)", meaning, what to do |
| P1265 | Tap Tamper check under the count, then Export | Pop-ups: seals; From, To, CSV |
| P1266 | As staff, then a manager (Filters) | Own rows; the section's |
| P1267 | Switch on Watch the Audit log; open 20 made-up /hooks/ | An alert names you |
| P1291 | Tap Sensitive; change a role | Only those; an alert |
| P1292 | Audit log on a phone; scroll | The day stays on top; initials |
| P1293 | Audit log on a computer | A row a line: time, code |
| P1330 | Audit log, bad link | `/audit?module=Nope`: log, no error |
| P1290 | Open a booking; History | Its name, each change |

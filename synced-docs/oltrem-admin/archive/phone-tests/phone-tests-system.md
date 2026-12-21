---
title: "Phone tests owed: Backups and System status: owed before 2026-11-19, and 2026-11-25 and 2026-11-26"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-system.md, which held these lines until 2026-12-03]
---

# Phone tests owed: Backups and System status: owed before 2026-11-19, and 2026-11-25 and 2026-11-26

> **In plain words.** The phone tests of changes made before 2026-11-19 and on 25 and 26 November, moved here from
> [the living list](../../docs/phone-tests-system.md) on 2026-12-03 and 2026-12-20 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

## Owed

From [record](../records/2026-11-12-quiet-portal.md):

| # | Open | You should see |
|---|---|---|
| P150 | Settings, Modules, as the Vendor: switch **Nightly backup**, **Restore drill reminder** and **Daily seal** off and save | Saved; System status lists no backup or seal checks and no backup alert comes back; "Make a copy now" still works |

From [record](../records/2026-11-14-quiet-off-and-switches.md):

| # | Open | You should see |
|---|---|---|
| P201 | Nightly backup off, then Home | Last backup reads Off, last, not counted; Get started has Hide |

From [record](../records/2026-11-14-backups-complete.md):

| # | Open | You should see |
|---|---|---|
| P227 | Nightly backup off, no copy yet: Home | Get started says Switch on backups, opening Backups; no Make it now, no drill step |
| P228 | Backups | Database and Files as ticked rows, one Back up now; anything missing listed with its fix |
| P229 | Backups: Database ticked, Back up now | Steps tick themselves every 5 s; the run ends "checksum matches what was sent" |
| P230 | Backups: tick Files, Back up now, twice | "Copying files: N checked"; the second run copies only new files |
| P231 | Backups: untick both, Back up now | Refused: Tick Database, Files or both |

From [record](../records/2026-11-15-backup-alerts-and-budgets-at-midnight.md):

| # | Open | You should see |
|---|---|---|
| P232 | System status between 00:00 and 01:00 UTC (7 to 8 PM in Toronto) | Each daily budget's note says a new day began and its first figure comes within the hour; State OK; no Needs a look for the budgets |
| P233 | Backups: Back up now with Database ticked, then Alerts once it ends ok | The "Error in flow backup.export" alert is resolved (the other backup alert closes itself after a day) |

From [record](../records/2026-11-15-review-team-cpu-and-first-run.md):

| # | Open | You should see |
|---|---|---|
| P248 | System status on the live portal | Requests Cloudflare stopped today reads 0, and neither CPU row makes State Failing |
| P250 | System status: Worker CPU time per request, 95th percentile | Its figure alone, with a note about the first requests after a quiet spell |

From [record](../records/2026-11-25-alerts-page-remade.md):

| # | Open | You should see |
|---|---|---|
| P810 | Admin, System, Alerts, on a phone | One search, a Show row and a Kind row that scroll sideways, a line on who is emailed; each alert one row |
| P813 | Alerts: add a note, Save note | The row says Has a note; opened, it shows your note, your name and the time |
| P814 | Alerts: Mute emails, 7 days | The row says Emails muted; opened, Muted until a week from now; Unmute emails turns it back |
| P816 | Sign in from another browser, then Alerts | The access alert opens and the person gets the email; no new "Check what you entered" alert |
| P819 | Computer: the sidebar, then « and » | Portal name, its line and your address in full; folds to icons and back |
| P1601 | Audit log, 90 days, scroll to the end; When: 30 days | Older entries load on their own, one day heading each; a column a day; tap one: that day only |
| P821 | Search with nothing typed (sidebar, folded icon or phone bar) | A pop-up, not a page: the box, then Opened last (or Go to), rows with an icon |
| P822 | Type set in the pop-up | Pages first, then what the portal finds, each with an icon; tap one and the pop-up closes on that page |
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

From [record](../records/2026-11-25-audit-log-days-and-words.md):

| # | Open | You should see |
|---|---|---|
| P781 | Sign in from a browser you have not used before, then open the Audit log | Your sign-in row says New browser in amber |
| P782 | Audit log, search for "approval" or "invoice" | Every row reads as a sentence; no row shows a dotted code like invoices.pay |

From [record](../records/2026-11-25-audit-log-for-investigations.md):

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
| P1264 | Tap a refused row's code chip, offline | Popup opens; Fix loads on press |
| P1265 | Tap Integrity check, then Export | Pop-ups: daily hashes; From, To, CSV |
| P1266 | As staff, then a manager (Filters) | Own rows; the section's |
| P1267 | Watch the Audit log on; open 20 made-up /hooks/ | An alert names you |
| P1291 | Tap Sensitive; change a role | Only those; an alert |
| P1292 | Audit log on a phone, scroll; on a computer | Phone: the day stays on top, initials; computer: a row a line, time, code |
| P1690 | Open an AI app token row | "<key> refreshed its access token" |
| P1290 | Open a booking; History | Its name, each change |
| P1490 | Settings, Company | CAD, CA, America/Toronto, en-CA |
| P1491 | USD; Add a deal | In USD; old deals keep theirs |
| P1492 | Format en-GB; a list | 5 Dec 2026 |
| P1493 | Add a company | Canada |
| P1494 | Company: tap United States | USD, New York, en-US |

### Rows moved 2026-12-21

From [record](../records/2026-12-01-alerts-tick-gutter.md):

| # | Open | You should see |
|---|---|---|
| P852 | Alerts on a phone: open an alert, then its mute track | Mute emails and 1, 7, 30 days fit with no sideways scroll |

### Rows moved 2026-12-21, motion kit part B

From [record](../records/2026-12-06-dialogs-centred.md):

| # | Open | You should see |
|---|---|---|
| P854 | Any Delete or Remove button | A card mid-screen, not at the bottom; grows in; red Delete last |
| P855 | A New pop-up, then Cancel | Grows in, shrinks out smoothly |
| P856 | Filters, or the bell | Still slides in from the side |

From [record](../records/2026-12-04-crm-phase-0-room.md):

| # | Open | You should see |
|---|---|---|

From [record](../records/2026-12-05-needs-you-watcher.md):

| # | Open | You should see |
|---|---|---|
| P1500 | Home, with a problem open on Status | What failed, What to do, a Check again button |
| P1501 | Press Check again twice | The second says checked less than a minute ago |
| P1502 | Assign to me on an alert; Home | It stays below the rest, "Taken by you" |
| P1503 | Features, Email services: switch on Email domain checks; Status, Check again | A domain missing SPF or DMARC is named, with what to do |

From [record](../records/2026-12-04-fleet-installs-new-clients.md):

| # | Open | You should see |
|---|---|---|
| P1405 | New portal, as Vendor: Backups | A Backup key card, Download the backup key; no command |
| P1406 | Press it; open Backups again | A file downloads; the card is gone; the database can be ticked |

## Release every 6 hours (moved 2026-12-21)

From [record](../records/2026-12-21-release-every-6-hours.md):

| # | Open | You should see |
|---|---|---|
| P2640 | Test portal, Deployments | Release now button |
| P2641 | Release now | "Release started" |
| P2642 | Later | New fleet row |
| P2643 | Client portal | No button |
| P2644 | Release every 6 hours off | "paused" band |
| P2760 | System tabs | "Usage" where "Free plan" was; same page |
| P2761 | An empty list (Files, empty folder) | Its title no smaller than the text under it |

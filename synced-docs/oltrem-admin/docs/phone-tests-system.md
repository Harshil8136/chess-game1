---
title: "Phone tests owed: Backups and System status"
status: living
owner: vendor
last_verified: 2026-11-15
sources: [docs/phone-tests.md, which held the older lines until 2026-11-15; the records each line links]
---

# Phone tests owed: Backups and System status

> **In plain words.** The phone tests owed on backups and the System pages (status, jobs, alerts,
> the Audit log). [Phone tests owed](phone-tests.md) says how to run them.

Before 19 November, and 25 and 26 November: [the archived list](../archive/phone-tests/phone-tests-system.md); 19 to 24
November: [the second](../archive/phone-tests/phone-tests-system-2.md); the Scheduled jobs panes and notes
of 26 November and 1 December, and the Servers rows of 11 December: [the third](../archive/phone-tests/phone-tests-system-3.md).
of 26 November and 1 December: [the third](../archive/phone-tests/phone-tests-system-3.md);
servers and checks owed since 11 December, releases, checks and jobs of 21 December: [the fourth](../archive/phone-tests/phone-tests-system-4.md); the Status page: [the fifth](../archive/phone-tests/phone-tests-system-5.md).
The CRM's: [their list](phone-tests-crm.md).

## Owed

From [record](../archive/records/2026-12-11-servers-and-claude-sessions.md):

| # | Open | You should see |
|---|---|---|
| P3041 | Connect a server; run the Without sudo line | Connected; chip User service or Restarts by cron; a note says what is missing |
| P3042 | Connect a server; run the sudo line | Chip System service, no note |
| P3043 | Remove a connected server; wait five minutes | Its agent is gone from the server |
| P3044 | Run the uninstall line on a server | The server leaves the list; the Audit log says removed on the server |

From [record](../archive/records/2026-12-21-system-round-25.md): Scheduled jobs.

| # | Open | You should see |
|---|---|---|
| P2958 | Scheduled jobs | A strip of four cells (Jobs, Last 24 hours, Overdue, Next run): two a row on a phone, an odd last cell across the row |
| P2959 | Search, then Up next, By part, Problems | Up next is open; By part shows each part's head as its name and a count pill, never "Access2"; Problems shows its count |
| P2960 | Up next: the tracks | Lanes for the busy parts and Tidy-ups, short marks left of Now, rings to its right; a failed run is red |
| P2961 | Up next: the list | Overdue first with "2 h late", Next hour counting down each second, Later today; six rows each, the rest under "N more"; one "N off" row with Show; no run cells or chevron on a phone |
| P2962 | Light and dark, one other palette | Every part readable, no glow or blur, text not tiny, the side column below the list on a phone |

From [record](../archive/records/2026-12-21-system-round-25.md): Alerts.

| # | Open | You should see |
|---|---|---|
| P2963 | Alerts, with nobody emailed | An amber band "Nobody is emailed about alerts" and Choose who is emailed, which opens the notification settings; gone once someone is set |
| P2964 | Alerts: Today | Open, Critical, Warnings, Assigned (two a row on a phone); 24 bars grow in, red over amber, hours to come empty, times in your zone |
| P2965 | The filter row | One row: Open, Mine, Unassigned, Resolved with counts; the search does not zoom on a phone; Filter holds severity and kind |
| P2966 | Pick a group, then Resolve all | Same signal and title are one row with ×N; the panel is beside the list on a computer, below it on a phone; Resolve all N asks why, then every alert of the group is resolved |
| P2967 | Light and dark | Every part readable, no glow or blur, text not tiny |
| P2999 | Connected, 390 px | Map with your logo (or initials) in the hub; no line crosses it; failed service amber; no sideways scroll |
| P3000 | Pick a job in the segment | Only its cards stay; the other nodes dim; All brings them back |
| P3001 | Filter services; the + button | Cards narrow as you type; + opens Browse; Not set up yet only for parts that are on |
| P3002 | Browse | Filter N services leads the chip row (an icon on a phone); chips scroll inside |
| P3003 | Connect a service | No "Name on this portal"; Paste and the eye work; Connect saves under the service's name |
| P3004 | A service page | Test now, Replace key, ⋯ on one row; Disconnect in ⋯ asks first |

### Motion kit, part A (round 23)

| # | Open | You should see |
|---|---|---|
| P3005 | A service page, Test now | The words slide up to a drawn tick and "Tested", back after 3 s; a failure shows no tick |
| P3006 | Make two changes quickly | The toasts stack small behind the newest, three at most; touch spreads them, swipe sideways sends them away |
| P3007 | Alerts, a resolved one, Delete | The row fades and closes; Undo with a ring brings it back and says Restored; left alone it is deleted after 6 s |
| P3008 | Press any button | A small press to 97% and back; nothing else moves; with reduced motion on, nothing animates |
| P3009 | Connected, press another job in the segment; People, press another state | The pale mark slides under the words to the new choice and the page follows; nothing else moves |
| P3010 | Access map, pick another level; Settings, tap another group in the jump bar | The chosen box slides to the new choice (no jump) |
| P3011 | Jobs or a page that follows something live, when a figure changes | Only the digits that changed turn, like an odometer; nothing turns when the figure is the same |
| P3012 | Any plus that opens a menu or a row; an icon-only Copy | The plus turns into a cross as it opens; Copy's icon becomes a check for two seconds and back |
| P3013 | Browse, press the 44 px filter icon; Settings, press its search icon | The field opens out of the icon instead of appearing at once |
| P3014 | Computer only: move the mouse near Connect or Use this set; over a Browse card or a palette | The button leans up to 4 px toward the pointer and back; a very faint light follows the pointer over the card; neither on a phone |

From [record](../archive/records/2026-12-21-system-look-fixes.md):

| # | Open | You should see |
|---|---|---|
| P3100 | System, Status | All five tabs fit. A part never checked lately has grey day bars, not green. The key step reads in plain words; "Where exactly" opens the names |
| P3101 | System, Usage | "Not every limit is measured yet" while any figure says Not measured |
| P3102 | Scheduled jobs | The ⋯ button sits beside the views; long job and part names wrap; a late job says how late once; Flows give their time in words, in your time zone |
| P3103 | Settings | Tiles and section cells fill their rows; names and switch notes wrap |
| P3104 | Settings, Features | Off is grey; "On now" and the ready sets wrap, none cut; descriptions read whole |
| P3105 | System, Alerts | Open, Mine, Unassigned and Resolved all fit; times are local |
### Look faults, visual run 1 (2026-12-21)

From [record](../archive/records/2026-12-21-look-faults-run1-b.md):

| # | Open | You should see |
|---|---|---|
| P3120 | Files on a computer | The search, pin, Ask AI and bell side by side, none over another |
| P3121 | Files, an empty folder | One card: "Drop files or a folder here.", no box inside it |
| P3122 | Phone: Files, the Quick access cards | A long address ends in an ellipsis with the date still shown |
| P3123 | Integrations, Browse | The filter and All count the same; jobs are underlined tabs that fade at the edge |
| P3124 | Browse, the Email group | "Sends the portal’s mail" once under the heading; cards say API or SMTP, no repeated tags |
| P3125 | Browse in dark | Resend's mark shows; Sender and Sender (SMTP) read SE and SS |
| P3126 | Phone: Integrations' tabs | Words only; Developer is whole |
| P3127 | Phone: Home | A sum keeps CAD beside the figure; the setup step is one row with Start at its right |
| P3128 | Home with things waiting | No "need you" pill and no repeat of what Needs you lists; the band says "Check …" and names the parts |
| P3129 | Phone 360: a role's page | The JSON tab is whole; the figure says Owner only; group headings are plain |
| P3130 | The same page, light and dark | The level segments and the picked one have clear edges |
| P3131 | Phone: Appearance | The small preview shows whole lines only, nothing over the Readable badge |

From [record](../archive/records/2026-12-21-look-faults-run2-b.md):

| # | Open | You should see |
|---|---|---|
| P3170 | Status with a job overdue | The cause card names the job; its lane is first and says Needs a look |
| P3171 | Status, then Usage | The requests chart is on Usage, not under the checks |
| P3172 | Alerts, pick a group | One count on the row and on Resolve all; What to do is said; the alerts are folded |
| P3173 | Alerts, the search field | The filter is an icon inside it |
| P3174 | Scheduled jobs | The four figures, then the search; Flows is folded at the foot |
| P3175 | Jobs, the 24 hour tracks | No two lanes share a colour |
| P3176 | Integrations, Browse | Sending email and Storing files with their tiles; R2 and Workers AI say Built in |
| P3177 | Browse, Suggested | Up to four, under "From the parts you switched on" |
| P3178 | Integrations, Settings | The Email domain checks switch is here, not over Connected or Browse |
| P3179 | Alerts, "Notifications and keeping" | Opens to who is emailed, quiet hours and how long alerts are kept |
| P3180 | Alerts, open an alert | Each latest time has what was seen on its own line under it; Home's "What kind of business" card sits whole inside the setup card; Browse headings line up with their cards |

From [record](../archive/records/2026-12-21-visual-run-3.md):

| # | Open | You should see |
|---|---|---|
| P3200 | Reports | Five tabs at most, the last one More; pressing More shows the other views in a row under the tabs |
| P3201 | Reports, The days as a table; Time clock, Add a note | A plain button with a small arrow, no black triangle; it opens in place |
| P3202 | Settings, System, Cloudflare plan | Workers and Workers Paid (never "Free"), each with Cloudflare's mark |
| P3203 | Lists | The word Lists once, in the title; one figure, Records |
| P3204 | Stock, with at least one item | Items, Low and Out of stock as three coloured figures |
| P3205 | Users | Under the table a key to the coloured marks; dates in words; Roles says "to give" |
| P3206 | Home, Needs you | Open looks the same on every row; a folded alert reads "Critical, and 3 more like it" |

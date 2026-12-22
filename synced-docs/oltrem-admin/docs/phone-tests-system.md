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
of 26 November and 1 December, and the Servers rows of 11 December: [the third](../archive/phone-tests/phone-tests-system-3.md);
servers and checks owed since 11 December, releases, checks and jobs of 21 December, Status rows P2341 to
P2347: [the fourth](../archive/phone-tests/phone-tests-system-4.md); the Status page, the Servers and Claude
sessions rows of 11 December and System round 25: [the fifth](../archive/phone-tests/phone-tests-system-5.md).
The CRM's: [their list](phone-tests-crm.md).

## Owed

From [README](../packages/core-health/docs/declaring-a-check.md#running-the-checks):

| # | Open | You should see |
|---|---|---|
| P2950 | Status, with a check the timer has not run lately | Grey "Not run lately", "N not run" on its lane; the title and Copy the report count the same |

From [README](../modules/jobs/README.md#the-pages):

| # | Open | You should see |
|---|---|---|
| P2951 | Scheduled jobs, a five-minute job with nothing to do | "in 6 h, or when work comes", never a bare "in 6 h" |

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

From [record](../archive/records/2026-12-22-visual-run-5.md):

| # | Open | You should see |
|---|---|---|
| P3210 | Home | The tiles button fits the screen edge; "Mark as seen" sits on the "What changed" line; Needs you text is whole |
| P3211 | Home, computer 1280 px wide, Ask AI open | Figure cards two a row; no amount runs into the next card; no period chip is faded at the edge |
| P3212 | Alerts; Status, the key setup steps | "Notifications and keeping", "The 2 alerts" and "Where exactly" have a small arrow, no black triangle |
| P3213 | Scheduled jobs | The four figures are two short rows; "Next hour" is a small label over its list |
| P3214 | Roles, open a role | The six figures are three a row; the area cards are tighter |
| P3215 | Settings, Features, in light and dark | A colour key under the bar; group names easy to read; the first ready set is "All parts on"; an On switch is filled |
| P3216 | Billing, Settings | An empty box says "Not set" or what it inherits; the days box is as wide as the others; "Off" is grey |
| P3217 | Computer, sidebar foot, pointer on your email | The whole address |

From [record](../archive/records/2026-12-22-visual-run-6.md):

| # | Open | You should see |
|---|---|---|
| P3230 | Tasks, then tick one | No bar above the list; ticking shows one at the foot of the screen with the count and Mark done, and the list does not move |
| P3231 | Home, Needs you | No "Invalid input" items |
| P3232 | Settings, Time, Overtime | "No daily limit, over 44 hours a week", no brackets or quotes |
| P3233 | Forms, Create form; Lists, Create list | The name once, at the top |
| P3234 | Roles, New role; Reports, Services; Status | Section names are not smaller than the text under them |
| P3235 | Appearance, with no palette library | The palette's name, no greyed button |
| P3236 | Settings, System, the report for an AI | "Workers" or "Workers Paid", not "free plan" |

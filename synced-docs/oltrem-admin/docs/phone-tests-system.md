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
servers and checks owed since 11 December, releases, checks and jobs of 21 December: [the fourth](../archive/phone-tests/phone-tests-system-4.md).
The CRM's: [their list](phone-tests-crm.md).

## Owed

From [record](../archive/records/2026-12-11-servers-and-claude-sessions.md):

| # | Open | You should see |
|---|---|---|
| P1900 | Servers, Connect a server; run the line on a server | One line to copy; Waiting, then Connected with CPU, memory, disk |
| P1901 | Stop the agent for four minutes | A red Offline since band |
| P1902 | Choose services; Restart one; try SSH | Queued, then Done; SSH is refused |
| P1903 | Claude, New session; Stop; Remove | Working or Idle; each asks first |
| P1904 | Open /servers without access | "Contact your administrator" |
| P3041 | Connect a server; run the Without sudo line | Connected; chip User service or Restarts by cron; a note says what is missing |
| P3042 | Connect a server; run the sudo line | Chip System service, no note |
| P3043 | Remove a connected server; wait five minutes | Its agent is gone from the server |
| P3044 | Run the uninstall line on a server | The server leaves the list; the Audit log says removed on the server |
| P2020 | Settings, Company: type EUR, es-MX | The sample invoice changes with each key (beside the form on a computer, below it on a phone) |
| P2341 | Status, 390 px | A band: state, problem, "n of m checks pass", one Check again; no wrapped words |
| P2342 | Status | A row a lane: "n checks", 30 bars, dot and word, ⋯ |
| P2343 | Status, a lane with a problem | Open; each check has Fix, none Check again; ⋯ has both |
| P2345 | Free plan tab | Four cards; a figure like "109K of 5M rows" on one line |
| P2346 | Free plan, Today | "resets" in your zone; bars grey, amber or red past a line |
| P2347 | Free plan | A band: the closest budget and when measured |
| P2024 | Servers, Alerts | No new "A page failed in a browser" |
| P2056 | Audit log, 360 px; a bad link | Folded row opens its rows; a tap opens a sheet; Download if allowed; `/audit?module=Nope`: log, no error |
| P2301 | Scheduled jobs, 390 px | Plain figures; one card by part; a row: title, pace, 24 marks, next run; nothing wraps by word |
| P2302 | Search, filter, More | The list narrows; Pause all and Resume all ask first, not red |
| P2303 | Tap a job, or open /jobs/<id> | A sheet at /jobs?job=...; Back closes; Esc closes; no coloured top border |
| P2304 | In the sheet | Run now, Run soon, Pause, More work without a reload; four insights; last 20 runs |
| P2361 | Features, 390 px; switch a part off, Undo | One card, "n of m on", no chips; off at once; Undo returns it |
| P2362 | Two switches in a second; Customers off, Cancel, confirm | One Audit row; dialog lists what stops |
| P2363 | Search "zzz"; an off part | "No feature matches"; its extras greyed |
| P2364 | Status fix button | "Open Features" |
| P2321 | Integrations, Connected | Map with your logo at the hub, cards by job; a card opens the service |
| P2322 | A refused key | Amber "Sign in again", not green |
| P2323 | Browse | Search, kinds; elsewhere kinds link; no Stripe |
| P2324 | Browse, no free mark | Initials on brand colour |
| P2325 | A connection, 390 px | Name line, full sub line, state row; no one-word lines |
| P2326 | Band, light and dark | Text readable |
| P2327 | Overview | Plain figure row, no coloured borders |
| P2328 | Key tab | Added, who, last four, last check; no open form |
| P2329 | Replace key | One dialog; key checked on save |
| P2330 | Remove | Dialog names the key; red "Remove <name>" |
| P2331 | The one that sends | No Remove; says why |
| P2332 | Domain, Reports tabs | Only where the service has them |
| P2333 | Test tab | Result under the form |
| P2334 | Make it send, Take out | Plain buttons |
| P2335 | Tabs on a phone | No sideways page scroll |
| P2336 | Dark mode | Band, tabs readable |
| P2337 | Browse, Find from domain | Found services under Connected |
| P2381 | Dark mode | Graphite |
| P2382 | A client's mark | Initials only |
| P2383 | PNG mark upload | Colours follow it |
| P2384 | Palettes tab | 2 across |
| P2385 | A card's line | Ratios, no wrap |
| P2386 | A stepped palette | One line says so |
| P2387 | Allowed, list | Ticked saved |
| P2388 | Allowed, all | Saved |
| P2389 | Status colours | Readable |
| P3017 | Features, Scheduled jobs, Alerts, System status, Browse's filter; Settings at 390 | Amber "Off" and "Overdue" read clearly; info buttons, job and alert tabs and links press easily; "See every setting" sits by its heading |

From [README](../packages/core-health/docs/declaring-a-check.md#running-the-checks):

| # | Open | You should see |
|---|---|---|
| P2950 | Status, with a check the timer has not run lately | Grey "Not run lately", "N not run" on its lane; the title and Copy the report count the same |

From [README](../modules/jobs/README.md#the-pages):

| # | Open | You should see |
|---|---|---|
| P2951 | Scheduled jobs, a five-minute job with nothing to do | "in 6 h, or when work comes", never a bare "in 6 h" |

From [record](../archive/records/2026-12-21-system-round-25.md):

| # | Open | You should see |
|---|---|---|
| P2952 | Status, with no Cloudflare key | One amber band: a title, then three numbered steps side by side, one link each; stacked on a phone |
| P2953 | Status | A ring that draws in, its number the passes, a pulsing dot in the title; the title, ring and Copy the report agree |
| P2954 | Status, with a check the timer has not run lately | One violet card "One cause behind most of this", "+N checks", Open Scheduled jobs; none when nothing is stale |
| P2955 | Status: Every check, the last 30 days | All lanes closed but the worst; press one: it opens smoothly to a line per check, a small button each |
| P2956 | A lane's ⋯ menu, on a problem | Turn off X is there, not under the check |
| P2957 | Status on a phone, light and dark | Cells on a second row, no times, legend wraps, nothing cut off; with reduced motion nothing moves |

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

---
title: "Phone tests owed: Home and the frame: owed before 2026-11-19, and 28 November to 5 December"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-frame.md, which held these lines until 2026-12-03]
---

# Phone tests owed: Home and the frame: owed before 2026-11-19, and 28 November to 5 December

> **In plain words.** The phone tests of changes made before 2026-11-19, moved here from
> [the living list](../../docs/phone-tests-frame.md) on 2026-12-03 and 2026-12-21 (the lists of 28 November to 5 December) to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

# Phone tests owed: Home and the frame

From [record](../records/2026-11-12-instant-pages.md):

| # | Open | You should see |
|---|---|---|
| P153 | Open Users, then Settings, then press Back; open Settings again from the sidebar | Back shows Users at once; Settings opens at once the second time. Remove someone's access on another device and press Back on theirs: the page shows, then the refusal replaces it |

From [record](../records/2026-11-12-ui-foundation.md):

| # | Open | You should see |
|---|---|---|
| P157 | Home, light and dark; then the setup page (`oltrem deploy --page`) | The sidebar mark, Home's welcome band and the setup page's mark and main button are one solid colour, with no glow under them; buttons look as before |

From [record](../records/2026-11-12-no-wasted-room.md):

| # | Open | You should see |
|---|---|---|
| P164 | Users, Roles and Settings on the phone, then on a computer | Title and main button on one line; search and filters right under; content in the top fifth; no empty side band |
| P167 | System status: press **Copy the report for an AI** and paste it in a note; press **Check again now** | The paste names every check, the budgets and alerts; each problem links to its fix; checks run again within five minutes |
| P168 | Email settings, Integrations | Brevo, Resend, Mailgun and Mailtrap show their logos; **Get a key** and **Docs** open the provider's own page in a new tab; a dropdown in a card opens in full, not cut off |
| P169 | Addresses: scroll so a default address's dropdown sits near the foot of the screen, then open it; then open one near the top | Near the foot its choices open upward over the line, all of them visible; near the top they open downward |

From [record](../records/2026-11-12-bold-look-and-role-pages.md):

| # | Open | You should see |
|---|---|---|
| P170 | Records, then Tasks, then System status, then Users | Each page in its section's colour (green Work, blue Users, violet System): the picked filter, an empty list's icon |
| P171 | Open a dialog with a long list in dark mode (Addresses, Edit), and scroll | The scrollbar is slim, in the page's colour, with no grey track and no arrows |
| P172 | Roles | One even list: each role a row with its name, what it reaches, a bar and count of permissions, who holds it and an arrow; the three ready sets on one line under it |
| P173 | Open a role, then a module's arrow; scroll to the foot | Levels a segmented control; a module opens without stretching its neighbour; special permissions are rows with a box; the save bar never covers "Who holds it" |
| P174 | Tap the heading of a sidebar group (Users & access), open another page, then reload | The group folds shut with its arrow turned and stays shut on the next page; the group of the page you are on is always open |

From [record](../records/2026-11-12-system-status-report-fixes.md):

| # | Open | You should see |
|---|---|---|
| P176 | Settings, Modules, Audit log: switch **Daily seal** off and save; then System status | No `audit.sealed` line, and `jobs.runs` is OK even though the seal job stays paused |

From [record](../records/2026-11-12-change-permissions-page.md):

| # | Open | You should see |
|---|---|---|
| P178 | Users: open someone who is not an Owner, then Change permissions; untick one that says From their roles, tick one that says Not in their roles, Save changes | Boxes ticked as they have it, with why; after Save: Taken away, Given to them, each with Reset |

From [record](../records/2026-11-13-plain-cards-and-module-list.md):

| # | Open | You should see |
|---|---|---|
| P180 | Settings, then Modules; untick Analytics, then tick it again; Save | One list per group, each row an icon, name, words and a box lined up with the rows above; Analytics' icon goes grey while unticked; extras sit under their module |
| P181 | Home, Email settings > Integrations, and Tasks with nothing in it | Cards are white with colour only in the icon or logo; the empty Tasks box is short, with no glow |

From [record](../records/2026-11-13-cloudflare-key-from-the-phone.md):

| # | Open | You should see |
|---|---|---|
| P182 | System status, while the key is still refused | A box above Checks, "Cloudflare does not accept the portal’s key", with three steps; Open the key form opens Cloudflare with D1 Edit and Account Analytics Read chosen |
| P183 | Make the key, set it as `KIT_OPS_TOKEN` in the Worker's Variables and Secrets, then Check again now | The box is gone and each budget shows today's use; Daily seal's Fix button opens Modules |

From [record](../records/2026-11-13-email-menu-on-a-phone.md):

| # | Open | You should see |
|---|---|---|
| P187 | Home, then Users; tap ☰ each time, then outside the drawer | The menu opens every time at your page; a tap outside closes it |

From [record](../records/2026-11-13-find-pages-and-jump-back.md):

| # | Open | You should see |
|---|---|---|
| P188 | Open three pages, tap Search, type "back", tap Backups | The box lists recent pages; typing finds Backups, which opens |
| P189 | Home, after opening a few pages; then Sign out and in again | "Jump back in" shows a chip for each page you opened; after signing out it is gone until you open pages again |

From [record](../records/2026-11-13-users-page-and-motion.md):

| # | Open | You should see |
|---|---|---|
| P190 | Tap Users, then each tab | One Users row in the sidebar; the page has a sideways row of tabs, the open one underlined |
| P192 | Tap a group's heading twice in the menu; open a dialog | The group folds and opens smoothly; drawers and shades leave as they came |

From [record](../records/2026-11-13-reads-and-changes-at-once.md):

| # | Open | You should see |
|---|---|---|
| P193 | Email, Inbox: tick two conversations and press Archive; then press the star on another | The two rows go the moment you press, with no dimming; the star turns at once; after a moment the list is the same |
| P194 | Email, Inbox: on a bold (unread) conversation use Mark as read, then Snooze on another | The row turns plain at once; the snoozed row leaves the list at once |
| P195 | Turn on flight mode, press the star on a conversation, then turn it off | The star turns, then turns back, and the page says the change may not have been saved |

From [record](../records/2026-11-14-home-makeover-and-header-bell.md):

| # | Open | You should see |
|---|---|---|
| P196 | On a computer, any page; then Notifications | A round bell at the head's right with the unread figure; no Notifications row in the sidebar |
| P197 | Home on the phone | A greeting with today's date; three figures as plain numbers, no rings; a figure jumps to its part |
| P198 | Home, At a glance | One lined-up list, what needs a look first; a tap opens the page |

From [record](../records/2026-11-14-quiet-off-and-switches.md):

| # | Open | You should see |
|---|---|---|
| P199 | Backups, then Audit log | Switches under the title; a flip saves at once and says Switched |
| P200 | System status: press Turn off beside a warning | The warning goes; its alert closes within minutes |

From [record](../records/2026-11-14-loading-orb-and-status-list.md):

| # | Open | You should see |
|---|---|---|
| P202 | Open a page on a slow connection | An orb of dots in a chip at the top, no line |
| P203 | Press Save on a setting | The orb turns inside the button until the answer |
| P204 | System status | Only problems listed, buttons on their row; "N checks pass" opens the rest |

From [record](../records/2026-11-14-sidebar-rail-and-notifications-panel.md):

| # | Open | You should see |
|---|---|---|
| P205 | Sidebar closed: tap rows in each group | Icons stay put; the tint glides to the row tapped, never wider than the rail |
| P206 | Bell on any page; Unread; close | A panel over the page; Unread stays in it; X, Escape or outside closes it |
| P207 | Write on a computer: ⋮ More | A card over the message, not in the bar; a tap outside closes it |
| P208 | Write: drop or paste a file; ⋮ and template | No page scroll; file attached; one bar, cards whole |
| P209 | Sent: open one | Coloured tags; subject with Forward, Send again |

From [record](../records/2026-11-14-switched-off-pages-and-head-menus.md):

| # | Open | You should see |
|---|---|---|
| P225 | Bulk mail off in Modules; a list with contacts: Send email, then Switch on Bulk mail | "This page is part of Bulk mail"; the press opens New campaign to that list, saying Switched on |
| P226 | A list's ⋮ (with Bulk mail on and off); then Edit name and description | The menu opens just under the ⋮ and fades in, then fades out on a tap elsewhere; the edit window opens |

From [record](../records/2026-11-12-screen-actions-behind-the-door.md):

| # | Open | You should see |
|---|---|---|
| P132 | On the live portal, once the fleet has updated it (no deploy needed): Look and colours, tap a palette; the account menu, tap a colour dot; then a theme icon, and close and open the sidebar | The colours change at once and stay after a reload; no "Not signed in" (KIT-E-0401) page |

From [record](../records/2026-11-11-portal-name-icon-font.md):

| # | Open | You should see |
|---|---|---|
| P130 | Home, then leave it open a minute while an email goes out or a task changes | A figure that changes glides to its new number instead of jumping |
| P129 | Tap from Home to People, Settings and Email | The sidebar stays where it was scrolled and marks the new page; pages open a little quicker; the letters are the new font, Inter |
| P128 | Settings, Name and icon: Upload a picture, pick a logo from the phone, Save | The picture shows in the tile, the sidebar, the top bar and the tab; it stays after a reload; a file that is not a picture is refused in words |
| P127 | As the Vendor or an Owner: Settings, Name and icon: type a new name, tap an icon, Save | The sidebar, the phone's top bar and the browser tab show the new name and icon; Initials puts the letters back |

From [record](../records/2026-11-11-setup-page-look.md):

| # | Open | You should see |
|---|---|---|
| P125 | On the PC: the start page (`npm start`), Overview and Put it on Cloudflare; narrow and dark too | A band names the next move; tiles have icons; a ring shows the steps done; the steps sit on one line |
| P124 | On the PC: `npm run setup`; at step 2 pick Add another Vendor, type a second address of yours | The next list has it with the Another Vendor chip; after the deploy it signs in as a Vendor |

From [record](../records/2026-11-08-look-3-pages.md):

| # | Open | You should see |
|---|---|---|
| P90 | Email settings, Integrations, before email is set up: Ready to send | Each check that stops email says what to do in a soft coloured box you can press, not a long underlined line; the letters on the service tiles are easy to read |
| P79 | Email in the sidebar, then its tabs row | The page that lists every email sent is called Delivery log, in the tabs row and as its heading (no Activity) |
| P78 | System status, Alerts, with nothing open; then Roles | An empty list shows a calm box with its sentence centred, not a thin strip; the roles sit on a white card |
| P77 | Settings: change one value (a time zone, or a switch), then press Save changes in the dark bar that rises at the foot; then change one and press Discard | No Save on each row; the bar appears only once something changed, says "Your changes were saved" after Save, and Discard puts the value back |

From [record](../records/2026-11-08-look-3-foundation.md):

| # | Open | You should see |
|---|---|---|
| P74 | Settings, Users or any page with a switch or a tick box; then wait on a page that shows a toast (save something) | Switches and tick boxes are round, smooth and in the portal's colour, also in dark; the toast draws a line that empties over six seconds and stops while your finger is on it |
| P73 | Any page: open your account (Menu, then your name at the foot), press the green dot; then the moon icon | The colours change in a circle spreading from the dot, the menu stays open on the same page; dark mode spreads the same way. With reduce motion on in the phone's settings, it just changes |

From [record](../records/2026-11-11-compose-and-phone-bar.md):

| # | Open | You should see |
|---|---|---|
| P72 | Any page on the phone, scrolled to the bottom | Nothing sits along the bottom any more: the page runs to the foot of the screen; the page's own heading (with its buttons) is under the bar at the top, no empty space above it |

From [record](../records/2026-11-08-vendor-accounts.md):

| # | Open | You should see |
|---|---|---|
| P68 | On the live portal as the Vendor: People & Access, Vendor access, Vendor accounts: Add a Vendor account with a second address of yours; then sign in with that address on another browser; then, as the first Vendor, Switch off the second | The second address lands on Home as a Vendor with no invite to accept; once switched off, its next page says No account here; your own row has no Switch off |

From [record](../records/2026-11-08-first-run-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P66 | Email settings, Integrations, the Resend service whose last check failed: paste a new key from resend.com/api-keys and press Save the new key | The page says the new key was sealed and checked just now; Last check shows today's time and Worked, and Ready to send turns green (a wrong key shows Resend's answer at once) |
| P65 | On the PC: pull, then `npm run deploy` in the client folder. On a portal with no company yet, open it as the Vendor | The Create the company form shows the Owner named at step 2 as the first Owner, not owner@example.com |
| P64 | On the PC: pull, then `npm run deploy` in the client folder; at step 6 open the link it shows (or let the browser open) and allow cf; stop it once to see it start again 10 seconds later. Then on the phone sign in as the Vendor, make the company if asked; then sign in as a person named at step 2 | Step 6 shows a link and a code and sets the door; the Vendor lands on Home; the named person lands on Home with their role, no Invite or Accept pressed |

From [record](../records/2026-11-05-no-key-door.md):

| # | Open | You should see |
|---|---|---|
| P63 | On the PC: pull, then `npm run deploy` in the client folder; allow cf in the browser when it opens. Then on the phone open the portal as the Vendor, and as an address nobody invited | The deploy says the door is set; the phone gets the email-code page (no "Cloudflare" button), the Vendor lands on Home, the stranger reads "No account here" |

From [record](../records/2026-11-04-setup-people.md):

| # | Open | You should see |
|---|---|---|
| P61 | After Update it: Users, under Named at setup press Invite all; then on another phone (or a private tab) open the portal as one of those people and enter the code from the email | Users says the invitations are made and no email is needed; the other person lands on "You are invited … as Member" (or Admin, Owner), presses Accept and sees Home |

From [record](../records/2026-11-04-sign-in-and-static-files.md):

| # | Open | You should see |
|---|---|---|
| P60 | The live portal, after Update it: open its address, enter the code from the email | Home loads with its look (colours, the sidebar), not "Not signed in"; a second page opens without a reload |

From [record](../records/2026-11-04-colour-pass.md):

| # | Open | You should see |
|---|---|---|
| P59 | In the dark theme: Email, Write, then Settings, then Look and pick two other palettes | main buttons are a deep colour with white text, not pale with dark text; text boxes a shade darker than their card; a switch that is on has the same deep colour; links and tabs still light and easy to read |

From [record](../records/2026-11-04-phone-top.md):

| # | Open | You should see |
|---|---|---|
| P58 | Email, Templates, then Users, then a list in Records | the bar says Email (or Users, Records) with its coloured icon; no second big title or description under it; the tabs right under the bar; a list's own name still shows under the tabs |

From [record](../records/2026-11-03-get-started.md):

| # | Open | You should see |
|---|---|---|
| P1 | Home on a new portal | "Get started: 0 of 5 done", each open step a row; tapping one opens its page |

From [record](../records/2026-10-28-sidebar-without-reloads.md):

| # | Open | You should see |
|---|---|---|
| P3 | The menu button, then a section | the sidebar slides in over the page; a section opens without the whole page reloading |

From [record](../records/2026-10-29-shorter-sidebar.md):

| # | Open | You should see |
|---|---|---|
| P4 | Any page with tabs (Email, Access) | the tabs as one sideways row under the title, the open one marked |

| # | Open | You should see |
|---|---|---|
| P33 | Notifications, How you are told: switch Tasks' By email off | "Saved" shows at once, no Save button; the next task given to you is under the bell and no email comes |

From [record](../records/2026-11-03-look-2.md):

| # | Open | You should see |
|---|---|---|
| P35 | Save any change (a task done), then a change refused (a form left blank) | "Saved" or "done" comes up at the bottom right (the foot on a phone) and leaves by itself after 6 s; a refusal stays until you press × |
| P42 | Automations, Files, a booking | the filters (All, On, Off) are soft chips; what you can do (New automation, Upload a file, New folder) are white buttons with a border, so the two never look alike |
| P43 | Search (the magnifier), Customers, a records list, a form's answers | each search is one field with the magnifier in front and the arrow inside; Enter or the arrow searches |

From [record](../records/2026-11-03-looks.md):

| # | Open | You should see |
|---|---|---|
| P40 | Your account (the foot of the sidebar), Look and colours: tap Emerald, then Dots; then open Tasks; switch the theme to Dark | each tap changes the page at once with a "saved" note; the green and the dots stay on every page and in dark; Back to the portal's own returns the blue |

From [record](../records/2026-11-03-look-2-step-2.md):

| # | Open | You should see |
|---|---|---|
| P47 | Notifications, How you are told, on the phone | one grid, a row per module with two switches, In the portal and By email, all in view without sideways scrolling |
| P48 | Look and colours | each palette a gradient tile, each background a small preview; the one in use ringed; a tap changes the page at once |
| P49 | Users, Locations, Add a location; then Files, a file, Make a link | the add form opens in a dialog; the link comes up in the corner and stays until you press × |

From [record](../records/2026-11-03-look-2-step-3.md):

| # | Open | You should see |
|---|---|---|
| P50 | Bookings, Notifications, Tasks with nothing in them | the same dashed box on each, never a box inside a box |
| P51 | Settings on a computer, then on the phone | on the computer each setting's name and words on the left, its box and Save on the right; on the phone one under the other |
| P52 | As an Owner: Look and colours, pick Forest and Grid, press Make it everyone's look; then sign in as another user | "saved for everyone"; the other user sees green and the grid without picking anything; their own pick still wins on their phone |

From [record](../records/2026-11-03-easier-setup.md):

| # | Open | You should see |
|---|---|---|
| P54 | Home on a new portal, as the Owner: tap Connect an email service | the one-step email setup opens straight away, not the list of integrations |

From [record](../records/2026-11-03-undo.md):

| # | Open | You should see |
|---|---|---|
| P45 | Records → a list → a record → Remove the record | the notice in the corner says it was removed and has Undo; Undo brings the record back with its values; leave it and it stays removed |

From [record](../records/2026-11-15-one-sidebar-and-colour.md):

| # | Open | You should see |
|---|---|---|
| P242 | Any page, press Menu | The drawer as narrow as the computer's sidebar, no wide blank strip beside the names; a long address ends in … |

From [record](../records/2026-12-01-start-by-itself.md):

| # | Open | You should see |
|---|---|---|
| P1171 | PC: start/windows.cmd; Stop, Local, Start; reopen | Production running; later Local starts alone |

From [record](../records/2026-11-28-needs-you-watcher.md):

| # | Open | You should see |
|---|---|---|
| P1080 | Home, an alert nobody took | A row per alert, worst first; Assign to me takes it |
| P1081 | A connection: wrong key, press Check | One email "<name> stopped working"; Home row has Check again |
| P1082 | Right key back, Check again on Home | The row leaves; Alerts shows it resolved |
| P1083 | Backups two days late | Back up now starts a copy; the row leaves once done |

From [record](../records/2026-12-02-one-look-everywhere.md):

| # | Open | You should see |
|---|---|---|
| P1190 | A role, then Roles | Permissions, Assigned to, JSON tabs; counts "12 of 76" |
| P1191 | Settings: edit a field, Discard | Save bar with Discard and Save changes; Discard restores and hides it |
| P1193 | Audit log, Tasks, Reports | Find box, one chip row, rest in Filters; a filter on keeps Filters open and the link |
| P1194 | Scheduled jobs, Data, Customers | Each state a dot and a word; counts plain numbers; no badges |
| P1195 | Home, Settings, Files, Data | Every group one plain card; a meter only for amounts |
| P1196 | Apps and Data on a phone | Each row shows its section's icon or the service's logo, no letter squares |

From [record](../records/2026-12-03-shared-integration-code.md):

| # | Open | You should see |
|---|---|---|
| P1340 | Customers, Data, Files, Invoices: a link in a notice | Bold, brand colour, underlined |
| P1341 | A form designer: add a Choice field, move it up, remove it | Each said in a notice |

From [record](../records/2026-12-03-section-design-passes.md):

| # | Open | You should see |
|---|---|---|
| P1342 | A customer | One card: avatar, name, quote and invoice buttons; facts on tiles |
| P1343 | Customers, Quotes, Invoices (computer) | Add at the tabs' right end; chips read All 0 |
| P1344 | A form, then its fields | No "All forms" link under the name; each field's Remove is a bin icon |
| P1345 | Bookings, a room | Book it beside the name, Remove it last |
| P1346 | A task | One card: Mark done beside the name; facts on tiles |
| P1347 | Tasks on a computer | New task beside the title; under Open, location chips read Main site 0 |
| P1348 | Approvals, a list | For you 0 and Asked by you 0 |
| P1349 | A time-off request, an expense | One card each; Approve beside the name |
| P1350 | Equipment, an announcement | Hand it over or Mark as read beside the name |
| P1351 | Email, Templates, computer | New template at the line's right end |
| P1352 | Settings, then Features | One card; "n of m on" per group |

From [record](../records/2026-12-04-no-row-for-one-button.md):

| # | Open | You should see |
|---|---|---|
| P1353 | A key's Permissions, phone | Buttons wrap in the card |
| P1354 | A task on a computer | History, Change it, Remove it, Mark done on the title's line; no row under the card |
| P1356 | My access, then a task's comment box, on a computer | Report a sign-in beside Sign-ins; Add the comment as wide as its words |

From [record](../records/2026-12-04-record-card-on-a-phone.md):

| # | Open | You should see |
|---|---|---|
| P1357 | A key's History, phone | Buttons in two even columns |
| P1358 | The same key's History | 30 small stubs along the base, the busy days as bars |
| P1359 | A customer on the phone | Status and Last signed in side by side; Email and Added each on a row of their own |

From [record](../records/2026-12-04-bigger-portal-mark.md):

| # | Open | You should see |
|---|---|---|
| P1360 | Any page, phone and computer | The portal's logo larger, rounded, soft shadow; the name a little larger |

From [record](../records/2026-12-04-status-in-plain-words.md):

| # | Open | You should see |
|---|---|---|
| P1362 | Backups, something missing | Open the setting, no command |

From [record](../records/2026-12-04-api-keys-page.md):

| # | Open | You should see |
|---|---|---|
| P1375 | Allow an AI app (a sign-in from Claude) | One centred column: logo, question, warning, who asks, Cancel, Allow |
| P1379 | Approvals, Apps, Jobs, Invoices | Standard words: Pending, Healthy, Succeeded, Overdue, Unpaid |
| P1381 | Automations, Jobs, Status, Approvals | One word per state: Enabled, Healthy, Failing, Pending |
| P1430 | Any page on a computer, a picture as the icon | Logo first in the sidebar, no white box; fold button right of the name |

From [record](../records/2026-12-05-free-plan-resource-cut.md):

| # | Open | You should see |
|---|---|---|
| P1420 | Jobs, a job of a part off (invoice reminders) | Next run a day ahead; on again: runs in 2 min |
| P1421 | Home, then Reports | Deploy card and Reports as before; "counted to" at most 15 min old |

From [record](../records/2026-12-05-apps-page-makeover.md):

| # | Open | You should see |
|---|---|---|
| P1431 | Integrations, Apps | One card per kind; slim rows, small Connect |
| P1432 | Apps, a chat alert made | Connected: one row each, worst first |
| P2929 | Billing, Settings tab | Groups as cards with "N settings · M changed"; a row has a name, its help sentence and its control; a changed row has a bar, a Changed tag and Reset |
| P2931 | Billing Settings on a phone | Chips of the groups sit above the toolbar and scroll sideways; the control sits under its label; a switch stays on the right |

### The look choices, 5 December (moved 2026-12-21)

From [record](../records/2026-12-05-look-choices.md):

| # | Open | You should see |
|---|---|---|
| P1511 | Any page, its tabs, a list | White page; tabs underlined; square ticks |
| P1523 | Users, a person, Look: Save look | Their next page, any device |
| P1530 | Home | The setup card shows "Set up: X of Y" and the next step |
| P1552 | Keys, phone; Contacts | Find box on its own line; buttons clear |
| P1560 | Tasks (Done), an announcement, a customer | Times read "Dec 6, 2026, 9:15 a.m. EST", never "2026-12-06 14:15 UTC" |
| P1561 | Approvals, phone: tap Answered | The chip scrolls into view |
| P1562 | Audit log after adding a contact and pipeline | "added the contact …", "added a pipeline in CRM" |
| P1832 | Clients, Sales or Service: open any pop-up, and a case's head | Pink, never the error red; red only on a real failure |
| P1833 | Deals, Mine or Follow-up overdue with nothing in it | "No follow-ups are overdue" and Show all, no blurb or Add |
| P1834 | Any list with a filter on: Save view | Name the view, blue Save view button, big close X |
| P1835 | Health, Free plan budgets before a reading; Shifts, Timeclock | "Not measured", grey; times in "Toronto time" |
| P1836 | Sidebar: Sales, Billing, Clients, System | Sales 4 tabs; Billing: Quotes, Invoices, Shipments, Products; Privacy, Deployments "Also here" |
| P1860 | Projects, Quotes, Invoices lists: tap a row | It opens; a chevron ends each row; ticks still work |
| P1861 | Quotes and Invoices on a computer | Date and total stay on one line |
| P1862 | Billing, Settings; Settings page | One column of headed groups, no side menu; "Changed 0, of N settings" |
| P1863 | Receiving, Add an item; Create list | A narrow card, fields two to a row, dropdown picks |
| P1864 | A room's booking page: title, Mon-Fri 9-5, you as host, Take bookings, Save | "Taking bookings" and the link |
| P1865 | Another phone: the link, pick a time, name, email | Times by day; "You are booked"; an email with a cancel link |
| P1866 | The room's day; CRM, Contacts | The guest on the booking; a contact with a task due then |
| P1867 | The link again; cancel link, Cancel; book again, staff cancel it | Time gone, then free; guest mailed |
| P1868 | A Google-busy hour; new link; untick Take bookings | Not offered; old link closed; closed |
| P1869 | Email tabs; Connect, an app | Compose, Drafts, Sent, Delivery log, Settings; a centred pop-up |
| P1940 | A company: tap Activity | Tab lights at once; a slow load shows the orb mid-page; the page eases in |

From the menu and Settings round (2026-12-15):

| # | Open | You should see |
|---|---|---|
| P1970 | A computer, any page | A rail of icons, each named under it |
| P1974 | As the Vendor, lock the portal's menu; sign in as another person | Their Menu choice is greyed; the portal's shows |
| P1976 | Search: `>`, then `#`, then "dark" | Actions only; records only; Dark style found |

---
title: "Phone tests owed: the flows fixed on 15 November: owed before 2026-11-22, and the 22 November lists"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-flows.md, which held these lines until 2026-12-03]
---

# Phone tests owed: the flows fixed on 15 November: owed before 2026-11-22, and the 22 November lists

> **In plain words.** The phone tests of changes made before 2026-11-22, moved here from
> [the living list](../../docs/phone-tests-flows.md) on 2026-12-03, 2026-12-10, 2026-12-11 and 2026-12-21 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

### Every form

From [record](../records/2026-11-15-flows-fixed.md):

| # | Open | You should see |
|---|---|---|
| P251 | Tasks: New task, type a title, give it to an address nobody has, press Make it | The dialog opens again with the reason at its top and everything typed still there; reloading the page shows Tasks, not an error |

### People and access

From [record](../records/2026-11-15-flows-fixed.md):

| # | Open | You should see |
|---|---|---|
| P252 | People: Invite someone who already has an account, then the same address twice | Refused each time with the reason; the address stays in the field |
| P253 | People: invite someone new | Queued for email to them, not Emailed; the invitation has Send again, Copy link and Revoke (Revoke asks first) |
| P254 | Open an invitation link and press Accept | Home says You joined; opening the same link again explains it was used, with no Accept |
| P255 | Access, Locations: rename a place to the name of its sibling | Refused: two places side by side need different names |
| P256 | Access, as the Vendor: open My access | Your access, read only, with nothing to change by mistake |
| P257 | Access: Make someone an Owner | A dialog asks first |
| P258 | Settings: change two values, one of them wrong, and save | The reason names the wrong one and both typed values are kept |
| P259 | Delivery log: a message that is being tried again | Trying again, with the last try's time |

### Work

From [record](../records/2026-11-15-flows-fixed.md):

| # | Open | You should see |
|---|---|---|
| P260 | Bookings: pick a room, choose Fri, book a taken time | The refusal stays on Fri, not Today; Another day picks a later day, shown as its own chip |
| P261 | Approvals, as the only Owner: ask for a yes, open it | You answer this one yourself, with Approve; Approve asks first, then it is approved |
| P262 | Tasks, Mine: New task, Give it to me, Make it (also as the Vendor) | The task is yours, under Mine |
| P263 | New automation: Something happens, Send an email; fill To, Subject, Message; Create automation | It opens on, with a done notice; with a value missing, Run now is greyed |
| P264 | Files: Make a link on a file | A Copy button beside the link |
| P265 | Files: Share with the customer, to an address that is no customer | Refused, with a link to Customers; to a customer, the notice says the email is queued |
| P266 | Files: move a file to the trash | It is in the trash, the days it is kept, and Undo; Undo brings it back |

### Team and sales

From [record](../records/2026-11-15-flows-fixed.md):

| # | Open | You should see |
|---|---|---|
| P268 | Quotes: a draft for an address that is no customer, then Send | That address is not a customer yet, with Add them; Send is refused the same way |
| P269 | Quotes: a quote the customer accepted | Make the invoice, opening a filled invoice; after it is sent, Open invoice N instead, and the quote is not offered again |
| P270 | Quotes or Invoices: Send, then Email it again | The email is queued, not emailed; with no email service, it says it waits for one, with Email settings |
| P271 | Time off, Expenses, Time clock, as the only Owner: your own request, claim or hours | Approve, Mark paid and Fix the times work for you; nobody is emailed about your own answer |
| P272 | Shifts: plan a shift for yourself | You land on that week with the draft and Publish the week (1); the publish dialog offers only places with drafts |
| P273 | Shifts, Equipment, Time clock: an address field | The company's people suggested, you first; an unknown address is refused with Invite the person |
| P274 | Time off on days already asked for; a customer who exists; an equipment tag in use | Each refusal links what it clashes with |
| P275 | Customers: open a customer with quotes | Their quotes and invoices, newest five, with Make a quote for them |
| P276 | Privacy: a Delete their data request, Find their data, then It is them | Links to their quotes and invoices, plain words on what cannot be erased; the results stay after It is them |
| P277 | As a customer on /account: Decline an open quote | Are you sure? Your answer is final, then Yes, decline |
| P278 | Expenses: claim with a file that is not a photo or PDF | The claim is kept and the notice says the receipt was not |

### Alerts, Developer, Backups, Deployments

From [record](../records/2026-11-15-flows-fixed.md):

| # | Open | You should see |
|---|---|---|
| P280 | Developer: a job that is off, a webhook refreshed twice within a minute | The job reads Off with no Check again now; the second refresh is refused |
| P281 | Backups on a new portal | Database greyed with its reason; no false alert |
| P282 | Deployments | From reads Computer, Fleet or the commit |
| P283 | Get started, when the last email check failed | Email is not ticked |
| P284 | Settings, Modules: untick Customers | Quotes and Invoices switch off with it, and the page says so |

### Email and campaigns

From [record](../records/2026-11-15-flows-fixed.md):

| # | Open | You should see |
|---|---|---|
| P285 | Campaigns, as the only Owner and approver: a draft over the approval limit, step 4 | Send it; the dialog says your yes is recorded as the approval, and it starts |
| P286 | Email settings, Setup: a new address and a wrong key, Connect | The new address stays; the key was refused and nothing changed; the old service still sends |
| P287 | A campaign's Message: a subject too long, Save | Subject and words are still there |
| P288 | Lists: Paste addresses with not an address | The text stays; the words name the addresses, no CSV advice |
| P289 | Setup: a failed test or reports line, Try again | That line is checked again |
| P290 | A sent campaign's not heard notice: Register delivery reports | Setup's Delivery reports, registered in one press |
| P291 | A draft's From, with a sender whose domain is not passing | It waits for its domain to pass its check, linked to the domain |
| P292 | Write, or Send me a test, with no working service | One sentence: it waits (or fails if the key failed); the test is queued, with Delivery log and Email settings |
| P293 | Lists, Contacts: Remove | A dialog asks first |
| P294 | A broken unsubscribe link | A small page saying the link is no longer known and what to do |

### Finished on 20 November

From [record](../records/2026-11-20-left-items-finished.md):

| # | Open | You should see |
|---|---|---|
| P295 | As the only Owner: Approvals, Ask for a yes, then For you, and Home | Your own request is in For you, counted, and Home's Needs you says 1 request waits for your answer |
| P297 | Company time zone America/Mexico_City; new automation On a schedule | Time reads At (America/Mexico_City); next run 08:00 there |
| P298 | The same time zone, then a campaign's Pace | The sending hours name America/Mexico_City |

### Permissions anyone can follow, 22 November (moved 2026-12-21)

From [record](../records/2026-11-22-permissions.md):

| # | Open | You should see |
|---|---|---|
| P369 | Roles, then Create role | Roles Admin, Member, Viewer; Start from offers the same; module levels None, View, Edit, Manage; fresh sign-in a small tag beside its permission |
| P371 | On that page pick Deny on one permission, Save without the box; then tick "Yes, deny what I picked", Save | First "Confirm the deny" with your pick kept; then saved, and that row reads No, denied for them |
| P372 | An old link to someone's Overrides page | It opens their Permissions page |
| P373 | Roles, any role but the Owner | Rank "N of M, the Owner first" with Move up and Move down; Move up says the rank was changed and the role moves up the list |
| P374 | A role, JSON tab; paste an Allow `lists.*` statement, Save | Names like `lists.read`; Copy copies; after Import only Lists' permissions ticked |
| P375 | The same box with `"Effect":"Deny"`; then a user's Permissions, JSON | Refused, text kept; the user's JSON lists each role and own Allow or Deny |

The Apps page's tests (P376-P385, P468-P474, P512-P514, P797-P798, P910-P916, P930-P947) are in [Phone tests owed: the Apps page](phone-tests-apps.md).

### Connected data, the Data pages, 22 November (moved 2026-12-21)

You need a database to read: an Upstash Redis database (free) with its Read Only token is the
quickest.

From [record](../records/2026-11-22-connected-data-pages.md):

| # | Open | You should see |
|---|---|---|
| P386 | Work, Data | "No database connected yet" with Connect a database; Admin, Features lists Data under Work with its words |
| P387 | Connect a database; paste Upstash's REST URL and Read Only token, Find my database; or only the URL | With both: "Connected. The database answered the first check." and its key groups under Tables; with only the URL: "This is Upstash Redis", the address filled in, the form first, asking for the Read Only token; no key is ever shown back |
| P388 | A key group, All keys; a column chip, Next page, then search part of a key | Sort chips above one card per key; search keeps the sort from page one; First page and Clear the search work |
| P390 | Change key; paste a wrong token, Save and check | "The new key is saved, but the database did not answer", then "The service refused the key" with what to press, the service's own words in small type |
| P391 | Change key with the right token; then Check now twice quickly | "The new key is saved, and the database answered"; the second press answers at once without a new check |
| P392 | View-only person: Data, Apps; then given Data at Manage, open a database and a service | Data refuses; then no Change key or Remove; a service says "Ask an Owner" |
| P393 | Remove database; Keep database, then Remove database again | One confirm saying the database itself is not touched; Keep leaves it; Remove lands on Data with "The database is removed from the portal" |

### First run and Home, 22 November (moved 2026-12-21)

From [record](../records/2026-11-22-first-run-and-home.md):

| # | Open | You should see |
|---|---|---|
| P410 | A new portal, signed in as its first Owner: Home | At the top, "What kind of business do you run?" with the kinds of business as chips in one sideways row |
| P411 | Press Shop | Set up for your business with Shop picked, and "Which of these do you use?" with every feature as a chip: Bookings, Quotes and Approvals not selected, Invoices selected |
| P412 | Clear Tasks, press Set up the portal for this | Set up; Tasks is gone from the sidebar, the others as selected; Home no longer asks the question |
| P413 | Users, Invite | "Same access as" with a chip per user; press one: their role is picked and the location reads theirs, with a line saying it is copied |
| P414 | Home, Get started: Switch on backups (Nightly backup off) | System, Settings, with Nightly backup among the switches at the top |
| P415 | Home, Get started: Invite a second person; then Name who gets alerts by email | The Invite page; then System, Settings, scrolled to the Alerts card |
| P1303 | Invoices, Card payments: paste a Stripe test restricted key, Connect Stripe | Test mode, connected; a publishable key is refused with what to paste |
| P1304 | As a customer, Account: an invoice To pay, Pay by card, card 4242 4242 4242 4242 | Back on Account, "being confirmed"; a minute later Paid, and the thank-you email |
| P1305 | Card payments: Disconnect | Pay by card gone from Account; Stripe's Webhooks list no longer has the portal's |
| P1306 | Apps, Calendar: Continue with Google, allow | A company calendar in Google holds your bookings, shifts and days off |
| P1307 | Book something; Calendar card: Sync now | It shows in that Google calendar; cancelled, it goes |
| P1308 | Add a Google event, then book over its time | Refused as busy; Disconnect removes the calendar |
| P1470 | Calendar card after Continue with Google | "Linked to" your Google email, as in Audit |
| P1481 | Calendar card: Google Meet link "When I tick it", Save and sync | Book it shows "Add a Google Meet link"; ticked, the event in Google has a Meet |
| P1482 | Calendar card: untick Tasks, reminders 1 hour, Save and sync | Tasks leave the Google calendar; events remind an hour before |
| P1737 | Approvals: search, Filter by Asked by, then Asked by you | Found; the chip keeps the search; late needed-by in red |
| P1738 | For you: tick two, Approve, confirm | Both approved, each asker emailed; an AI change is left |
| P1739 | A request: Decline in the foot bar, pick Over budget | Declined, reason shown in Activity; Other needs a note |
| P1740 | An AI app's request | What will change lists its fields; Technical details folded |
| P1741 | Ask for a yes: Purchase, amount 1,240.50, a vendor and a link | The request shows Purchase, $1,240.50, the vendor and the link |
| P1742 | As a decider: More info, ask a question; then as the asker, reply | Needs info, then back to Pending; both steps in Activity, each emailed |
| P1743 | A request's page: add a comment | It shows in Activity with your name |
| P1744 | Approvals, Rules: Purchase at or over 1000 answered by one person | Your 1500 purchase waits only for them; others cannot answer it |
| P1752 | Rules, While you are away: a stand-in until next week | The stand-in can answer what the rule gives you |
| P1753 | A quote, More, Ask for approval | Ask dialog opens with the quote's title, amount and link |
| P1754 | Waiting email's link, signed in | Approve asked at once; one press approves |
| P1755 | Owner opens a request a rule gives to someone else | "You may answer in their place"; the step says it |
| P1767 | Approvals, a request | Title with one line under it; a plain Summary card beside Details and Activity; no glowing cards |
| P1768 | Approvals list, a request an AI app asked | Asked by shows the key's name, not a key address |
| P1769 | Approvals tabs | Approvals, Rules, Settings; Ask for approval on the title line; tick a row and the Approve bar shows |
| P1791 | Your waiting request, Change it: change the amount, Save and ask again | A new request with the new amount; the old one Withdrawn |
| P1792 | Any request, Ask again | Ask dialog filled from it; Ask makes a new one |
| P1793 | Receiving, an item on order, More, Ask for approval | Ask dialog as a Purchase with the item and vendor |
| P1885 | Website forms, with answers from the last 30 days | One line above the list: "First reply, last 30 days: half within ... · ...% within an hour · N waiting" |
| P1886 | An unreplied answer; reply by email from its page | "Not replied yet", then "Replied after" a time |
| P1887 | In Mail, reply to someone who filled in a form | Their answer says "Replied after ..."; waiting goes down |
| P2540 | Website forms, New form, Quote request; send it from a page with a file attached | The answer lists the file as a link; it opens in Files, Website forms, Quote request |

## Passed

None yet.

## Failed, to fix

None yet.

### The codebase review, 20 November

From [record](../records/2026-11-20-codebase-review.md):

| # | Open | You should see |
|---|---|---|
| P302 | Mail setup: press Send test | An answer within about 15 seconds: ready, or the next step to take |
| P303 | Expenses, Invoices and Quotes: open one with an amount in a currency other than yours | Amounts and currencies as before |
| P306 | System status | Files storage, Campaign reputation and the email allowance checks are listed and green |
| P307 | Email's inbox: archive or delete every message of one conversation, then come back after an hour | The conversation is gone from every box |

### Your two picks, 21 November

From [log](../records/2026-11-25-to-26-verification-log.md):

| # | Open | You should see |
|---|---|---|
| P308 | Settings, Modules, Access | Ending access emails and Access review reminder stay as you left them on your portal; a portal set up from now on shows both off |
| P309 | Email, Sent, after an email Brevo or Cloudflare gave no clear answer for | It reads May have been sent, not Failed, and was sent once only |

### Safer and calmer, 21 November

From [record](../records/2026-11-21-safer-and-calmer.md):

| # | Open | You should see |
|---|---|---|
| P310 | Settings, Modules | Sign-in alerts, Unusual sign-ins, What changed card and Service status are off; everything else as you left it |
| P311 | Switch Sign-in alerts on, then sign in from another browser | An email naming that browser, your country and the time, with Sign out everywhere |
| P312 | My access, Your sign-ins | Each browser signed in as you, this one marked; Sign out everywhere asks first, then signs you out |
| P314 | Switch Unusual sign-ins on; System status | Unusual sign-ins is listed and OK |
| P315 | Settings, Files, Allowed types: documents; then upload a photo in Files | Refused: This kind of file is not allowed here; set back to any, the photo uploads |
| P316 | Files, share a file with a passcode and your email address; open the link from the email | The email names the file and says a passcode is asked; a wrong passcode asks again; the right one downloads |
| P318 | Switch What changed card on; Home | What others changed since you last looked; Mark as seen leaves Nobody else changed anything |
| P319 | Forms, Try the form and send an answer; then the inbox | The answer is bold and Unread (1); open it and go back, it is plain; Mark unread makes it bold again |
| P320 | Switch Service status on; System status, Check again now | Service status is listed, naming Cloudflare and your email service |

From [record](../records/2026-11-22-audit-log-fuller.md):

| # | Open | You should see |
|---|---|---|
| P321 | Change a task's title and due day, then Audit log | Details shows Title and Due on old → new, with address and browser |
| P322 | Change a customer's name and note, then Audit log | To what is Customer and the start of their id, never their name; Details shows Name and Note: Changed (the value is not kept) |
| P323 | Edit a role (rename it, add a permission), then Audit log | To what is the role's old name; Details shows Name: old → new and Added: the permission |
| P324 | On a new portal, as an Owner, with a grant of someone else ending this week, open Home | Needs you says 1 person's access ends this week; a review is due after 90 days without one |

### Connect apps, 22 November

From [record](../records/2026-11-22-connect-apps.md):

| # | Open | You should see |
|---|---|---|
| P326 | Chat alerts, Slack; paste a link from Slack (Incoming Webhooks), Connect Slack | Slack is connected; a test line arrives in the channel; Your chat alerts lists it as Working |
| P327 | Chat alerts, Discord; paste any web address that is not Discord's | Refused: that is not a Discord address, with the start of the right one |
| P328 | Calendar, Create my calendar link, then Add to Google Calendar (or Apple Calendar on an iPhone) | The calendar app asks to add it; your bookings, shifts, days off and due tasks show there within a day |
| P329 | Spreadsheets, pick Invoices, Create a spreadsheet link; in a new Google Sheet paste the cell into A1 | The invoices fill the sheet; Your spreadsheet links shows it, Last used once the sheet read it |
| P330 | The same link, Delete link, then refresh the sheet | The dialog asks first; the sheet shows the link no longer works |
| P331 | As a person whose role lacks Share live spreadsheets, Spreadsheets | Ask an Owner, and no Create button; the Calendar tab still works for them |

### A frame that never moves, 22 November

From [record](../records/2026-11-22-smooth-phone-frame.md):

| # | Open | You should see |
|---|---|---|
| P332 | Email settings: tap each tab in turn, then back | The title and the row of tabs never move; a tab's buttons sit under the tabs; the row does not scroll by itself while the tab you tapped is in view |
| P333 | Any two pages from the sidebar | The content fades in quickly; nothing slides, blurs or rises in one part after another |
| P334 | Modules: scroll to the foot and back, tick a few boxes, Save | Scrolling is smooth; the top bar is solid, nothing shows through it; after Save the page fades back once |
| P335 | Audit log: open a row's Details that shows an address | Everything stays inside the screen, the Done tag too; the page never slides sideways and its scroll does not jump |
| P336 | Any page on the phone | The title is small (the size of the top bar's name), the tabs and content start higher |

### Calm and modern, 22 November

From [record](../records/2026-11-22-calm-and-modern.md):

| # | Open | You should see |
|---|---|---|
| P337 | Modules, light and dark | A plain page, no colour wash; the chips small rounded squares; Save a flat button; no coloured bar before Work |
| P338 | System status | Its figures as plain numbers in a row (16 Checks, 14 OK…), no boxes; a state a dot and a word |
| P339 | Email settings, Integrations, then Addresses | Find from a domain and Connect sit under the tabs; switching tabs never moves the title or the tabs |
| P340 | Audit log | Each row's Done is a green dot and the word; the marked tab is underlined with no box behind it |

### Starting setup and imports, 22 November

From [record](../records/2026-11-22-starting-setup-and-imports.md):

| # | Open | You should see |
|---|---|---|
| P341 | As the Owner of a new portal, Home | Get started's first step is Set up for your business; it opens the page (on a portal whose modules were saved before, the step is already ticked) |
| P342 | Set up for your business; tap Shop, then Office | The kinds in one sideways row; each tap shows in words the modules it switches off, the roles and the list it makes |
| P343 | Pick a kind, Set up the portal for this | "The portal is set up for your business"; switched-off modules shown; Admin above Member; the starter list in Records; Next steps offer Add your locations |
| P344 | Customers, Import from a spreadsheet; choose a CSV file with Email and Name columns | How many customers were added and how many skipped as customers already; nobody gets an email |
| P345 | Users, Invite people; empty box, choose a CSV of addresses, Send | "N addresses found" fill the box, nobody invited yet |
| P346 | Admin, Settings, Features, Reports, switch on Monday summary | The switch stays on after the page reloads |
| P347 | Your inbox on the Monday after, from 01:00 UTC, on a portal with work done in the last two weeks | "Last week at" the company: the work done last week against the week before, and how to switch it off |

### Five groups and plain names, 22 November

The rows above this section use the names of their day: Records is now Lists, Modules Features,
Bulk mail Campaigns, Analytics Reports, System status Status, Connect apps Apps, and
Integrations (the email keys) Email services, under Admin, Integrations.

From [record](../records/2026-11-22-five-groups-and-names.md):

| # | Open | You should see |
|---|---|---|
| P354 | The sidebar | Home, then Customers, Work, Team, Email and Admin, Admin last; each group in its own colour |
| P356 | Admin, System | Five tabs: Status, Alerts, Backups, Deployments, Audit log |
| P357 | Admin, Settings | Three tabs: Settings, Features, Set up for your business; Features lists the modules under the five groups |
| P358 | An old bookmark (/records, /settings/parts, /providers) | Each opens, under its new name: Lists, Features, Email services |

From [record](../records/2026-11-22-calm-and-modern.md):

| # | Open | You should see |
|---|---|---|
| P359 | Forms (or Users and access, Roles) on the phone, dark, with your Aurora look | No darker strip behind the title; Create form is a compact button beside the title, nothing past an edge |
| P360 | Look, Aurora, then any page | The background is a faint glow, no patches or blotches behind the content |

### Each section's own Settings tab, 22 November

From [record](../records/2026-11-22-section-settings.md):

| # | Open | You should see |
|---|---|---|
| P361 | Admin, Settings, Settings | Name and icon, Colours for everyone, then Each section's settings: a row per section with how many settings it holds; no currencies, no trash days |
| P362 | Customers, Sales | Three tabs: Quotes, Invoices, Settings; Settings holds both currencies and One currency for all |
| P363 | Work, Files, Settings tab: change Time in the trash, Save | "Saved", and you stay on Files' Settings tab |
| P364 | Email, Settings | The sending settings, then Set up: Setup, Addresses, Mail setup, Forwarding; no Email settings row in the sidebar |
| P366 | Users and access, Settings | The two job switches at the top, then Set up: Access reviews, Vendor access; opening one keeps Settings marked |
| P367 | Your name at the foot of the sidebar, My access | Your own page, no Users and access tabs; as an Owner, no Ask for access |
| P368 | Users and access, Groups, a group; Users, someone with a role at a location | The group's page is titled with its name; the role reads "Role at Location"; a grant without an end reads "No end date" |

### Permissions anyone can follow, 22 November

From [record](../records/2026-11-22-permissions.md):

| # | Open | You should see |
|---|---|---|
| P369 | Roles, then Create role | Roles Admin, Member, Viewer; Start from offers the same; module levels None, View, Edit, Manage; fresh sign-in a small tag beside its permission |
| P371 | On that page pick Deny on one permission, Save without the box; then tick "Yes, deny what I picked", Save | First "Confirm the deny" with your pick kept; then saved, and that row reads No, denied for them |
| P372 | An old link to someone's Overrides page | It opens their Permissions page |
| P373 | Roles, any role but the Owner | Rank "N of M, the Owner first" with Move up and Move down; Move up says the rank was changed and the role moves up the list |
| P374 | A role, JSON tab; paste an Allow `lists.*` statement, Save | Names like `lists.read`; Copy copies; after Import only Lists' permissions ticked |
| P375 | The same box with `"Effect":"Deny"`; then a user's Permissions, JSON | Refused, text kept; the user's JSON lists each role and own Allow or Deny |

The Apps page's tests (P376-P385, P468-P474, P512-P514, P797-P798, P910-P916, P930-P947) are in [Phone tests owed: the Apps page](../../docs/phone-tests-apps.md).

### Connected data, the Data pages, 22 November

You need a database to read: an Upstash Redis database (free) with its Read Only token is the
quickest.

From [record](../records/2026-11-22-connected-data-pages.md):

| # | Open | You should see |
|---|---|---|
| P386 | Work, Data | "No database connected yet" with Connect a database; Admin, Features lists Data under Work with its words |
| P387 | Connect a database; paste Upstash's REST URL and Read Only token, Find my database; or only the URL | With both: "Connected. The database answered the first check." and its key groups under Tables; with only the URL: "This is Upstash Redis", the address filled in, the form first, asking for the Read Only token; no key is ever shown back |
| P388 | A key group, All keys; a column chip, Next page, then search part of a key | Sort chips above one card per key; search keeps the sort from page one; First page and Clear the search work |
| P390 | Change key; paste a wrong token, Save and check | "The new key is saved, but the database did not answer", then "The service refused the key" with what to press, the service's own words in small type |
| P391 | Change key with the right token; then Check now twice quickly | "The new key is saved, and the database answered"; the second press answers at once without a new check |
| P392 | View-only person: Data, Apps; then given Data at Manage, open a database and a service | Data refuses; then no Change key or Remove; a service says "Ask an Owner" |
| P393 | Remove database; Keep database, then Remove database again | One confirm saying the database itself is not touched; Keep leaves it; Remove lands on Data with "The database is removed from the portal" |

## Moved from the living list (2026-12-21)

From [record](../records/2026-11-22-first-run-and-home.md):

| # | Open | You should see |
|---|---|---|
| P410 | A new portal, signed in as its first Owner: Home | At the top, "What kind of business do you run?" with the kinds of business as chips in one sideways row |
| P411 | Press Shop | Set up for your business with Shop picked, and "Which of these do you use?" with every feature as a chip: Bookings, Quotes and Approvals not selected, Invoices selected |
| P412 | Clear Tasks, press Set up the portal for this | Set up; Tasks is gone from the sidebar, the others as selected; Home no longer asks the question |
| P413 | Users, Invite | "Same access as" with a chip per user; press one: their role is picked and the location reads theirs, with a line saying it is copied |
| P414 | Home, Get started: Switch on backups (Nightly backup off) | System, Settings, with Nightly backup among the switches at the top |
| P415 | Home, Get started: Invite a second person; then Name who gets alerts by email | The Invite page; then System, Settings, scrolled to the Alerts card |
| P1303 | Invoices, Card payments: paste a Stripe test restricted key, Connect Stripe | Test mode, connected; a publishable key is refused with what to paste |
| P1304 | As a customer, Account: an invoice To pay, Pay by card, card 4242 4242 4242 4242 | Back on Account, "being confirmed"; a minute later Paid, and the thank-you email |
| P1305 | Card payments: Disconnect | Pay by card gone from Account; Stripe's Webhooks list no longer has the portal's |
| P1306 | Apps, Calendar: Continue with Google, allow | A company calendar in Google holds your bookings, shifts and days off |
| P1307 | Book something; Calendar card: Sync now | It shows in that Google calendar; cancelled, it goes |
| P1308 | Add a Google event, then book over its time | Refused as busy; Disconnect removes the calendar |
| P1470 | Calendar card after Continue with Google | "Linked to" your Google email, as in Audit |
| P1481 | Calendar card: Google Meet link "When I tick it", Save and sync | Book it shows "Add a Google Meet link"; ticked, the event in Google has a Meet |
| P1482 | Calendar card: untick Tasks, reminders 1 hour, Save and sync | Tasks leave the Google calendar; events remind an hour before |
| P1737 | Approvals: search, Filter by Asked by, then Asked by you | Found; the chip keeps the search; late needed-by in red |
| P1738 | For you: tick two, Approve, confirm | Both approved, each asker emailed; an AI change is left |
| P1739 | A request: Decline in the foot bar, pick Over budget | Declined, reason shown in Activity; Other needs a note |
| P1740 | An AI app's request | What will change lists its fields; Technical details folded |
| P1741 | Ask for a yes: Purchase, amount 1,240.50, a vendor and a link | The request shows Purchase, $1,240.50, the vendor and the link |
| P1742 | As a decider: More info, ask a question; then as the asker, reply | Needs info, then back to Pending; both steps in Activity, each emailed |
| P1743 | A request's page: add a comment | It shows in Activity with your name |
| P1744 | Approvals, Rules: Purchase at or over 1000 answered by one person | Your 1500 purchase waits only for them; others cannot answer it |
| P1752 | Rules, While you are away: a stand-in until next week | The stand-in can answer what the rule gives you |
| P1753 | A quote, More, Ask for approval | Ask dialog opens with the quote's title, amount and link |
| P1754 | Waiting email's link, signed in | Approve asked at once; one press approves |
| P1755 | Owner opens a request a rule gives to someone else | "You may answer in their place"; the step says it |
| P1767 | Approvals, a request | Title with one line under it; a plain Summary card beside Details and Activity; no glowing cards |
| P1768 | Approvals list, a request an AI app asked | Asked by shows the key's name, not a key address |
| P1769 | Approvals tabs | Approvals, Rules, Settings; Ask for approval on the title line; tick a row and the Approve bar shows |
| P1791 | Your waiting request, Change it: change the amount, Save and ask again | A new request with the new amount; the old one Withdrawn |
| P1792 | Any request, Ask again | Ask dialog filled from it; Ask makes a new one |
| P1793 | Receiving, an item on order, More, Ask for approval | Ask dialog as a Purchase with the item and vendor |
| P1885 | Website forms, with answers from the last 30 days | One line above the list: "First reply, last 30 days: half within ... · ...% within an hour · N waiting" |
| P1886 | An unreplied answer; reply by email from its page | "Not replied yet", then "Replied after" a time |
| P1887 | In Mail, reply to someone who filled in a form | Their answer says "Replied after ..."; waiting goes down |
| P2540 | Quote request form, send with a file | File linked; in Files |

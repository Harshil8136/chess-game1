---
title: "Phone tests owed: the flows fixed on 15 November"
status: living
owner: vendor
last_verified: 2026-11-22
sources: [the records of 15 to 22 November in archive/records/ named in each table]
---

# Phone tests owed: the flows fixed on 15 November

> **In plain words.** The phone tests owed on every journey the flow audits of 15 November fixed,
> kept together so they can be run in one sitting. They run the same way as
> [Phone tests owed](phone-tests.md), and a passed or failed line moves to "Passed" or
> "Failed, to fix" with the date.

Owed from 22 November and before: [the archived list](../archive/phone-tests/phone-tests-flows.md).

## Owed

### Permissions anyone can follow, 22 November

From [record](../archive/records/2026-11-22-permissions.md):

| # | Open | You should see |
|---|---|---|
| P369 | Roles, then Create role | Roles Admin, Member, Viewer; Start from offers the same; module levels None, View, Edit, Manage; fresh sign-in a small tag beside its permission |
| P371 | On that page pick Deny on one permission, Save without the box; then tick "Yes, deny what I picked", Save | First "Confirm the deny" with your pick kept; then saved, and that row reads No, denied for them |
| P372 | An old link to someone's Overrides page | It opens their Permissions page |
| P373 | Roles, any role but the Owner | Rank "N of M, the Owner first" with Move up and Move down; Move up says the rank was changed and the role moves up the list |
| P374 | A role, JSON tab; paste an Allow `lists.*` statement, Save | Names like `lists.read`; Copy copies; after Import only Lists' permissions ticked |
| P375 | The same box with `"Effect":"Deny"`; then a user's Permissions, JSON | Refused, text kept; the user's JSON lists each role and own Allow or Deny |

The Apps page's tests (P376-P385, P468-P474, P512-P514, P797-P798, P910-P916, P930-P947) are in [Phone tests owed: the Apps page](phone-tests-apps.md).

### Connected data, the Data pages, 22 November

You need a database to read: an Upstash Redis database (free) with its Read Only token is the
quickest.

From [record](../archive/records/2026-11-22-connected-data-pages.md):

| # | Open | You should see |
|---|---|---|
| P386 | Work, Data | "No database connected yet" with Connect a database; Admin, Features lists Data under Work with its words |
| P387 | Connect a database; paste Upstash's REST URL and Read Only token, Find my database; or only the URL | With both: "Connected. The database answered the first check." and its key groups under Tables; with only the URL: "This is Upstash Redis", the address filled in, the form first, asking for the Read Only token; no key is ever shown back |
| P388 | A key group, All keys; a column chip, Next page, then search part of a key | Sort chips above one card per key; search keeps the sort from page one; First page and Clear the search work |
| P390 | Change key; paste a wrong token, Save and check | "The new key is saved, but the database did not answer", then "The service refused the key" with what to press, the service's own words in small type |
| P391 | Change key with the right token; then Check now twice quickly | "The new key is saved, and the database answered"; the second press answers at once without a new check |
| P392 | View-only person: Data, Apps; then given Data at Manage, open a database and a service | Data refuses; then no Change key or Remove; a service says "Ask an Owner" |
| P393 | Remove database; Keep database, then Remove database again | One confirm saying the database itself is not touched; Keep leaves it; Remove lands on Data with "The database is removed from the portal" |

### First run and Home, 22 November

From [record](../archive/records/2026-11-22-first-run-and-home.md):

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

From [record](../archive/records/2026-12-11-brand-system.md):

| # | Open | You should see |
|---|---|---|
| P1880 | Branding | Logo in use, light and dark |
| P1881 | Logos, a logo, Apply | "Applied"; icon changes in 5 min |
| P1882 | History, Restore | That logo, a new row |
| P1883 | Portals, Reset every portal | A dialog first; Cancel changes nothing |
| P1884 | A client's portal | /branding: Not found |
| P1888 | Branding, as an Owner | Logos, Portals, CDN name the permission needed |
| P1889 | Branding, CDN, GitHub key, Save key | "GitHub key saved"; one deploy Live |
| P1895 | CDN, Upload a concept's files | "added"; Deploying, then Live |
| P1896 | CDN, Rotate | Dialog; "Signing key replaced"; Apply still works |

The tests of 22 November for Email settings, Compose and the role editor (P416-P421) are in
[Phone tests owed: Users and access](phone-tests-users.md).

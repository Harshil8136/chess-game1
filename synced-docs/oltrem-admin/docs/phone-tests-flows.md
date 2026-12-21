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

### Brand system, 11 December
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
| P2540 | Quote request form, send with a file | File linked; in Files |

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

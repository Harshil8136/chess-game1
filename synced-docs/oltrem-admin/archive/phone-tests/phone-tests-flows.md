---
title: "Phone tests owed: the flows fixed on 15 November: owed before 2026-11-19"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-flows.md, which held these lines until 2026-12-03]
---

# Phone tests owed: the flows fixed on 15 November: owed before 2026-11-19

> **In plain words.** The phone tests of changes made before 2026-11-19, moved here from
> [the living list](../../docs/phone-tests-flows.md) on 2026-12-03 to give the documents room. They still run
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

---
title: "Phone tests owed: the Apps page"
status: living
owner: vendor
last_verified: 2026-12-21
sources: [oltrem-docs records/2026-12-02-ai-apps-sign-in.md; oltrem-docs records/2026-11-22-apps-page-and-one-click-connect.md; oltrem-docs records/2026-11-26-analytics-sign-in.md; oltrem-docs records/2026-11-26-relay-linked-by-fleet.md; oltrem-docs records/2026-11-23-apps-logs-connected-look.md; oltrem-docs records/2026-11-24-everyones-links.md; modules/connect/README.md; modules/developer/README.md]
---

# Phone tests owed: the Apps page

> **In plain words.** Phone tests still owed on Admin, Integrations, Apps. A passed or failed
> line moves to [Phone tests owed](phone-tests.md) with the date.

Owed from before 2026-12-03 (chat alert, analytics and AI apps, API keys, the checkup), the 3 December hub and AI rounds A to C, automations of 20 December: [the archived list](https://github.com/Harshil8136/oltrem-docs/blob/main/phone-tests/phone-tests-apps.md).

### AI redesign, 21 and 22 December

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-21-ai-redesign.md):

| # | Open | You should see |
|---|---|---|
| P3093 | Ask AI "take me to Approvals"; on a phone too | The page opens, the chat stays beside it (a strip on a phone) with Back |
| P3094 | As a Member, ask AI to open Invoices | It says which right is missing and shows the request filled in; Send |
| P3095 | As the Owner, open that request | The right, its days, who asked, the chat; Approve gives it |
| P3096 | Back as the Member | “Approved”, with Open page |
| P3097 | Press your phone’s Back with Ask AI open | The panel closes, your text stays |
| P3098 | Ask AI “how are we doing?” | Two sentences, then figures with bars; a press on a bar says its amount |
| P3099 | Ask AI about one customer | A card with their name, facts and Write, Call, Add a task |
| P4650 | AI, Activity: press a chat, a column, then another row | The whole chat beside the list (a sheet on a phone); the column opens its question; Undo works there |
| P4653 | Ask AI in the top bar: press it, ask something, press Stop, close the panel | The logo flies in and back; the logo stands bare, with no ring; a light runs round it and Stop only while AI works |
| P4654 | Ask AI “When a quote is accepted, email my supplier, and remind me after 3 days” | A map of the steps; it asks for the address at its step, then a practice run and “Switch it on” |
| P4661 | Archive a Slack channel an automation writes to and let it run; open its card in the chat | “Failed” with the reason at that step; pick another channel, and it goes on from there |
| P4660 | Then say “wait 5 days instead”; then press its switch | Only that step, the old value struck; the switch turns it off on the Automations page too |
| P3110 | Ask “what can you do” | Questions to tap |
| P3111 | Ask “move <a deal> to Won” | A card |
| P3112 | Ask “give <a customer> 10% off” | The quote's new total, Undo |
| P3113 | Paperclip, add a PDF, ask its total | Its answer |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-automations-do-the-work.md):

| # | Open | You should see |
|---|---|---|
| P4441 | New automation, Make the invoice when a quote is accepted, Switch it on; accept a quote | A draft invoice and a task that links to it |
| P4442 | New automation, Order a low item once it has a yes; let an item run low | A request in Approvals; after the yes, the order in Receiving |
| P4460 | Two automations, each moving a deal when it moves; move one deal | Two runs each, then "Not run: automations keep setting each other off" |
| P4470 | As someone who edits automations but does not switch them on, build one with Ask AI and ask for a yes | In Approvals, its steps in words; after the yes it is on |

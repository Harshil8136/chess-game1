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
| P3092 | Ask AI, press the model’s name | Provider logos only, a search under its key, thinking in the same small window |
| P3093 | Ask AI "take me to Approvals"; on a phone too | The page opens, the chat stays beside it (a strip on a phone) with Back |
| P3094 | As a Member, ask AI to open Invoices | It says which right is missing and shows the request filled in; Send |
| P3095 | As the Owner, open that request | The right, its days, who asked, the chat; Approve gives it |
| P3096 | Back as the Member | “Approved”, with Open page |
| P3097 | Press your phone’s Back with Ask AI open | The panel closes, your text stays |
| P3098 | Ask AI “how are we doing?” | Two sentences, then figures with bars; a press on a bar says its amount |
| P3099 | Ask AI about one customer | A card with their name, facts and Write, Call, Add a task |
| P4010 | AI, Activity: press a chat, a column, then another row | The whole chat beside the list (a sheet on a phone); the column opens its question; Undo works there |
| P4011 | Ask AI: send a question, then press Stop | The logo before “Thinking” moves; a light runs round Stop; the answer ends |
| P4012 | Ask AI: the model name, then Gemini | Helium is first, with Neon, Argon and Carbon |
| P3110 | Ask “what can you do” | Questions to tap |
| P3111 | Ask “move <a deal> to Won” | A card |
| P3112 | Ask “give <a customer> 10% off” | The quote's new total, Undo |
| P3113 | Paperclip, add a PDF, ask its total | Its answer |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-automations-records.md):

| # | Open | You should see |
|---|---|---|
| P3990 | Automations with none made yet; or New automation | Ready-made ones, how often each would have run in 30 days; tap one: its steps |
| P3989 | New automation, as someone who may only look | The steps, no buttons, who to ask |
| P3991 | One with no email, Switch it on | The builder, "Published. The automation is on." |
| P3992 | New automation, Describe it (AI on) | A draft with its trigger and steps |
| P3993 | An automation, Settings | Its own trigger's chips; the rest under More that can start it |
| P3994 | A step's To or Subject, Insert a value | The record's values by name; the map says "Customer's email" |
| P3322 | Integrations, Developer, a webhook | What was sent and what it hears; Send a test |
| P3323 | API keys, Create API key, Access | A line a group with None to Manage |
| P3325 | Integrations, Connected, a service | Its state; its key box if that is the fault |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-automations-do-the-work.md):

| # | Open | You should see |
|---|---|---|
| P4441 | New automation, Make the invoice when a quote is accepted, Switch it on; accept a quote | A draft invoice and a task that links to it |
| P4442 | New automation, Order a low item once it has a yes; let an item run low | A request in Approvals; after the yes, the order in Receiving |
| P4443 | A builder, plus, Work | Ask for a yes, Order it again, Open a deal, Move a deal, Bill a quote |
| P4444 | That automation, Test | "Not done:" on each step, nothing made |
| P4445 | Add a bill, type a supplier you do not have, Continue | The name still there, with Add |
| P4446 | Bookings, a booking that repeats | Its first day, "4 times until" the last |
| P4447 | Chase a supplier who is late on; order two lines at once | One run, "… and 1 more" |

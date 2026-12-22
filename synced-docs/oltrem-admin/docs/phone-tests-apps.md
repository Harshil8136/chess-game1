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
| P3100 | AI, Models | A line a provider; a dot opens its card |
| P3101 | Tap a job’s model, pick another | The row shows it; Ask AI uses it |
| P3102 | AI, Knowledge: Try it “when are you open?” | The answer, and Used on its item |
| P3103 | To answer, open one, Draft it for me, Save | It leaves the list; AI knows it |
| P3104 | Open an item, Tidy the text; then Delete, Undo | The text waits for Save; Undo puts it back |
| P3105 | AI, Settings: tap Tasks, Reads only | It slides over |
| P3106 | Tap another role | Its own columns |

### Integrations as a switchboard, 21 December

| # | Open | You should see |
|---|---|---|
| P2940 | Integrations | Five tabs at most, Settings last, no gear by the bell; Apps is no tab |
| P2941 | Connected, with a service or two | One list by job: Working, then Not set up yet; each row its logos and its last checks as bars. A row opens under itself on a phone, beside the list on a computer; Check now asks every service again |
| P2942 | A service whose last check failed | Its row says "Resend refused its key", its job is open, with who sends for now and New key (Check now when it did not answer); a job with nothing left working is under Needs you |
| P2943 | A job under Not set up yet | What it gives, then its services with Connect; a job whose part is off is not listed |
| P2944 | AI, and Storing files | Cloudflare's mark and "Built in"; a bucket, database or app connected on its own page counts here too |
| P2945 | Browse | Search, job chips with counts in a sideways row, Suggested, sections by job, a "Connected" mark on cards |
| P2946 | Open /connect | You land on Browse; /connect?show=analytics lands on its Analytics chip |
| P2947 | One service | Head with Test now, Replace key and Disconnect (red, asks first); up to four figures, two a row on a phone |

From [record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-22-automations-records.md):

| # | Open | You should see |
|---|---|---|
| P3990 | Automations with none made yet; or New automation | Ready-made ones, how often each would have run in 30 days; tap one: its steps |
| P3989 | New automation, as someone who may only look | The steps, no buttons, who to ask |
| P3991 | One with no email, Switch it on | The builder, "Published. The automation is on." |
| P3992 | New automation, Describe it (AI on) | A draft with its trigger and steps |
| P3993 | An automation, Settings | Its own trigger's chips; the rest under More that can start it |
| P3994 | A step's To or Subject, Insert a value | The record's values by name; the map says "Customer's email" |

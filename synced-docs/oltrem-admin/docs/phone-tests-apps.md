---
title: "Phone tests owed: the Apps page"
status: living
owner: vendor
last_verified: 2026-11-25
sources: [archive/records/2026-12-02-ai-apps-sign-in.md; archive/records/2026-11-22-apps-page-and-one-click-connect.md; archive/records/2026-11-26-analytics-sign-in.md; archive/records/2026-11-26-relay-linked-by-fleet.md; archive/records/2026-11-23-apps-logs-connected-look.md; archive/records/2026-11-24-everyones-links.md; modules/connect/README.md; modules/developer/README.md]
---

# Phone tests owed: the Apps page

> **In plain words.** Phone tests still owed on Admin, Integrations, Apps. A passed or failed
> line moves to [Phone tests owed](phone-tests.md) with the date.

Owed from before 2026-12-03 (chat alert, analytics and AI apps, API keys, the checkup): [the archived list](../archive/phone-tests/phone-tests-apps.md).

### AI features, 21 December

From [record](../archive/records/2026-12-20-ai-features.md):

| # | Open | You should see |
|---|---|---|
| P2520 | An automation, AI helpers, Explain | What the automation does, in plain words |
| P2521 | AI helpers, Describe it: "When a deal is won, email me" | A draft that passes the checks; Use as the draft fills the builder |
| P2522 | An automation with an AI step, Practice run | The step's answer in the run; Practice tag, nothing sent |
| P2523 | A CRM contact, AI, Summarise | A short summary of its history |
| P2524 | A CRM deal, Suggest a next step, Add this task | The task form filled in |
| P2525 | Ask AI panel, the model chip | Quick, writer, thinker; the next answer uses the one picked |
| P2526 | Ask AI panel, History | Your conversations; one opens with its turns |
| P2527 | AI Settings: AI may read records on; ask "How many open deals?" | An answer from your records |
| P2528 | Ask "Add a task to call a customer tomorrow" | A card with route and body; Do it adds it, Audit says via AI |
| P2529 | AI, Models | New or Retiring beside models the daily refresh flagged |

### AI button and pages, 20 December

From [record](../archive/records/2026-12-20-ai-face.md):

| # | Open | You should see |
|---|---|---|
| P2500 | Any page with AI on | A ring button beside the bell (beside Search on a phone) |
| P2501 | Tap it the first time | "Before you start": AI uses system knowledge only; OK |
| P2502 | Ask "How do I add a customer?" | Typing dots, then an answer, its cost, thumbs, and the line "AI can make mistakes" |
| P2503 | On a phone, tap in the box | The panel fills the screen; the box stays above the keyboard |
| P2504 | Sidebar, AI | Tabs Assistant, Usage, Logs, Models, Knowledge, Limits, Settings (last) |
| P2505 | AI, Knowledge: add "Opening hours"; ask about it | The answer uses it and shows it as a source |
| P2506 | AI, Logs | Your question with model, cost and time; Download as CSV only if allowed |
| P2507 | AI off, or a person without Ask AI | No ring button |

### AI foundations, 20 December

From [record](../archive/records/2026-12-20-ai-foundations.md):

| # | Open | You should see |
|---|---|---|
| P2480 | Integrations, Browse | An AI group: Anthropic, OpenAI, Gemini, xAI, Mistral, Groq, DeepSeek, OpenRouter, Workers AI |
| P2481 | Connect one with a wrong key | Its check fails and says so; nothing is saved as connected |
| P2482 | Settings, Parts (Vendor) | AI listed under Settings, off, with the 2-databases note |
| P2483 | Switch AI on, then Settings, search "AI" | The AI switches (data access and personal data off) |

### Automations as an integration hub, 3 December

From [record](../archive/records/2026-12-03-automations-hub.md):

| # | Do | See |
|---|---|---|
| P1298 | Its Webhook URL called from Zapier, then again | Slack gets it once |
| P1299 | Stripe signature check; a Stripe test event | Runs; unsigned refused |
| P1300 | Show data; Replay; New webhook URL | Wraps; a second run; old URL 404 |
| P1423 | Connect Gemini with a second Google account, Allow | Allow says you have a sign-in; list shows Gemini and Gemini 2 |
| P1425 | Key: tick Require approval for every change; its AI app adds a task | Waits under Approvals; Approve adds it |
| P1426 | Ask an AI app to change an invoice, quote or expense, or give a CRM deal to someone else or move it to Won | Each waits under Approvals, even with Read and change; other changes to the deal go through |
| P1427 | Records read 100 a day; ask the AI to list many customers | After about 100 records it says today's records are read |
| P1428 | Block downloads; ask the AI for a CSV export | Refused: this key may not download files |
| P1429 | Email me its activity; the AI changes something | The next day, one email listing its changes |
| P1465 | Connect an AI app again, on the Allow page | A Name box filled in with "Gemini 2"; type Gemini (work), Allow: the list shows that name |
| P1466 | A key's page, Change | One card, Permissions and safeguards, four groups; two columns on a computer |
| P1467 | Ask an AI app for invoice totals or deal amounts | Amounts show as hidden; tick See money figures, Save, ask again: the amounts show |
| P1468 | Tick Also hide in API responses; read customers with the key from a program | Emails and amounts come back hidden, as for AI apps |
| P1469 | Tick Delete with approval; ask the AI to delete a contact | Waits under Approvals; Approve deletes it; the bin never erases |
| P1470 | Tick Run automations; ask the AI to run one | It runs at once; untick it and the run waits for a yes |
| P1487 | Audit log, a row an AI app made, open it | "Came in" names the app and its tool, such as its change tool |
| P1732 | A file's page, Save to Google Drive; pick the Google account | Back on the file: "Saved to Google Drive."; a folder named for the company holds it |
| P1733 | An invoice or a quote, Save to Google Drive, twice in an hour | The PDF is in the same folder; the second goes with no Google sign-in |
| P1734 | A file over 20 MB, Save to Google Drive | "Over 20 MB", nothing sent; a folder or view-only file has no button |
| P1735 | Apps, Analytics, Search Console, Continue with Google | Allow, then pick your website; no key box anywhere |
| P1736 | Reports, Website, Search Console | "Clicks from Google", "Shown in Google", searches; never "Visitors" |
| P1910 | Tasks, Board; Move to on a card; Done | The card moves between columns |
| P1911 | Tasks, Calendar; Next month | Tasks on their due days; a list by day on a phone |
| P1912 | A task: add and tick a step; a weekly task, mark done | Steps count; next one a week on |
| P1915 | Settings, Support mailboxes: add an inbox address; mail it; open the case | A new case with the thread; a reply is its first answer |

### Automations as a flow of steps, 20 December

From [record](../archive/records/2026-12-20-automations-flows-b.md):

| # | Open | You should see |
|---|---|---|
| P2460 | Automations, New, Start blank | The builder: a When card and an Add step |
| P2461 | Add step, Send an email; fill To | The card shows the address; "Saved" after a moment |
| P2462 | Add an If; drag a step into Yes | Two branches; on a phone one at a time with tabs |
| P2463 | Practice run | Steps tick in turn; "Nothing was sent" |
| P2464 | A step, If this step fails, Run other steps | A red "If it fails" frame under it to add steps in |
| P2465 | Publish; then change a step | Live, then Live · draft open; Earlier versions has Restore |
| P2466 | Runs tab | Each run's steps in words; Practice runs tagged |
| P2467 | An automation switched off after failures | A warning band saying why |

### Automations: list views, templates, Needs attention, 20 December

From [record](../archive/records/2026-12-20-automations-flows-c.md):

| # | Open | You should see |
|---|---|---|
| P2470 | Automations | Cards with a row of coloured squares per step, a state and the last run |
| P2471 | View: Table, then Board | The same automations as rows, then in Live, Draft and Paused columns |
| P2472 | Find: type a step's words | Only the automations that hold it |
| P2473 | A card, Copy; then Export | "Copy of …" opens as a draft; a file downloads |
| P2474 | Import the exported file | A new draft with the same steps |
| P2475 | New automation | Kinds in a sideways row, templates, Describe it marked Coming soon |
| P2476 | A template, Use this | The builder with its steps, ready to fill in |
| P2477 | Needs attention (on the list, after a failed run) | The run with Replay; a paused one with Switch on |
| P2478 | Runs tab, Show on map | The run's steps lit on the map; Clear goes back |
| P2479 | Timeline tab | One bar per step, waits as long bars, "A run takes about …" |


---
title: "Phone tests owed: the Apps page"
status: living
owner: vendor
last_verified: 2026-12-21
sources: [archive/records/2026-12-02-ai-apps-sign-in.md; archive/records/2026-11-22-apps-page-and-one-click-connect.md; archive/records/2026-11-26-analytics-sign-in.md; archive/records/2026-11-26-relay-linked-by-fleet.md; archive/records/2026-11-23-apps-logs-connected-look.md; archive/records/2026-11-24-everyones-links.md; modules/connect/README.md; modules/developer/README.md]
---

# Phone tests owed: the Apps page

> **In plain words.** Phone tests still owed on Admin, Integrations, Apps. A passed or failed
> line moves to [Phone tests owed](phone-tests.md) with the date.

Owed from before 2026-12-03 (chat alert, analytics and AI apps, API keys, the checkup), the 3 December hub and AI rounds A to C: [the archived list](../archive/phone-tests/phone-tests-apps.md).

### Real logos and the connect panel, 21 December

From [record](../archive/records/2026-12-21-logos.md):

| # | Open | You should see |
|---|---|---|
| P2710 | API keys, light theme | Claude's orange tile with a white spark; ChatGPT, Perplexity and Copilot black |
| P2711 | The same in the dark theme | Claude unchanged; ChatGPT, Perplexity and Copilot white |
| P2712 | API keys, Connect an app | A panel at the right: apps down its side, the picked one's steps beside them |
| P2713 | On a phone, the same; tap Gemini | The apps in a sideways row; Gemini's steps under it |
| P2714 | A file, Save to Google Drive | The 2026 Drive icon on the button |
| P2715 | Integrations, Browse | SendGrid, Mailjet, Groq, Mistral, DeepSeek, OpenRouter, Amazon S3 and SES in their own logos; S3-compatible and SMTP a plain icon |
| P2716 | Connect Anthropic | One guide link, steps 1 to 4; under the key field "Starts with sk-ant-, looks right" once a right key is in |
| P2717 | Connect it with a wrong key | "Anthropic did not accept the key"; nothing new under Connected |
| P2718 | API keys, Connect an app | Le Chat, Windsurf, n8n, Zapier, Make and Microsoft Copilot in their own logos |
| P2719 | Connect Resend; type a key not starting re_ | "The key starts with re_" under the field; xAI shows its logo on Browse |
| P2720 | Integrations, Browse, light then dark | Gmail, Google Calendar, GitHub, Discord, Supabase, PostHog in full colour; GitHub and Resend white in dark |
| P2721 | Integrations, Connect Anthropic; paste a key, tap Show, then Test the key | No name field; steps Create, Paste, Choose models, Connect; the key shows; lines appear one by one |
| P2722 | With AI on, the same page | Model cards in a row and Monthly limit; after Connect, AI, Models shows the pick |

### AI redesign, 21 December

From [record](../archive/records/2026-12-21-ai-redesign.md):

| # | Open | You should see |
|---|---|---|
| P2794 | AI, Models, a provider with a key | A monthly limit to set; with none it says it cannot answer |
| P2789 | Ask AI: "Email bob@example.com that his quote is ready" | The card shows From, To, Subject and all the words; Send sends it |
| P2791 | Ask AI about a form entry, then to add a task | A card, not done at once: the chat read outside words |
| P2792 | Ask AI, press the model name | Providers sideways, a search, prices, and the model’s own thinking levels |
| P2795 | Ask AI anything about your records | Each step, its right and its time show live, and stay with the answer |
| P2796 | Ask AI: "Is 4111 1111 1111 1111 a card?" | It never saw the number |
| P2797 | AI, Settings, Ask before every change, Save; ask for a task | A card, not done at once |
| P2798 | AI, Settings, hold CRM to Read; ask AI for a CRM note | It says it only reads there; nothing changes |
| P2799 | Open /settings/section/ai | AI’s own Settings page |

### Integrations as a switchboard, 21 December

| # | Open | You should see |
|---|---|---|
| P2940 | Integrations | Five tabs at most, Settings last, no gear by the bell; Apps is no tab |
| P2941 | Connected, with a service or two | A summary (connected, jobs, needs you), one lane for each job that is on, each service a plug with its mark and "Answered N min ago" |
| P2942 | A service whose last check failed | Its plug in attention colour, and a row under Needs you with Check now (Replace if its key is refused or over 90 days old) |
| P2943 | Email on, nothing connected | A lane tinted "Not set up yet" with a dashed slot; with Email off, no Email lane |
| P2944 | Cloudflare R2 or Workers AI connected | Cloudflare's mark and "Built in", never the word free |
| P2945 | Browse | Search, job chips with counts in a sideways row, Suggested, sections by job, a "Connected" mark on cards |
| P2946 | Open /connect | You land on Browse; /connect?show=analytics lands on its Analytics chip |
| P2947 | One service | Head with Test now, Replace key and Disconnect (red, asks first); up to four figures, two a row on a phone |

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
| P2477 | Needs attention (on the list, after a failed run) | The run with Try again; a paused one with Switch on |
| P2478 | Runs tab, Show on map | The run's steps lit on the map; Clear goes back |
| P2479 | Timeline tab | One bar per step, waits as long bars, "A run takes about …" |
| P2550 | Runs tab, a failed run, Try again | A new run; the email of a step that worked is not sent twice |
| P3046 | An automation that is switched off | One "Switched off" band with Switch on; the map's bar says Off, not Draft |
| P3047 | The builder of a short automation | The map is as tall as its steps, not the whole screen |
| P3048 | Automations, Cards | Each card: name, state and trigger on one line, last run beside Copy and Export |
| P3049 | New automation, each kind of work | At least three templates each; a template's card says its trigger in words |
| P3050 | Settings, Who may change it: tick one person, Save | Saved; others who may edit see it view only |
| P3051 | Automations, Board with few automations | Lanes as tall as their cards, no tall empty space |
| P3052 | A Slack webhook | Address shows only its host and last 4 characters; Send a test posts |


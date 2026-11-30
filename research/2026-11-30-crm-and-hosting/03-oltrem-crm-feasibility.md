# Oltrem as a CRM, Salesforce and Jira

[Back to the index](README.md)

**Yes for a CRM, partly for Jira, no for Salesforce as a whole.**

- A HubSpot- or Twenty-level CRM fits Oltrem on Cloudflare's free plan for small businesses (about 1 to 25 staff, tens of thousands of records). Oltrem already has about half of what a CRM needs.
- A Jira-like project tracker fits small teams.
- A full Salesforce does not: it is a platform of 20+ products, and its heaviest parts need more CPU and storage than a free Worker gives.

> [!IMPORTANT]
> Every Oltrem client runs in **its own Cloudflare account**. Free-plan limits are per client, so selling to 100 clients does not shrink anyone's allowance. This is the single biggest reason the plan works.

## 1. What Oltrem already has

Oltrem's kit (main, 28 Nov 2026) has 28 modules. What it lacks is the CRM core: companies and contacts linked together, deals in a pipeline, and one timeline of everything that happened with a customer.

| CRM need | Oltrem today | Gap |
| --- | --- | --- |
| Sign-in, staff, roles, permissions by place | Users, IAM (fully dynamic), sessions, approvals | Record-level sharing ("only my deals") |
| Customer list and customer portal | Customers (sign-in at `/account` with an emailed code) | Companies, linked contacts, custom fields per contact |
| Custom objects and fields with no code | Records ("Lists", 9 field kinds) | Links between lists, board and calendar views, formulas |
| Quotes and invoices | Quotes, Invoices | Product catalogue, discounts, taxes, online payment |
| Tasks and approvals | Tasks, Approvals | Tasks attached to a deal or contact |
| Email sending and inbox | Oltrem Mail (send, templates, lists, inbox, campaigns with consent) | Two-way Gmail and Outlook sync, tracking per contact |
| Web forms to leads | Forms (website forms, inbox) | Answers become leads automatically |
| Automations | Automations (one trigger, one action, schedules) | Multi-step workflows, branches, delays |
| Reports | Analytics (from the audit log, charts) | Pipeline, forecast, win rate, activity |
| Files, audit, backups, alerts | Files, audit log, Backup, Alerts, Jobs | Files attached to records |
| Connect other tools | Connect (app gallery), Data (outside databases), GitHub | Calendar, calling, payments connectors |
| Phone-first screens, updates for every client | core-ui, screens, fleet auto-deploy | None |

## 2. Feature map: a Twenty-level CRM

All 17 feature groups that Twenty and HubSpot's starter tier offer can be built on the free stack. Hours are **estimates** of total effort per feature (code, tests, docs), with Claude writing most of the code.

| # | Feature | Start from | Cloudflare pieces | Outside service | Hours |
| --- | --- | --- | --- | --- | --- |
| 1 | Companies, people, linked records, custom fields | Records + Customers | D1 | None | 120 to 160 |
| 2 | Deals pipeline: stages, value, probability, close date, board | New module | D1 | None | 80 to 120 |
| 3 | Timeline per record: notes, calls, emails, tasks, files | Audit log, Tasks, Files | D1, R2 | None | 80 to 110 |
| 4 | Views: table, board, calendar; filters, saved views, bulk edit | core-ui tables | D1 | None | 120 to 160 |
| 5 | Import and export (CSV, from HubSpot or Twenty), duplicate merge | Data | Queues, R2 | None | 60 to 90 |
| 6 | Record-level access: owner, team, shared with | IAM | D1 | None | 60 to 90 |
| 7 | Two-way email: Gmail and Outlook sync, threads per contact, tracking | Oltrem Mail | Queues, Workflows, R2, cron | Gmail API, Microsoft Graph | 160 to 240 |
| 8 | Calendar sync and a booking page | Bookings | Workflows | Google Calendar, Microsoft Graph | 80 to 120 |
| 9 | Sequences: timed follow-ups that stop on reply | Mail campaigns | Workflows, Queues | Brevo or similar for bulk | 50 to 80 |
| 10 | Multi-step workflows: branches, delays, webhooks, code steps | Automations | Workflows | None | 100 to 150 |
| 11 | Reports and dashboards: pipeline, forecast, win rate | Analytics | D1 summary rows, cron | None | 100 to 140 |
| 12 | Products, price lists, quote to invoice to payment | Quotes, Invoices | D1 | Stripe or Mercado Pago | 60 to 90 |
| 13 | Search across every record | None | D1 full-text search (FTS5) | None | 30 to 50 |
| 14 | Public API, webhooks, API keys | API keys, Developer | Workers | None | 50 to 80 |
| 15 | AI: summaries, reply drafts, lead scoring, AI search | None | Workers AI, Vectorize | Optional Claude API | 40 to 70 |
| 16 | Lead capture: forms become leads, assignment rules | Forms | Workers | None | 30 to 40 |
| 17 | Phone app feel: installable, quick add, notifications | core-ui | Static assets | Web Push (free) | 40 to 60 |
| | **Total** | | | | **1,260 to 1,850** |

### Value against effort

```mermaid
quadrantChart
    title CRM features: value to a small business vs build effort
    x-axis Low effort --> High effort
    y-axis Lower value --> Higher value
    quadrant-1 Big bets
    quadrant-2 Do first
    quadrant-3 Fill-ins
    quadrant-4 Question them
    Companies and people: [0.45, 0.95]
    Deals pipeline: [0.35, 0.92]
    Timeline: [0.32, 0.85]
    Email sync: [0.9, 0.9]
    Calendar sync: [0.55, 0.6]
    Views and filters: [0.45, 0.75]
    Reports: [0.5, 0.7]
    Workflows: [0.55, 0.55]
    Import: [0.25, 0.72]
    Search: [0.12, 0.65]
    Lead capture: [0.1, 0.62]
    AI helpers: [0.22, 0.4]
    Payments: [0.28, 0.45]
    Public API: [0.25, 0.35]
```

Positions are judgement, not measurement. Email sync is the one big bet worth making: it is what makes people actually use a CRM.

> [!WARNING]
> **Email sync is the hardest single feature.** Reading Gmail needs Google's "restricted" permission, which means a [yearly third-party security assessment](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification) for a public app. Google exempts apps used only inside one organisation. Because each Oltrem client has its own accounts, a Google Workspace client can register its own internal sign-in app with no review. Personal gmail.com users would need the review, or forwarding into Oltrem Mail instead.

## 3. Salesforce-like and Jira-like

| Area | Like | In Oltrem? | Hours | Why |
| --- | --- | --- | --- | --- |
| Sales CRM | Salesforce Sales Cloud | Yes | in the CRM total | Section 2 |
| Service desk: cases, SLAs, queues, canned replies, portal, help articles | Service Cloud, Jira Service Management | Yes | 300 to 450 | Builds on Forms inbox, Customers, Mail, Tasks |
| Projects: issues, epics, own statuses, Kanban and Scrum boards, sprints, backlog | Jira Software | Yes, teams up to about 50 | 350 to 500 | Builds on Tasks, Approvals, Automations; live boards via Durable Objects |
| Roadmap timeline, dependencies, time logged | Jira Plans | Simple version | 120 to 180 | Timeline drawn in the browser; time from Timeclock |
| Commits and pull requests on an issue | Jira + GitHub | Yes | 40 to 60 | GitHub module and webhooks |
| Advanced search language | JQL, SOQL | Partly | 60 to 100 | A filter builder and saved filters |
| Low-code app builder | Salesforce Platform | Partly | in Records and Workflows | No-code yes; running clients' own code needs Workers for Platforms (paid) |
| Wiki | Confluence | Later | 200 to 300 | Not a CRM need |
| App marketplace | AppExchange, Atlassian Marketplace | No | n/a | An ecosystem, not a feature |
| CPQ: complex pricing rules and bundles | Salesforce CPQ | No | n/a | Rules engines too heavy for 10 ms of CPU |
| Field service: dispatch, routing, offline app | Salesforce Field Service | No | n/a | Needs route optimisation and a native app |
| Analytics and AI forecasting on millions of rows | Tableau, Einstein | No | n/a | Beyond D1's 500 MB and 10 ms of CPU |
| SOC 2, ISO 27001, HIPAA | Both | Not code | n/a | A business audit; Oltrem's audit log helps |

## 4. Hours and phases

The split assumes Claude writes most code and tests (about 60% of effort, as session time), and people spend about 40%: deciding, reviewing, phone testing, Google and Microsoft setup, client feedback.

| Phase | Features | Total hours | People (~40%) | Claude (~60%) | Sellable result |
| --- | --- | --- | --- | --- | --- |
| 1. CRM core | 1, 2, 3, 4, 6, 13, 16 | 520 to 730 | 210 to 290 | 310 to 440 | Contacts, companies, deals board, timeline, leads from forms |
| 2. Email and calendar | 7, 8, 9 | 290 to 440 | 120 to 180 | 170 to 260 | Every email and meeting on the right contact; sequences |
| 3. Automate and report | 5, 10, 11 | 260 to 380 | 100 to 150 | 160 to 230 | Imports, multi-step workflows, pipeline and forecast reports |
| 4. Money, API, AI, phone | 12, 14, 15, 17 | 190 to 300 | 80 to 120 | 110 to 180 | Quote to paid invoice, public API, AI help, installable app |
| 5. Service desk | Cases, SLAs, articles | 300 to 450 | 120 to 180 | 180 to 270 | A Service Cloud and Zendesk alternative |
| 6. Projects | Boards, sprints, roadmap, code links, filters | 570 to 840 | 230 to 340 | 340 to 500 | A Jira alternative for small teams |
| **CRM (1 to 4)** | | **1,260 to 1,850** | **510 to 740** | **750 to 1,110** | |
| **Everything (1 to 6)** | | **2,130 to 3,140** | **860 to 1,260** | **1,270 to 1,880** | |

### Illustrative timeline

Assumes three people at about 15 hours a week each (45 people-hours a week), plus 50% for client requests, fixes and other Oltrem work. Start date is only an example.

```mermaid
gantt
    title Oltrem CRM, illustrative plan (3 people part-time)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section CRM
    1. CRM core             :p1, 2026-12-07, 10w
    2. Email and calendar   :p2, after p1, 6w
    3. Automate and report  :p3, after p2, 5w
    4. Money, API, AI, phone:p4, after p3, 4w
    section Extras
    5. Service desk         :p5, after p4, 6w
    6. Projects (Jira-like) :p6, after p5, 11w
```

About **5 to 6 months for the CRM** and **7 to 10 months for everything**.

## 5. Risks and the order to build

| Risk | Why it matters | What to do |
| --- | --- | --- |
| Free competitors (HubSpot free CRM, Twenty, EspoCRM) | CRM features alone don't win | Sell "one portal for the whole business, on your own account, set up and run for you" |
| One bug reaches every client | Fleet auto-deploy ships each push everywhere, and a CRM is used all day | A staging client portal that updates a day ahead |
| Oltrem's own budgets | On 28 Nov daily job runs were about 449 of 450; Worker size budget 1,024 KiB; stylesheet 208 KiB | Make room in the job budget and raise the size budgets for CRM modules (Oltrem's own limits, not Cloudflare's) |
| One database per client at 500 MB | Years of email history fill it | Move old email bodies and history to R2 from day one; storage meter in Status |
| More than 50 staff | Zero Trust is free to 50 users, then $7 per user per month | Check whether Oltrem's staff sign-in depends on Access for such clients |
| Email is personal data | Staff mailboxes hold customers' data | Privacy notice and an off switch per person (Mexico's data law; GDPR for EU clients) |

**Order:**

1. The current client goes live on Twenty now.
2. Phase 1, tested with one friendly client beside Twenty.
3. Phase 2: email and calendar.
4. Phases 3 and 4, then offer Twenty clients a move, with data through Twenty's API.
5. Service desk next; Jira-like projects only if paying clients ask.

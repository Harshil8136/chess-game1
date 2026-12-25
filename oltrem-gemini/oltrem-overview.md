# Oltrem: the full technical overview

> One standalone document for discussing Oltrem with an AI assistant or an engineer who has never seen the code. It holds the design, the numbers, what was measured and tested, what has been decided and what is still open.
> Updated 25 December 2026. Counts were made by script from the code of that day; live figures are for the seven days to that day unless another date is given. Where something could not be confirmed it says so.
> This file is public, so it holds no keys, client names, client data, addresses, prices charged to clients or details of open security work.

## Contents

1. [How to use this file](#1-how-to-use-this-file)
2. [What Oltrem is](#2-what-oltrem-is)
3. [Words used here](#3-words-used-here)
4. [The approach: decisions and rules](#4-the-approach-decisions-and-rules)
5. [Tech stack](#5-tech-stack)
6. [Topology: what each client gets](#6-topology-what-each-client-gets)
7. [How a request works](#7-how-a-request-works)
8. [Background work](#8-background-work)
9. [How a module is built](#9-how-a-module-is-built)
10. [All 51 modules](#10-all-51-modules)
11. [The permission system](#11-the-permission-system)
12. [Sign-in and sessions](#12-sign-in-and-sessions)
13. [The data layer](#13-the-data-layer)
14. [Security design](#14-security-design)
15. [AI features and the AI door](#15-ai-features-and-the-ai-door)
16. [Screens and design system](#16-screens-and-design-system)
17. [Testing, releases and the fleet](#17-testing-releases-and-the-fleet)
18. [Size, usage and platform limits](#18-size-usage-and-platform-limits)
19. [Why it is built this way, and where it hurts](#19-why-it-is-built-this-way-and-where-it-hurts)
20. [How tightly it is tied to Cloudflare and SQLite](#20-how-tightly-it-is-tied-to-cloudflare-and-sqlite)
21. [Discussion A: Cloudflare to AWS](#21-discussion-a-cloudflare-to-aws)
22. [Discussion B: D1 to Postgres](#22-discussion-b-d1-to-postgres)
23. [Costs, tenancy and where data is kept](#23-costs-tenancy-and-where-data-is-kept)
24. [When to act: the trigger table](#24-when-to-act-the-trigger-table)
25. [The biggest risk that is not technical](#25-the-biggest-risk-that-is-not-technical)
26. [Discussion C: other core choices](#26-discussion-c-other-core-choices)
27. [What any answer must respect](#27-what-any-answer-must-respect)
28. [Prompts to start with](#28-prompts-to-start-with)
29. [What is decided, what is open, what was ruled out](#29-what-is-decided-what-is-open-what-was-ruled-out)
30. [How sure each claim is](#30-how-sure-each-claim-is)
31. [Sources](#31-sources)

---

## 1. How to use this file

Paste or attach the whole file, then ask one question at a time. A first message that works well:

> Read this whole document. It describes a real system called Oltrem, as it is on 25 December 2026. Do not assume anything it does not say; ask me instead. Treat section 27 as hard constraints and section 29 as the present position, which you may argue against with facts. Separate facts from the document, facts you looked up (with the date and link) and your own opinion. When you recommend a change, give the effort, the risk, the monthly cost at our real size, and what we would lose. Argue the case for staying as we are just as hard as the case for changing.

Sections 21 to 26 hold the choices worth debating: moving to AWS, moving to Postgres, costs and data location, when to act, business risk, and smaller design questions. Section 22 includes results of real tests, not only opinions.

If the assistant can only take part of the file, give it sections 2, 4, 6, 13, 18, 19, 20, 27 and 29, plus the discussion section you care about.

---

## 2. What Oltrem is

Oltrem is a **kit for building a small business's private operations portal**. A typical buyer is a non-technical owner who has a website and pays for five to ten separate online services. Oltrem gives them one place to run the business: customers and deals, quotes and invoices, email, files, tasks, bookings, staff, time off, reports, automations and an AI assistant, with one sign-in and one permission system.

It is not a public website builder and not one big shared SaaS. **Each client gets their own copy**: their own cloud account, their own application, their own databases and files. The party that builds and maintains the kit (called **the Vendor** in the code) ships every portal the same tested version.

What matters about how it is used:

- **It is an internal system.** Staff use it all day. A client's customers rarely sign in; they receive a quote or an invoice by email, and there is an optional account page for them.
- **All data is private to the client.** Nothing is shared between portals, and no client can see that another exists.
- **Phone first.** Owners check it on a phone. Every page has to work at phone width before anything else.
- **English first**, other languages later. Users are in Canada, Mexico and India, so no design may assume one country.
- **The person who owns the product runs no command lines.** Everything that needs doing regularly must be a button in the portal or an automatic job.
- **It is built mostly by AI coding agents** under strict automated checks, with one human owner making the decisions. That shapes the repository: small files, one way to do each thing, and gates that refuse mistakes.

### The repositories

| Repository | What it holds |
|---|---|
| Kit | The product: 13 shared packages, 48 modules, the client template, the deploy and fleet tool, documentation |
| Mail | The email, campaigns and mail modules, packed into the kit |
| CDN | A small Worker and static files that serve logos, colours, the AI model price list and the server agent's downloads to every portal |
| Website | The public marketing site (Astro) |
| Records | Private history: dated records of bigger changes |

All are TypeScript except the server agent, which is written in Go.

---

## 3. Words used here

| Word | Meaning |
|---|---|
| Kit | The shared code every portal runs |
| Portal | One client's running copy |
| Vendor | The party that builds, installs and updates portals |
| Owner | The top person on the client's side |
| Module | One feature area (CRM, Invoices, Files), a self-contained package |
| Add-on | A module compiled into a portal only when that client has it |
| Capability | One permission, named `area.thing.verb` |
| Scope | A place in the company tree: company, site, department or team |
| Principal | Anyone or anything that can act: a person, a service key, the Vendor |
| Tick | The scheduled run every two minutes that starts due jobs |
| Fleet | The tool and pipeline that updates every portal |
| Hook | A public address that needs no staff sign-in, such as a webhook or a website form |
| Worker | A Cloudflare serverless program (V8 isolate, not a container) |
| D1 | Cloudflare's managed SQLite database |
| KV, R2 | Cloudflare's key-value store and its S3-compatible file storage |
| Durable Object | A Cloudflare single-instance object that keeps state and can hold WebSockets |

---

## 4. The approach: decisions and rules

### Core decisions, and what was turned down

| Question | Chosen | Turned down | Main reason |
|---|---|---|---|
| Shared system or a copy per client | **A copy per client** | One multi-tenant system; a mix | Isolation, clean ownership, a leaving client keeps everything, one client's load or mistake cannot touch another |
| Database | **D1 (SQLite) only** | Hosted Postgres; both | No server to run, no connection pooling, no separate bill, sits beside the code |
| Hosting | **Cloudflare, free plan by default, the small paid plan when a client needs it** | Paid from the start; a traditional server | Near-zero idle cost per client, global edge, no operations |
| Number of applications | **One Worker per client** | A Worker per module | Simple deploys, in-process calls between modules, one permission check |
| Screens | **Server-rendered Preact with a little plain browser script** | React single-page app; Astro (the first choice, later replaced by Hono plus Preact) | Small pages, fast on phones, works with strict content security policy |
| Sign-in | **Cloudflare Access in front, the kit's own accounts behind** | Own sign-in only; Access only | No password storage; permissions stay the kit's own |
| Permissions | **Groups plus permission sets at any place, all data** | Fixed tiers in code; sharing per object | Each client shapes it without a code change |
| SQL access | **Hand-written SQL, no ORM** | Drizzle, Prisma, Kysely | Every query is counted and tuned against tight limits; smaller bundle |
| Updates | **Versioned kit, one version for all** | Copying a template per client | Fix once, ship everywhere |
| Pull requests | **Work goes to the main branch after a full local check** | Long-lived branches | Small team; the check is the gate |

### The twelve rules of the kit, shortened

1. Work on the main branch.
2. The full check is green before every push, and no gate is skipped or weakened.
3. Nothing is copied from an earlier platform; designs are taken, code is not.
4. Everything in the kit is written as if public.
5. A credential exists by name only and is registered; reuse before creating.
6. Generated files are never edited by hand.
7. Documentation changes in the same commit, in the one document that owns the fact.
8. One entry file tells every AI agent how to work.
9. One of each resource per client, no growth of variables, no unregistered dependency; settings are data in the database.
10. Real data only, and fail closed: what is unknown is refused.
11. Ask instead of guessing before anything destructive.
12. Phone first, no wasted room.

### Product principles

- Everything must work **without any paid API key**. A paid key can only be an extra.
- A fix is made once **for all portals**, never for one client.
- Nothing sends itself to a customer unless a person set that up.
- The screen shows the real state. Paused, failed or stopped things look so.
- Destructive steps have an undo or a recovery period wherever possible.

---

## 5. Tech stack

### What runs in production

| Layer | Choice (version on 25 Dec 2026) |
|---|---|
| Language | TypeScript 5.9 (type checking also uses the native TypeScript 7 compiler) |
| Runtime | Cloudflare Workers, `nodejs_compat`, compatibility date 2026-10-01 |
| HTTP router | Hono 4.13 |
| Screens | Preact 11, rendered on the server; small vanilla browser scripts |
| Validation | zod 4.6 |
| Class helpers, icons | class-variance-authority, clsx, lucide-preact |
| Database | Cloudflare D1 (SQLite), raw SQL |
| Cache and sessions | Workers KV |
| Files | R2 |
| Queue and durable jobs | Cloudflare Queues, Cloudflare Workflows |
| Live connections | Durable Objects with WebSockets |
| Front door | Cloudflare Access (Zero Trust) |
| AI | Workers AI by default; other providers over plain HTTPS |

There are only **six runtime npm packages** (Hono, Preact, zod, class-variance-authority, clsx, lucide-preact). Everything else, such as money, CSV, calendar files, PDF writing, email parsing and encryption helpers, is the kit's own code on web standards.

### Compiled into browser assets

Tailwind CSS 4.3 with daisyUI 5.7, the Inter and Figtree fonts, xterm.js (server terminal), pdf.js (PDF preview), rrweb's player (recordings), a streaming Markdown renderer and a diff viewer. Heavy ones load only on the page that uses them. The main script is held under 113 KiB and the main stylesheet under 224 KiB by a check.

### Tools

pnpm monorepo, wrangler 4 for deploys, Vitest 4 with Cloudflare's plugin so that tests run inside the real Workers runtime, ESLint with import boundaries, Prettier, changesets for release notes. About 30 development packages, each with a registered reason.

### Core packages

| Package | Job |
|---|---|
| core-http | The request pipeline, identity, errors, read replicas, rate limits, security headers |
| core-module | The module contract, routes, money, dates, search, shared helpers |
| iam (a module) | The permission check and the access data behind it |
| core-config | Settings in layers, branding, menus |
| core-audit | The audit log: write, seal, archive |
| core-outbox | Events stored in the database before they go to the queue |
| core-jobs | The scheduler and the durable flows |
| core-health | Health checks and usage budgets |
| core-crypto, core-errors | Envelope encryption; the error catalogue |
| core-ui and screens | Design tokens, primitives, the frame, every page's layout |
| cli | Setup, migrations, deploys, rollbacks, the fleet |
| relay | The shared sign-in relay |

---

## 6. Topology: what each client gets

```mermaid
flowchart TB
  Staff[Staff on phone or computer] --> Access[Cloudflare Access sign-in]
  Access --> Worker
  Public[Website forms, webhooks, customers] --> Hooks[Public hooks, rate limited]
  AIapps[AI apps and API keys] --> Hooks
  Hooks --> Worker
  Agent[Agent on a Linux server] -->|WebSocket out| DO2

  subgraph Client[One client's own cloud account]
    Worker[One Worker: Hono, modules, screens]
    Worker --> DB[(D1: main database)]
    Worker --> AIDB[(D1: AI database)]
    Worker --> MailDB[(D1: mail database)]
    Worker --> KV[(KV: sessions, settings snapshot)]
    Worker --> R2[(R2: files, raw email, backups)]
    Worker --> Q[Queue and dead-letter queue]
    Q --> Worker
    Worker --> WF[Workflow: long jobs]
    Worker --> DO1[Durable Object: who is replying]
    Worker --> DO2[Durable Object: server link]
    Cron[Cron every 2 minutes] --> Worker
    Mail[Email Routing: inbound mail] --> Worker
  end

  Worker --> Providers[Email, payment, accounting, AI and other services]
  subgraph Vendor[Vendor side, shared]
    Relay[Sign-in relay: stores nothing]
    CDN[Brand CDN: logos, model prices]
    Fleet[Fleet: installs and updates]
  end
  Worker --> Relay
  Worker --> CDN
  Fleet --> Worker
```

| Resource per client | Count | Used for |
|---|---|---|
| Worker | 1 | Everything: pages, API, hooks, queue consumer, cron, inbound mail |
| D1 databases | 3 | Main, AI, mail. AI and mail were moved out so their growth cannot fill the main one |
| KV namespace | 1 | Compiled sessions, one settings snapshot, small caches |
| R2 bucket | 1 | Files, attachments, raw emails, PDFs, encrypted backups, archived rows |
| Queue | 1 plus a dead-letter queue | Email and event delivery, batches of 2, 5 retries |
| Workflow | 1 | Backups, automations, long moves |
| Durable Object classes | 2 | Reply presence in the inbox; the live link to a server's agent |
| Rate-limit bindings | 5 | Public hooks, API keys, AI |
| Analytics Engine dataset | 1 | One data point per request |
| Cron trigger | 1 | The two-minute tick |
| Secrets | 3 required | Access audience, encryption key, operations token |

**Shared by all portals, on the Vendor's side:** a relay that lets a portal use one-click sign-ins (Google, GitHub and others) without each client registering an app. It stores nothing and encrypts each token to a one-time key only the asking portal holds. There is also the brand CDN and the fleet. If the Vendor disappeared, running portals would keep working; new one-click connections and updates would stop.

---

## 7. How a request works

1. Cloudflare Access checks the visitor. Public hooks and the customer account page bypass it by design and have their own checks.
2. The Worker gives the request an id and sets security headers.
3. A changing request must prove it comes from the same origin (CSRF).
4. The verified identity is read from the platform (`ctx.access`), not from a header a client could send.
5. The session hook loads that person's **compiled permission map** from KV, rebuilding it from the database if it is missing or old.
6. The route's declared capability is checked at the right scope. A signed-in route that names no capability stops the portal from starting, so it cannot ship by accident. (A few routes meant for anyone with a verified identity say so explicitly.)
7. The input is validated with zod. The handler runs its SQL.
8. The answer is sent; an audit row is written after it when something changed.
9. Every error has a stable code (`KIT-E-nnnn`), a plain title and a next step.

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as Access
  participant W as Worker
  participant K as KV
  participant D as D1
  B->>A: GET /crm
  A->>W: verified identity
  W->>K: session with permission map
  W->>W: check capability at scope
  W->>W: page calls its own API routes in-process
  W->>D: prepared SQL, nearest replica
  D-->>W: rows
  W-->>B: finished HTML
  W-)D: audit row after the response, if it changed something
```

**Pages use the same API as everyone else.** A screen never touches the database. It calls the module's API routes in-process, so the permission check, the validation and the shape are the same for a person, an API key and an AI app. The Home page makes about 25 such inner calls. Reads started together are gathered into **one database batch**, so a warm Home opening sends 91 statements in 2 trips to the database (measured 24 December). Across the 55 pages counted automatically the middle value is 2 trips and the most is 5. Section 18 has the times.

There are **1,621 routes** in a full portal: 1,558 that need a signed-in person or a key, and 63 public hooks. Changing routes accept an idempotency key; lists carry ETags and rate-limit headers.

**Reads near the user.** Each request opens a D1 session. Reads may be served by a nearby replica; a bookmark cookie makes sure people see their own writes. Writes and hooks go to the primary, in eastern North America on every portal. Replicas are switched on for the main database only, not for mail or AI.

---

## 8. Background work

| Part | How it works |
|---|---|
| Scheduler | One cron trigger every two minutes. One table of jobs with leases. At most three jobs a tick, so a tick stays within its CPU budget. Jobs with nothing to do sleep until something wakes them |
| Outbox | An event (an email, a webhook) is written to the database **in the same batch as the change**, then queued. If the queue fails the row is still there. States: pending, held, sent, done, dead. Retry waits: 1 minute, 5 minutes, 30 minutes, 2 hours, 12 hours |
| Durable flows | Long work (backup, automation runs, moving mail between databases) runs as steps in one Workflow class and survives restarts |
| Health and budgets | The portal measures its own daily use of database rows, KV writes and so on. It warns at 70 percent and pauses optional jobs at 90 percent. It also times how long requests wait for the database, counts refusals, and warns when a run was stopped for CPU |
| Self-care | Once a day the database is checked for records that point at nothing, and an index is added where a heavy read misses one |
| Archiving | Old audit rows, old email bodies and old campaign recipients move from the database to file storage and stay readable |

Emails are never sent twice: a journal row with a lease exists before a message leaves, and an unclear answer from a provider is not retried by another provider.

---

## 9. How a module is built

Every module exports one manifest through `defineModule`:

| Field | Meaning |
|---|---|
| `id`, `version`, `bitPlane` | Name, version, and its fixed slot in the permission bitmaps |
| `capabilities` | Every permission it introduces, with verb, floor and risk |
| `api`, `hooks` | Signed-in routes and public addresses |
| `jobs`, `flows` | Scheduled and durable work |
| `migrations` | Its tables |
| `settings`, `secrets` | Settings stored as data; secrets by name |
| `errors`, `eventTypes`, `health` | Error codes, audit events, checks |
| `home`, `pages` | What it adds to Home and the menu |

Rules for modules:

- A module may import core packages, never another module's inside. What one needs from another is **handed in** by the client template as an option (dependency injection), so either can be absent.
- Each keeps its own SQL and its own tables, named with its prefix.
- It receives the raw database binding. There is no shared data-access layer.
- Each has a README, tests, and a page set that follows the shared grammar.

A portal is composed in one file, the client template's entry, which lists the core modules and the add-ons that client has. Add-ons a client does not have are **not in the bundle**. Editions (Core, Work, Admin, Messages, Developer) are ready-made sets. A client can also have a private module of its own, with reserved numbers for its migrations and permission slot.

---

## 10. All 51 modules

48 live in the kit and 3 (email, campaigns, mail) in the mail repository. "Always on" means there is no switch. "Add-on" means it is compiled in only when the client has it. "Off at first" means a new portal starts without it switched on.

Table counts are each module's own tables; shared kit tables (settings, audit log, jobs, alerts, outbox) are extra. "Location" means a scope in the company tree.

### By area

| Area | Modules |
|---|---|
| Platform | iam, users, alerts, backup, jobs, github (Deployments), providers, developer, connect |
| Customers and sales | crm, customers, quotes, forms, survey, bookings, consent |
| Money | invoices, expenses, plans, moneyahead, jobcosts |
| Goods and work | estimating, workorders, receiving, stock, shipping, manufacturing, fieldjobs, checklists, assets |
| People | tasks, shifts, timeclock, timeoff, staffdocs, announcements, wiki |
| Messages | email, mail, campaigns |
| Insight and control | analytics, goals, approvals, privacy, data, records |
| Smart and technical | ai, automations, server, files |
| Vendor only | clients |

### One by one

"Always on" = no switch. "Add-on" = compiled into a portal only if the portal has it, and switchable. "Off at first" = an add-on that is off on a new portal. "On at first" = an add-on a new portal starts with when no other choice is made.

#### AI (`ai`)

*15 permissions, 11 tables of its own.*

Add-on, on at first.

- The portal's built-in assistant: answers questions, drafts and summarises, fills forms from a picture, and prepares changes to records.
- Providers: Cloudflare Workers AI by default, or the company's own key for Anthropic, OpenAI, Google Gemini, xAI, Mistral, Groq, DeepSeek or OpenRouter. Monthly spending limits apply.
- It can use every tool the asking person has, and past chats reopen whole.
- AI works with the asking person's rights. A change either runs at once with an Undo or waits as a card for approval; after it has read outside (untrusted) text, every change waits.
- Keeps chats, calls, a knowledge library (with full-text search), prompts and a usage meter (`ai_*` tables), in its own D1 database.
- Depends on IAM and the providers module; automations can use it as a step.

#### Alerts (`alerts`)

*3 permissions, no tables of its own.*

Always on. Records a platform problem once per key and emails the people named in settings: critical at once, warnings in one morning digest. It also turns server errors into alerts, and a manager or the raising part resolves them. Its records are in the kit's shared `oltrem_alerts` table. Depends on IAM; sends through the email module.

#### Reports (`analytics`)

*2 permissions, 3 tables of its own.*

Add-on, on at first. Charts of portal activity counted from the audit log, website visitor figures from connected analytics services (visits, pages, goals, campaigns, clicks, heatmaps and recordings, as far as each service offers them), and each module's own report section. An hourly job builds daily and hourly counts (`analytics_*`), kept about 15 months; an optional Monday summary email starts off. Depends on IAM and the audit log.

#### Announcements (`announcements`)

*2 permissions, 2 tables of its own.*

Add-on, on at first. Notices to the people at a location, shown on Home until read; a notice can require "I have read it", with a record of who did and when, and reminders. Tables `announcements_posts`, `announcements_reads`. Depends on IAM and the audit log; email is optional.

#### Approvals (`approvals`)

*2 permissions, 1 table of its own.*

Add-on, on at first. Someone asks for a yes and another person with the right at that location answers; nobody approves their own request while someone else can. Amount-based rules can name the approver, with stand-ins and reminders. Changes an AI app asks for can be held here until a person approves. Table `approvals_requests`. Depends on IAM, the audit log, email (optional); automations can wait on an answer.

#### Equipment (`assets`)

*2 permissions, 2 tables of its own.*

Add-on, on at first. Company equipment (laptops, phones, keys, tools) per location and who holds it since when, with a move history, undo, QR labels and an email asking a departed person to return items. Tables `assets_items`, `assets_moves`. Depends on IAM and the audit log.

#### Automations (`automations`)

*6 permissions, 3 tables of its own.*

Add-on, on at first.

- "When this happens, do that": triggers are audited portal actions, a schedule, or a signed webhook from another app.
- Flows with branches, loops, waits and waiting for an event, built in a visual editor; no code is evaluated.
- Actions: email, alert, task, announcement, chat message, webhook, reading a public web page, record changes offered by modules, and an AI step.
- Drafts, published versions and a run history (`automations`, `automations_versions`, `automations_runs`). A practice run is available.
- AI can draft a flow from a plain request; publishing can be sent to Approvals.
- Runs on a Cloudflare Workflow. Depends on IAM, the audit log, and whichever modules hand in actions; webhook secrets are sealed with the portal's encryption key.

#### Backups (`backup`)

*3 permissions, 1 table of its own.*

Always on.

- A nightly (and on demand) copy of the database, and optionally the files, run as a Cloudflare Workflow.
- The database is exported through Cloudflare, encrypted with the `age` format to a public key and stored in the R2 bucket; the Worker cannot open its own copies.
- Optional second copy to another S3-compatible storage, still encrypted.
- D1 Time Travel (the last seven days) is the first recovery option; these copies cover a lost database or a late discovery.
- Table `backup_runs`. Status shows how old the newest copy is. Depends on IAM.

#### Bookings (`bookings`)

*2 permissions, 3 tables of its own.*

Add-on, on at first. Rooms, vehicles, equipment or a person's time booked by the hour, never double-booked, with repeats and cancellations. A resource can have a public booking page without sign-in (rate limited, optional bot check), with confirmation and reminder emails; bookings can create CRM contacts and tasks, and a connected Google Calendar can block times. Tables `bookings_*`. Depends on IAM.

#### Campaigns (`campaigns`)

*5 permissions, 2 tables of its own.*

Add-on, on at first. Needs email. Code is in the separate Oltrem Mail repository.

- Bulk email to saved lists, with A/B test, results, welcome emails and date-based emails (for example birthdays).
- Only people whose consent record allows marketing are sent to, checked again before each send.
- One-click unsubscribe (RFC 8058), a preference page, a locked footer with business name and address, and a do-not-mail list.
- A job every five minutes sends in chunks within the provider's daily and monthly limits; it pauses on repeated refusals or high bounce or spam rates.
- Large sends wait for an approver.
- Sends through the email module's providers; never through Cloudflare's own sending.
- Tables `campaigns`, `campaigns_recipients` (lists and consent belong to email).

#### Checklists (`checklists`)

*3 permissions, 3 tables of its own.*

Add-on, off at first. Daily lists per location (opening, cleaning, temperatures), ticked with a number or photo as proof; works offline and syncs later. Late lists and out-of-range numbers are emailed; monthly records export to CSV and an inspection PDF. Tables `checklists_*`. Uses IAM and the file bucket.

#### Clients (`clients`)

*2 permissions, no tables of its own.*

Built only into the Vendor's own portal; no client portal can include it. One view of every portal's health, version, problems and usage against normal levels. Figures come from the fleet tool that deploys the portals; it never reads a client's business data.

#### Apps (`connect`)

*4 permissions, 1 table of its own.*

Add-on, on at first.

- One page to connect the portal to apps people already use, with health, test and pause.
- Chat: Slack, Microsoft Teams, Discord, Google Chat.
- Calendar links for Google, Apple, Outlook and others (Google two-way by sign-in).
- Live spreadsheet links and one-click Google Sheets; Google Drive folders.
- Automation services: Zapier, Make, n8n, or any webhook link.
- Website analytics: PostHog, Plausible, Umami, Cloudflare Web Analytics, Google Analytics 4, Search Console, Matomo, Fathom.
- One-click sign-ins go through a relay run by the Vendor; pasted keys or links also work.
- Table `connect_links`. Chat alerts and automations are created as Developer webhooks; data services open the Data pages.

#### Website consent (`consent`)

*3 permissions, 4 tables of its own.*

Add-on, off at first.

- Records what each visitor chose in the privacy box of the company's websites: all, essential only, or parts. A record cannot be changed afterwards and names the version of the box the visitor saw.
- The company can use the box made here or keep its own. Refuse and accept look the same, and every save is a new version.
- A website is connected in four steps. It sends answers from the page, or from its own server with a key.
- Records can be found, printed, saved and exported; exporting is a right of its own, at first the Owner's.
- It is not consent for marketing email, which belongs to the email module.
- Tables `consent_*`. No new binding or job. Can show what a visitor did next from connected analytics.

#### CRM (`crm`)

*12 permissions, 22 tables of its own.*

Add-on, on at first.

- Companies, contacts, deals in pipelines, support cases, projects, products and logged activities and tasks, with custom fields and a recycle bin.
- Separate rights for seeing and editing money, seeing other people's deals, reassigning, permanent deletion and export.
- Website form answers, bookings and purchases from outside services can create contacts, deals, cases and tasks.
- Call and text logging from phone services (Quo, Aircall, Dialpad, CallRail; SMS via providers such as Twilio or Telnyx).
- Imports people from connected services (for example Stripe, Square, Razorpay, WooCommerce, BigCommerce, Resend, Brevo, other CRMs and mail tools; see providers).
- With Mail, kept messages are linked to contacts.
- Can attach files and send follow-up emails.
- Many `crm_*` tables, including a search index. Depends on IAM and the audit log; other modules (receiving, plans, fieldjobs, survey) read it.

#### Customers (`customers`)

*4 permissions, 4 tables of its own.*

Add-on, on at first. People outside the company who sign in at `/account` with an emailed eight-digit code or an OpenID Connect provider (no passwords), separate from staff sign-in. The page shows their forms, shared files, quotes, invoices and cases. Tables `customers_*`. Required by quotes and invoices.

#### Data (`data`)

*7 permissions, no tables of its own.*

Add-on, on at first.

- Reads the client's own external databases from the portal: Supabase, Neon, Turso, Airtable and Upstash Redis. The data stays there.
- Browsing, search, sorting, SQL questions and usage figures.
- Editing is off unless a manager turns it on; rows of Supabase, Neon or Turso can be changed or deleted with undo for 30 days.
- Columns can be hidden or masked; values go as query parameters and requests go only to the connection's host.
- Optional timed health and limit checks.
- No tables of its own; connections are provider records. Depends on IAM, providers and the audit log.

#### Developer (`developer`)

*2 permissions, 2 tables of its own.*

Add-on, on at first.

- Outgoing webhooks for audited changes, signed to the Standard Webhooks scheme, with retries, secret rotation, replay and automatic switch-off after repeated failures.
- Webhook addresses must be public HTTPS; signing secrets are stored encrypted.
- An API reference generated from the running code.
- Tables `developer_webhooks`, `developer_deliveries`. Depends on IAM, the audit log and an encryption-key secret. Connect and automations send through it.

#### Email (`email`)

*12 permissions, 21 tables of its own.*

Part of every portal (switchable, not an optional add-on). Code is in the separate Oltrem Mail repository.

- All portal email: typed templates, a send queue, and failover across several providers, each message sent once (lease per message key).
- Providers include Resend, Brevo, Postmark, SendGrid, Mailgun, Amazon SES, Mailjet, SMTP2GO, Maileroo, Mailtrap, Sender, Zoho, Fastmail, Gmail and any SMTP server.
- Sending domains and sender addresses with SPF/DMARC checks and delivery reports.
- Write and Sent pages with undo, hourly per-person limit, attachments and saved templates.
- Saved lists, sign-up forms, consent and do-not-mail records.
- Recipient addresses in old sent mail are hashed after a set number of months.
- `email_*` tables, optionally in a separate database. Depends on providers and IAM.

#### Estimating (`estimating`)

*3 permissions, 3 tables of its own.*

Add-on, off at first.

- What a job costs and the price to ask, for up to five quantities at once: set-up is counted once, the rest per piece, then profit and a least price.
- The company keeps its own rates for an hour of work, materials (with waste, or sold by the sheet) and outside work. Editing rates is a separate right.
- Makes a draft quote; a work order made from it takes over the steps, times and material.
- Shows planned against real time and material once jobs are finished, and what a material last cost in Receiving.
- Reads the size and cut length of a flat DXF drawing in the browser; the drawing is never sent or stored.
- The customer never sees a cost. Tables `estimating_*`.

#### Expenses (`expenses`)

*3 permissions, 1 table of its own.*

Add-on, on at first. Claims with a receipt photo, approved or declined and then marked paid; no money is moved. Monthly download with receipts; a claim can be billed on to a client's invoice. AI can fill the form from the photo. Table `expenses_claims`. Depends on IAM, the file bucket, optionally email and invoices.

#### Field jobs (`fieldjobs`)

*2 permissions, 7 tables of its own.*

Add-on, off at first. Visits at a customer's address: planned by person and time, done on a phone with steps, parts, photos and a signature, then a draft invoice and a PDF report; repeats, reminders and the customer's equipment records. Tables `fieldjobs_*`. Uses IAM, the file bucket, and optionally email, CRM and invoices.

#### Files (`files`)

*6 permissions, 9 tables of its own.*

Add-on, on at first.

- A drive per location with folders; access comes from roles at that location, not per-file lists.
- Uploads, versions, trash (30 days by default), sharing links that expire, file requests and sharing with customers.
- Retention periods and legal holds on folders or files; room limits.
- Stored in the portal's R2 bucket, or other S3-compatible storage (Amazon S3, Backblaze B2, Wasabi, Supabase Storage and others).
- Tables `files_*`. Depends on IAM and, for external storage, providers.

#### Website forms (`forms`)

*5 permissions, 3 tables of its own.*

Add-on, off at first. No-code forms with a public page that can be framed on a website or posted to, with spam trap, rate limits and optional Cloudflare Turnstile; an inbox to take, note and reply to answers. Answers can feed the CRM. Tables `forms_*`. Depends on IAM; email optional.

#### Deployments (`github`)

*2 permissions, 1 table of its own.*

Add-on, on at first. Shows what version runs in production, release history and release notes, and a Status check when a newer kit exists. No GitHub token in the portal: the deploy process writes each run into the database. A Vendor-only "Release now" action. Table `github_runs`. Depends on IAM.

#### Goals (`goals`)

*2 permissions, 3 tables of its own.*

Add-on, off at first. Needs Reports (analytics). Monthly targets on figures other modules report, with pace and ahead/on track/behind. Tables `goals`, `goals_figures`, `goals_points`.

#### Access (`iam`)

*11 permissions, 20 tables of its own.*

Always on. The permission system: tenants, locations (scopes), roles, groups, grants, capabilities, sessions, invitations, access reviews, access requests and API keys. Each grant is checked against what the granting person could do; grants compile to a small map that routes check. Handles the handover from Vendor to first Owner. Tables `iam_*`. Every other module depends on it; staff sign-in is through Cloudflare Access (audience setting).

#### Invoices (`invoices`)

*3 permissions, 4 tables of its own.*

Add-on, on at first. Needs customers.

- Drafts (blank or from an accepted quote), gapless numbering at send, private PDF links, overdue tracking.
- Payments recorded by hand, or online through Stripe, Square, PayPal, Razorpay, Mercado Pago or Clip; payment pages are verified with the service.
- Failed bank payments and card disputes from Stripe raise alerts.
- Copies to accounting services: Zoho Books, Alegra, Swipe, Invoice Ninja.
- A separate right to see invoices made by others.
- Tables `invoices_*`; PDFs in the file bucket. Uses IAM, audit, email; quotes, CRM, plans, field jobs and job profit connect to it.

#### Job profit (`jobcosts`)

*3 permissions, 2 tables of its own.*

Add-on, off at first. What each project, field job or quote with work orders kept: invoiced before tax, less supplier bills, material, expenses, other costs and hours at each person's hourly cost (a separately protected right). Tables `jobcosts_rates`, `jobcosts_rows`. Reads other modules that are on.

#### Scheduled jobs (`jobs`)

*3 permissions, no tables of its own.*

Always on. A board of every scheduled job: next and last run, failures, run now, pause. Jobs are declared by modules and run by the kit's scheduler (state in the shared `oltrem_jobs` table). Viewing, running and pausing are Vendor rights that can be lent.

#### Mail (`mail`)

*8 permissions, 14 tables of its own.*

Add-on ticked when a portal is set up ("Oltrem Mail"); needs email. Code is in the separate Oltrem Mail repository.

- A sending route through Cloudflare's own `send_email` binding: free plan reaches only verified addresses (staff mail, alerts); paid plan may carry customers' transactional mail; never bulk.
- A team inbox on the business's own domain: Cloudflare Email Routing hands messages to the Worker; rows and a search index go in D1, raw messages in R2.
- Messages are parsed and cleaned on the reader's phone.
- Assign, Done, board, internal notes, replies from the mailbox address, rules and blocking.
- Forwarding aliases and catch-all through Cloudflare or ImprovMX, with a guided move from ImprovMX and back.
- Storage thresholds warn, then refuse new mail; nothing kept is deleted to make room.
- Tables `mail_*`. Depends on email and IAM; feeds CRM and automations.

#### Manufacturing (`manufacturing`)

*No permissions, no tables of its own.*

Add-on, on at first. Extra line details for made-to-order parts on quotes and invoices (process, material, colour, finishing, tolerance, drawing number, lead time). No routes, tables or permissions.

#### Money ahead (`moneyahead`)

*2 permissions, 4 tables of its own.*

Add-on, off at first. An eight-week cash outlook: typed bank balance, recurring payments, what other modules expect in and out, and the first day money runs short. A bank CSV can be matched to records (the file is not kept). "What if" tries run in the browser. Tables `moneyahead_*`.

#### Service plans (`plans`)

*3 permissions, 4 tables of its own.*

Add-on, off at first. Customers on a weekly, monthly or yearly paid plan: a job creates each invoice once and lists due visits. The overview shows the year ahead. Tables `plans_*`. Works with invoices, field jobs and CRM where present.

#### Privacy requests (`privacy`)

*2 permissions, 1 table of its own.*

Add-on, on at first. Logs requests to see, correct, delete or object; computes the due day; searches every module for the person's data; produces a copy only after an identity check is recorded. Deletion is done by hand in each module, not from here. Table `privacy_requests`. Depends on IAM and the audit log.

#### Email services (`providers`)

*3 permissions, 4 tables of its own.*

Part of every portal (switchable). The shared layer for all outside services: each service is a definition (data), each connection a row with its credential encrypted, with probes, failover order and webhooks. Covers email, forwarding, data, analytics, storage, AI, SMS, task boards, people/CRM tools, payments, accounting, parcel tracking, incoming bookings and forms, e-signature and bot check. Tables `providers_*`. Used by email, data, ai, files, connect, invoices, shipping, CRM.

#### Quotes (`quotes`)

*4 permissions, 1 table of its own.*

Add-on, on at first. Needs customers.

- Numbered quotes with lines, validity date and private PDF link.
- The customer accepts or declines on their account page, or staff mark acceptance; optional lines.
- Online signature through SignWell, Dropbox Sign, Documenso, DocuSeal or BoldSign, or on the portal's own line.
- Turns into an invoice, in parts if scheduled.
- Line costs and margins are behind a separate right, as is seeing others' quotes.
- Table `quotes_quotes`. Uses IAM, audit, email, CRM products; shipping needs it.

#### Receiving (`receiving`)

*4 permissions, 4 tables of its own.*

Add-on, on at first. Needs CRM. Supplier orders and goods received (partial deliveries, inspection, packing slip picture), and supplier bills with payments recorded only. Updates stock when Stock is on. Tables `receiving_*`.

#### Lists (`records`)

*6 permissions, 4 tables of its own.*

Add-on, on at first. The company's own no-code lists with typed fields, per location, with search, CSV download and upload. Tables `records_*`. Depends on IAM.

#### Servers (`server`)

*13 permissions, 7 tables of its own.*

Add-on, off at first.

- Manages Linux servers through an agent that calls out over HTTPS (no open port or SSH from the portal).
- Live state, services, containers, logs, web addresses with certificates, scheduled jobs, scripts, accounts, SSH and firewall settings.
- All permissions are granted per person by the Vendor, never by a role; powerful ones need a fresh sign-in.
- Connecting requires accepting server access terms; actions are audited.
- Remote sessions for an AI coding agent on the server are built but switched off in code.
- Tables `server_*`. Depends on IAM, audit and alerts; uses a live connection object in the Worker.

#### Shifts (`shifts`)

*2 permissions, 1 table of its own.*

Add-on, on at first. Weekly schedules per location: draft, publish with emails, open shifts to take, swaps, copy last week; no double-booking. Table `shifts_items`. Uses IAM, audit and email; reads time off and time clock when present.

#### Shipping (`shipping`)

*2 permissions, 1 table of its own.*

Add-on, on at first. Needs quotes. Packing slips and shipments for accepted quotes, partial shipments, lots and conformance certificate PDFs, tracking links. Parcels can be followed through a tracking service (17TRACK, EasyPost, Shippo, Envia, ShipStation, AfterShip). Table `shipping_shipments`. Updates stock when on.

#### Staff documents (`staffdocs`)

*2 permissions, 4 tables of its own.*

Add-on, off at first. Licences, certificates, IDs and contracts per person with expiry reminders, a needs grid, upload-by-link requests and onboarding step lists. Documents are archived, not deleted. Tables `staff_docs`, `staffdocs_*`. Uses IAM, the file bucket, email.

#### Stock (`stock`)

*2 permissions, 2 tables of its own.*

Add-on, off at first. Quantities per location changed only by recorded moves (in, out, count, transfer), reorder points and order suggestions. Tables `stock_items`, `stock_moves`. Receiving and shipping move it.

#### Survey (`survey`)

*2 permissions, 1 table of its own.*

Add-on, off at first. A five-face satisfaction rating by email, answered without sign-in; unhappy answers are flagged for follow-up. Public review links are offered to everyone, whatever they scored. Table `survey_asks`. Uses CRM and email; an automation step can send it.

#### Tasks (`tasks`)

*2 permissions, 2 tables of its own.*

Add-on, on at first. Tasks per location with assignee, due day, steps, repeats, comments, board and calendar views; assignees are emailed. Tables `tasks_items`, `tasks_comments`. Depends on IAM and audit; automations, CRM and others create tasks.

#### Time clock (`timeclock`)

*3 permissions, 3 tables of its own.*

Add-on, on at first. Clock in and out from a phone, breaks, manager corrections with a reason, weekly totals, payroll download, billable hours to a draft invoice. An optional shop tablet, off at first, lets everyone at one place clock in with a code of their own. Tables `timeclock_*`. Uses IAM, audit, and optionally shifts and time off.

#### Time off (`timeoff`)

*2 permissions, 3 tables of its own.*

Add-on, on at first. Leave requests approved or declined per location, holidays, working days and optional yearly vacation allowance; colleagues see who is away, not why. Tables `timeoff_*`. Uses IAM, email and shifts.

#### Users (`users`)

*3 permissions, 4 tables of its own.*

Always on. Directory and profiles, switching accounts off, blocks, ending sessions, sign-in history, saved views and notifications; accounts themselves belong to IAM. Tables `users_*`.

#### Wiki (`wiki`)

*2 permissions, 4 tables of its own.*

Add-on, off at first. How-to and policy pages in a tree, with versions, review dates, required reading with questions at the end, question answering from the pages without AI, and live values from other modules. Tables `wiki_*`. Uses IAM.

#### Work orders (`workorders`)

*3 permissions, 5 tables of its own.*

Add-on, off at first. For companies that make things.

- What is being made, at which step, by when and what it took. An order comes from an accepted quote, one of its lines, an estimate, or an earlier order.
- Steps run in order, each at an area the company names. People start and finish them on a phone or the shop tablet, with good and scrapped pieces.
- Material is taken from Stock in one press, and what is short is shown.
- Workload per area says what is likely late and when a new order could be ready.
- Checks: what must be measured at a step, typed at the bench, with a PDF report for the customer.
- Hours and material go into Job profit. Does not yet keep presses made while offline.
- Tables `workorders_*`. Uses quotes, stock, estimating, time clock and CRM where present.

---

## 11. The permission system

### The model

```mermaid
flowchart LR
  P[Principal: person, key or Vendor] --> B[Binding]
  G[Group] --> B
  P -.member of.-> G
  B --> R[Role: a set of capabilities]
  B --> S[Scope: company, site, department, team]
  R --> C[Capabilities]
  B --> E[Effect: allow or deny, optional end time]
```

| Part | Detail |
|---|---|
| Capability | 225 of them, named `area.thing.verb`. Ten verbs only: read, edit, delete, manage, request, approve, send, export, share, run (a few older names are shorter) |
| Class | 60 read, 69 operate, 96 admin |
| Floor | The lowest rank that may hold it: 181 none, 16 Owner, 28 Vendor |
| Role | A named bundle, editable by the client. Ready ones: Owner, Admin, Member, Viewer |
| Group | A flat list of people. No groups inside groups |
| Scope tree | One tree: company, then sites, departments, teams. At most four levels |
| Binding | Joins a person or group to a role at a scope. Allow or deny. May end on a date, or be "eligible", which the person switches on for 1 to 12 hours when needed |
| Per-person change | One capability can be added to or taken from one person |
| Section switch | A whole module can be off for the portal |

### How the answer is found

A yes or no is worked out in this order. The first rule that applies wins.

1. Unknown capability: no.
2. Unknown scope: no.
3. The Vendor: yes, unless the client set Vendor access to "ask first" or "incidents only" and no window is open.
4. The section is off: no.
5. The Owner, with no deny: yes.
6. Walk from the scope up to the company. Any deny: no.
7. The capability has a Vendor floor and the person is not the Vendor: no, unless it was lent to them by name.
8. Any allow on the way up: yes.
9. Otherwise: no.

### Why it is fast

At sign-in all of a person's bindings are compiled into **bitmaps**, one per scope and module slot, and kept in the KV session. A check is then a bit test in memory with no database query. A policy version number is compared at most every five minutes on ordinary routes, and at once on sensitive ones, so a removed right stops working within minutes at worst.

This is a design worth keeping in any move: it needs only a place to hold a small session blob.

### Rules about giving access

- You can grant only what you hold yourself, only to people below you, and never to yourself.
- The last Owner cannot be removed.
- People can request access. Someone with the right answers.
- Access can be reviewed on a schedule, 90 days by default.
- Invitations are single use and last a week.
- Sensitive permissions can ask for a fresh sign-in; the client chooses how fresh. A client can also demand a second person for Owner changes.
- The client decides how the Vendor gets in: always, with approval, or only during incidents. The Vendor's actions are in the same audit log.
- Lists are filtered by place in SQL, so a person at one site does not see another site's rows.

### Keys and AI apps

An API key belongs to the portal, not a person's password. It is stored only as a hash, holds its own list of capabilities (never Owner rights), can be read-only per section, and can be limited by calls a minute, calls a day, IP addresses, network or country. Keys can be rotated with an overlap. AI apps connect through a standard sign-in flow and get short-lived tokens tied to a key and its limits.

### Every permission

(O) can be held only from Owner rank up. (V) belongs to the Vendor and can be lent to a named person. Kit packages (`core-…`) are listed beside the modules.

| Module | Count | Permissions |
|---|---|---|
| ai | 15 | `ai.actions.run`, `ai.assistant.run`, `ai.billing.manage` (O), `ai.budget.manage` (O), `ai.data.read`, `ai.fleet.manage` (V), `ai.keys.manage` (O), `ai.knowledge.manage`, `ai.logs.export` (O), `ai.logs.read` (O), `ai.models.edit`, `ai.personal.read` (O), `ai.prompts.manage` (O), `ai.settings.manage` (O), `ai.usage.read` |
| alerts | 3 | `alerts.delete`, `system.alerts.edit`, `system.alerts.read` |
| analytics | 2 | `analytics.export`, `reports.read` |
| announcements | 2 | `announcements.edit`, `announcements.read` |
| approvals | 2 | `approvals.request`, `approvals.approve` |
| assets | 2 | `equipment.edit`, `equipment.read` |
| automations | 6 | `automations.edit`, `automations.manage`, `automations.read`, `automations.run`, `automations.runs.read`, `automations.test.run` |
| backup | 3 | `system.backup.read`, `backup.restore.run` (O), `system.backup.run` |
| bookings | 2 | `bookings.edit`, `bookings.manage` |
| campaigns | 5 | `campaigns.approve`, `campaigns.read`, `campaigns.run`, `campaigns.send`, `campaigns.edit` |
| checklists | 3 | `checklists.fill`, `checklists.manage`, `checklists.read` |
| clients | 2 | `clients.costs` (V), `clients.read` (V) |
| connect | 4 | `connect.analytics.manage`, `connect.links.manage`, `integrations.apps.share`, `connect.wall.manage` |
| consent | 3 | `consent.export`, `consent.manage`, `consent.read` |
| core-audit | 5 | `system.audit.delete` (V), `system.audit.edit`, `system.audit.export`, `system.audit.read`, `system.audit.run` |
| core-config | 15 | `brand.key.manage` (V), `brand.kit.manage` (V), `brand.palettes.manage` (V), `look.brand.edit`, `look.brand.read`, `look.default.edit`, `look.lock.manage`, `look.person.edit`, `menu.everyone.edit`, `menu.own.edit`, `menu.lock.manage`, `menu.stars.edit`, `settings.manage`, `settings.features.manage`, `settings.read` |
| core-health | 1 | `system.read` (V) |
| crm | 12 | `crm.bin.delete` (O), `crm.bulk.edit`, `crm.delete`, `crm.edit`, `crm.export`, `crm.import.edit`, `crm.manage`, `crm.money.edit`, `crm.money.read`, `crm.others.read`, `crm.owner.edit`, `crm.read` |
| customers | 4 | `customers.import.edit`, `customers.edit`, `customers.services.manage`, `customers.read` |
| data | 7 | `data.delete` (O), `data.edit`, `data.hidden.read`, `data.insights.read`, `data.manage`, `data.questions.run`, `data.read` |
| developer | 2 | `developer.manage`, `developer.read` |
| email | 12 | `email.lists.export`, `email.lists.read`, `email.lists.edit`, `email.test.send`, `email.read`, `email.senders.edit`, `email.senders.manage`, `email.send`, `email.templates.html.edit`, `email.templates.read`, `email.templates.edit`, `email.html.edit` |
| estimating | 3 | `estimating.edit`, `estimating.rates.edit`, `estimating.read` |
| expenses | 3 | `expenses.request`, `expenses.approve`, `expenses.export` |
| fieldjobs | 2 | `fieldjobs.manage`, `fieldjobs.read` |
| files | 6 | `files.access.manage`, `files.limits.manage`, `files.delete`, `files.read`, `files.share`, `files.edit` |
| forms | 5 | `forms.manage`, `forms.export`, `forms.edit`, `forms.read`, `forms.delete` |
| github | 2 | `developer.deployments.read` (V), `github.release.run` (V) |
| goals | 2 | `goals.manage`, `goals.read` |
| iam | 11 | `access.grants.manage`, `access.groups.manage`, `iam.keys.manage` (O), `access.owners.manage` (O), `access.read`, `iam.reviews.export`, `access.roles.manage`, `access.locations.manage` (O), `iam.sections.manage`, `access.vendor.manage` (O), `vendor.tenants.manage` (V) |
| invoices | 3 | `invoices.edit`, `invoices.others.read`, `invoices.read` |
| jobcosts | 3 | `jobcosts.manage`, `jobcosts.rates`, `jobcosts.read` |
| jobs | 3 | `jobs.manage` (V), `jobs.read` (V), `jobs.run` (V) |
| mail | 8 | `email.inbox.manage`, `email.inbox.read`, `email.inbox.edit`, `mail.labels.manage`, `email.inbox.setup.manage` (O), `mail.notes.edit`, `mail.notes.read`, `email.inbox.setup.read` |
| moneyahead | 2 | `moneyahead.manage`, `moneyahead.read` |
| plans | 3 | `plans.edit`, `plans.manage`, `plans.read` |
| privacy | 2 | `privacy.manage`, `privacy.read` |
| providers | 3 | `integrations.providers.manage` (V), `integrations.manage`, `integrations.read` |
| quotes | 4 | `quotes.costs.edit`, `quotes.edit`, `quotes.others.read`, `quotes.read` |
| receiving | 4 | `receiving.bills.edit`, `receiving.costs.edit`, `receiving.edit`, `receiving.read` |
| records | 6 | `lists.manage`, `records.export`, `records.import.edit`, `lists.read`, `lists.delete`, `lists.edit` |
| server | 13 | `server.admin` (V), `server.apps` (V), `server.claude` (V), `server.data` (V), `server.database` (V), `server.doors` (V), `server.inspect` (V), `server.logs` (V), `server.operate` (V), `server.power` (V), `server.read` (V), `server.root` (V), `server.web` (V) |
| shifts | 2 | `time.shifts.edit`, `time.shifts.read` |
| shipping | 2 | `shipping.edit`, `shipping.read` |
| staffdocs | 2 | `staffdocs.manage`, `staffdocs.read` |
| stock | 2 | `stock.edit`, `stock.read` |
| survey | 2 | `survey.read`, `survey.send` |
| tasks | 2 | `tasks.edit`, `tasks.read` |
| timeclock | 3 | `time.clock.edit`, `timeclock.export`, `time.clock.manage` |
| timeoff | 2 | `time.off.request`, `time.off.approve` |
| users | 3 | `users.export`, `access.users.manage`, `access.users.read` |
| wiki | 2 | `wiki.edit`, `wiki.read` |
| workorders | 3 | `workorders.manage`, `workorders.read`, `workorders.run` |

---

## 12. Sign-in and sessions

| Who | How they sign in |
|---|---|
| Staff | Cloudflare Access: a one-time code by email, Google or GitHub. The kit never stores a password |
| Customers | A separate account page with an eight-digit emailed code or an OpenID Connect provider. Different tables, different cookie, no path to staff pages |
| API keys | A bearer key, checked by hash |
| AI apps | An OAuth-style flow on top of a key |
| Servers | An agent that calls out with its own token; the portal opens no port |
| Webhooks | Each provider's own signature check |

Access gives the kit a verified email. The kit then looks up its own account, roles and status. Being let through the front door is not enough: a person with no active account sees nothing. Sessions list the device, can be ended one by one, and every sign-in, allowed or refused, is recorded.

Leaving Cloudflare means replacing the front door. The kit reads identity through one function (`getIdentity`), so another OpenID Connect provider could sit there, but the one-time code, session handling and brute-force protection that Access provides today would have to come from somewhere.

### The 50-seat limit

| Fact | Detail |
|---|---|
| Free seats | 50 per Cloudflare account. Each client has their own account, so 50 staff per client |
| Person 51 | Is **blocked**, not billed. Seats are bought in advance at US$7 per user a month |
| Price at 51 staff | Probably US$357 a month. The price page does not say whether the first 50 are charged for once a company pays |
| Who takes a seat | Everyone who signs in as staff, until removed. People who left still count. Keys, AI apps and outside customers take none |
| Freeing seats | Cloudflare can free the seats of people inactive for one month to one year. Freeing a seat does **not** block that person, so people who leave must still be removed in the portal |
| In Oltrem today | System status shows seats in use and warns from 35 of 50. Automatic release is not switched on anywhere; it should be a choice in the portal, off at first |

No portal is near the limit.

### A second staff door (designed, not built)

One place in the code reads the signed-in identity, so a second way in is possible. It is a security project, not a saving: today Cloudflare turns strangers away before the portal's code runs. With its own door, every attempt reaches the portal, which then owns rate limits, recovery and two-step sign-in.

The shape that survived checking:

- No passwords. The company's own Google or Microsoft sign-in first, an emailed code as the fallback, a stronger step for Owners, one switch per portal.
- **People are matched by the provider's own ids, never by email.** For Microsoft: the tenant id plus the user's object id. Microsoft says never to use the email claim to decide access, and its claims reference does not list `email_verified`, so refusing people without it would lock out Microsoft 365 companies. The optional `acct` claim tells a member (0) from a guest (1). For Google: the `sub` id, which is never reused, plus the `hd` company domain read from the verified token, not from the request.
- **The first link is made by invitation.** An administrator invites a named person. The link works once, expires, and is bound to the browser that opened it. The person signs in with the provider, the portal shows the administrator which account and company came back, and for high rights the administrator confirms before the ids are stored. After that the email is only a label. The portal's present invitations already work once, last a week and are stored only as a hash.
- A `__Host-` cookie must have the path `/`, so staff and customer cookies reach each other's pages. The separation has to be in the code that reads them, with a test.
- Building it is one to two weeks. Tests, recovery and a security review come on top.

Plan: design it when a client has 35 seats in use, decide by 45.

### Losing the last Owner

What exists: the last active Owner cannot be removed or demoted, and only people with an Owner grant that has no end date count. The client chooses how the Vendor may enter: always, only in a window of 1 to 12 hours that an Owner opens, or only in a declared incident. In the second mode the Vendor may also enter when **no** Owner is active. Every Owner is told when a window opens, and it is all in the audit log.

What does not exist yet, and is open for design:

- An Owner who is still active in the records but cannot sign in, for example after losing a mailbox, does not count as "no Owner active". In the approval mode nobody could then open the window.
- Nothing warns a company that it has only one Owner. The simplest protection is a second Owner.
- There is no printed recovery key and no waiting period.

**A limit to be honest about:** whoever fully controls the client's Cloudflare account can change the program or the database directly. A recovery key with a 24-hour delay inside the portal does not stop that person. It can make a way in **loud**, with a notice to every Owner and a record, but not impossible. The real protection of that account is its own two-step sign-in and who is a member of it.

---

## 13. The data layer

### Shape

| | Main database | AI database | Mail database |
|---|---|---|---|
| Tables | 213 | 11 | 38 |
| Hand-made indexes | 491 (220 partial) | 6 | 43 |
| Triggers | 85 | 4 | 2 |
| Full-text search tables | 3 | 1 | 1 |
| Migration files | 227 | 4 | 31 |

The mail tables also exist in the main database, because a small portal may keep mail there, so the columns overlap. There are about 225 distinct tables, four distinct search indexes and no views.

### Conventions

| Thing | How it is stored |
|---|---|
| Ids | Text, random UUIDs |
| Times | ISO 8601 text in UTC |
| Money | Whole numbers of the currency's smallest unit, never decimals |
| True and false | 0 and 1 |
| Flexible data | JSON in a text column, read with SQLite's JSON functions |
| Owner of a row | A tenant column and usually a scope column, though each portal has one company |
| Search | SQLite FTS5, kept current by triggers |

### How code reaches it

- **No ORM and no query builder.** About 3,500 prepared statements in about 590 files.
- **The only transaction is `batch`**, a list of statements that succeed or fail together (about 365 uses). There is no read, think, then write inside one transaction. Code makes a write safe by putting the condition in the SQL and checking how many rows changed (about 275 places).
- Queries on hot paths name the index they must use (`INDEXED BY`, 195 places), because SQLite's planner chose badly when its statistics were stale or missing.
- Lists are passed as one JSON value and unpacked with `json_each`, to stay under D1's limit of 100 bound values.
- Tests hold the number of queries and rows read by important pages, so a slow change fails the check.

### Migrations

One numbered series for the kit, one for mail and a reserved range for a client's own modules. They only add. Anything that removes a column or table ships in a later release than the code that stops using it, and must be marked. A new portal starts from a squashed baseline.

### Backups and recovery

1. D1 Time Travel: any minute in the last 7 days (30 on the paid plan).
2. A nightly encrypted export to file storage. The portal holds only the public key and cannot read its own backups.
3. An optional second copy to another S3-compatible store.
4. A restore drill in the command-line tool, and a restore point before every release.

---

## 14. Security design

Only the design is described here.

| Area | Approach |
|---|---|
| Routes | Each declares its capability; tests hold the full route list |
| Same origin | Every change is checked; cookies are host-only |
| Browser | Strict content security policy, no inline scripts |
| Secrets | Envelope encryption: one key-encryption key outside the database, a data key per tenant, AES-256-GCM with the row's identity bound in, so a value copied to another row does not open |
| Outside calls | Each provider definition fixes its host; user-given addresses must be public HTTPS |
| Webhooks | Signature checks in, Standard Webhooks signatures out |
| Audit log | Who, what, when and from where for every change; rows are hashed, with an optional daily seal; old rows are archived, not lost |
| Email HTML | Sanitised before it is shown, in a sandboxed frame |
| Public addresses | Rate limits, size limits, optional bot check |
| Privacy | A search across modules for one person's data, with due dates and an identity check |
| Supply chain | Few dependencies, pinned versions, pinned CI actions, a scan for identifiers and secrets |

---

## 15. AI features and the AI door

There are two separate things.

**The built-in assistant** (module `ai`). It answers from the portal's data, drafts text, fills forms from photos and prepares changes. It uses Cloudflare Workers AI by default, or the client's own key for Anthropic, OpenAI, Google Gemini, xAI, Mistral, Groq, DeepSeek or OpenRouter, through one adapter shape.

- It acts **as the person asking**. It can never see or do more than they can.
- A change that can be undone may run at once with an Undo. Anything else waits as a card for a yes.
- Once it has read text from outside, such as an email or a web page, **every** change waits, as protection against instructions hidden in that text.
- Each turn has caps on calls, data size and rows. Spending has a monthly limit.

**The AI door** (MCP, the Model Context Protocol). Outside AI apps such as Claude, ChatGPT or Gemini can use the portal as a tool. They get the same API routes as everyone else, limited by an authorised key. Without a key there is no access. An owner can require that changes from AI apps wait in Approvals.

---

## 16. Screens and design system

- Pages are plain HTML from the server. A small script swaps the changed part of the page on navigation, so it feels like an app without being one.
- Forms work as forms. The script improves them; it is not required for the basics.
- One token file defines colours, spacing, type and radius; Tailwind's defaults are switched off so nothing off-system can be used by accident. The client's brand colour generates the rest of the palette. Light, dim and dark themes.
- One look per job: one dialog, one table, one empty state, one status label. Checks refuse a second version.
- Touch targets of 44 pixels, accessibility aimed at WCAG 2.2 AA.
- Pages are captured at phone and desktop sizes in light and dark and reviewed for faults before larger releases.
- Some parts keep an encrypted copy in the browser to save database reads, wiped at sign-out.

A move of hosting or database does not need to change any of this.

---

## 17. Testing, releases and the fleet

**The check.** One command, `verify`, runs 19 gates: agent files, tokens, identifiers, known risky patterns, duplicates, file size and shape, colours, counters that may only fall, dependencies, documents, format, lint, types, build, resource manifest, bundle size, script tests, package tests and coverage. It takes about 17 minutes, with its parts run side by side. There are about 11,300 test cases in 1,077 files, and most database tests run on real D1 inside the Workers runtime rather than on mocks.

**The release path.**

```mermaid
flowchart LR
  A[Commit on main, verified] --> B[Test portal: every 6 hours]
  B -->|30 minutes without errors| C[Client portals: once a day]
  C --> D[Restore point]
  D --> E[Migrations]
  E --> F[Deploy]
  F --> G{Healthy?}
  G -->|yes| H[Done, recorded in the portal]
  G -->|no| I[Previous version back]
```

- The database is never rolled back automatically, which is why migrations only add.
- A release can be started by hand from a button, which skips the 30-minute wait but never the check. It can be taken back within seven days, in seconds, without changing data.
- Work is joined into about one set of changes a day.
- Each client portal is deployed from the Vendor's build system into **the client's own cloud account**.

**A new client.** The client's cloud account is created, the Vendor is given access, and the fleet creates the databases, storage, queue, secrets, sign-in door and domain, then deploys. The person installing does it from a page, not a terminal.

### How many clients the fleet can carry

Measured: 300 fleet builds from 6 to 24 December used about 580 minutes, 1.9 on average and 5.4 at most. That is roughly 900 minutes a month against 3,000 free. A portal takes 1 to 2 minutes, a run starts nothing new after 12 minutes, so **one run updates about 6 to 12 portals**.

An estimate, with one release a day each, 1.5 minutes per release and today's 900 minutes as the base:

| Client portals | Build minutes a month | Within the 3,000 free | On the paid plan (6,000 included, then US$0.005 a minute) | Fits in the day's scheduled runs |
|---|---|---|---|---|
| 10 | 1,350 | Yes | Yes | Yes |
| 25 | 2,025 | Yes | Yes | At the edge |
| 50 | 3,150 | No | Yes | No |
| 100 | 5,400 | No | Yes | No |
| 200 | 9,900 | No | About US$20 a month extra | No |

The first wall is **time in one queue**, at about 25 to 50 clients, not money. Ways through it, cheapest first: release routine changes weekly and only urgent fixes at once; split the clients into groups that build side by side (the paid plan allows 6); let each portal pull its own update. None of these is built. The full check runs once per set of changes, not once per portal, so it does not grow with clients.

### Opening a new client's cloud account

The client owns the account. What only the client can do: create the login, accept the terms and turn on two-step sign-in; add a card if anything paid or card-gated is used; accept the invitation or approve a key; and change two nameservers if the domain comes along.

The rest is a program's work and most of it exists: the fleet installs a new portal in a listed account with its databases, storage, keys, sign-in door and first Owner. Since 25 November 2026 Cloudflare's command-line tool and AI connector can also turn on Workers Paid, R2 and Zero Trust, once the email address is verified and a card is on file. One user can create at most five extra Free accounts, and Cloudflare's partner route would make the Vendor the owner, so neither replaces a client-owned account.

---

## 18. Size, usage and platform limits

### Code size

| Area | Source lines | Test lines |
|---|---|---|
| Shared packages | 140,000 | 102,000 |
| Modules in the kit | 392,000 | 192,000 |
| Client template | 6,000 | 20,000 |
| Mail modules | 68,000 | 37,000 |
| **Total** | **606,000** | **351,000** |

Lines are TypeScript, comments and blanks included. Browser scripts and styles in the shared packages, much of them generated, are about 53,000 more. The biggest parts are the shared screens (72,000), CRM (50,000), email (33,000), servers (23,000), connections (23,000) and AI (22,000). The deploy and fleet tool is 19,000.

The built program is 14.4 MiB with every add-on (5.2 MiB compressed) and 8.0 MiB with only the core (3.0 MiB compressed). Cloudflare allows 64 MiB uncompressed. It starts in about a third of a second on a shared build machine; Cloudflare's limit is 1 second.

### Real usage today

These portals are **small**. This matters more than anything else when comparing costs.

| Measure | Two light portals | Test portal, in heavy use |
|---|---|---|
| Runs in 30 days, scheduled ones included | 32,000 and 59,000 | 47,000 |
| Main database | 4 to 13 MB | 13 MB |
| Mail and AI databases | 0.5 to 1.5 MB and 0.1 to 0.3 MB | similar |
| Rows written a month (24 December) | 50,000 to 107,000 | higher |
| Rows read a day | far below the limit | about 170,000 on 24 December; up to 860,000 on a heavy development day |
| Emails a month | tens | tens |

**CPU per run**, seven days to 25 December:

| Portal | Runs | Median | 95th percentile | 99th percentile |
|---|---|---|---|---|
| Test portal | 24,200 | 10.0 ms | 63 ms | 99 ms |
| Light portal A | 9,400 | 2.6 ms | 36 ms | 60 ms |
| Light portal B | 10,400 | 2.9 ms | 39 ms | 62 ms |

This is processor time, not the time a person waits. In 30 days, about 138,000 runs, **none was stopped** for using too much.

**Design target per client:** 100,000 contacts and 20,000 companies, a handful to a few dozen staff. No real portal is near that yet, so behaviour at that size comes from tests, not production.

### Measured: trips to the database and distance

Measured on 24 December 2026 with the real program in its test runtime, 2,000 rows in each main table, opened as the Owner on a warm portal. Every trip to the database was then slowed by 60 ms to imitate distance.

| Page | Statements | Trips | No delay | 60 ms per trip |
|---|---|---|---|---|
| Home | 91 | **2** | 72 ms | 196 ms |
| Customer list | 3 | 1 | 12 ms | 77 ms |
| Deals board | 8 | 3 | 20 ms | 213 ms |
| Invoices | 10 | 2 | 32 ms | 170 ms |
| One deal | 26 | 5 | 20 ms | 335 ms |
| One project (the most trips found) | 31 | 6 | 20 ms | 401 ms |

The automatic page counts of 25 December cover 55 pages: the middle value is 2 trips and the most is 5. A first opening after a quiet spell makes a few more.

So distance adds one or two tenths of a second to most pages, **as long as a whole batch travels in one trip**. If the 91 statements went one by one at 60 ms each, Home would take over 5 seconds. Running the Worker beside the database shortens these trips but lengthens the one from the phone.

### Cloudflare limits, read on 24 December 2026

| Limit | Free plan | Paid plan (from US$5 a month per account) |
|---|---|---|
| Worker requests | 100,000 a day | 10 million a month included, then $0.30 per million |
| CPU per request | 10 ms | 30 s by default, up to 5 minutes; 30 million ms a month included |
| Memory | 128 MB | 128 MB |
| Outside calls per request | 50 (6 at once) | higher |
| D1 rows read | 5 million a day | 25 billion a month included |
| D1 rows written | 100,000 a day | 50 million a month included |
| D1 size | 500 MB per database, 5 GB in all, 10 databases | **10 GB per database, a hard ceiling** |
| D1 queries per request | 1,000 | 10,000 |
| D1 values per statement | 100 | 100 |
| Point-in-time recovery | 7 days | 30 days |
| KV | 100,000 reads and 1,000 writes a day | 10 million reads and 1 million writes a month |
| Queues | 10,000 operations a day | 1 million a month included |
| Workflows | 3,000 steps a day | higher |
| R2 | 10 GB, no charge for downloads out | pay per GB, no charge for downloads out |

Two notes:

- **The kit keeps its own line of 50 database queries a request.** Cloudflare's page says 1,000 on the free plan; nobody has tested that live. A batch counts as one query and most pages make about 2, so the line costs little. Only background work is held back by it.
- The slowest runs use several times the free plan's 10 ms of CPU. Cloudflare allows a Worker to go over "infrequently" and says one that does so consistently will be stopped. So this is a risk, not a right. The US$5 plan removes it, after one new deploy.

---

## 19. Why it is built this way, and where it hurts

### What the current design is good at

- An idle client costs close to nothing.
- No servers, patches, connection pools or failovers to look after.
- Complete isolation. One client cannot slow, break or read another.
- A client can leave with their whole account.
- One version for everyone, updated without anyone's help.
- Inbound email, sending, files, queues, sign-in, bot protection and DNS come from one provider with one bill.

### Where it hurts

| Pain | Detail |
|---|---|
| Lock-in | Databases, sign-in, live connections, long jobs, inbound mail and the deploy tool are all Cloudflare-specific |
| D1's ceiling | 10 GB per database and one writer at a time per database. Splitting (AI, mail) already happened once |
| CPU limits | A lot of engineering goes into milliseconds and row counts that a normal server would not notice |
| Raw SQL in one dialect | About 3,500 statements written for SQLite |
| No interactive transactions | Money-like flows need careful conditional SQL |
| Weak reporting tools | Heavy reports compete with daily work in the same database |
| An account per client | Setup needs the client to create an account and give access. See section 17 |
| Sign-in seats | Person 51 at one client is blocked until seats are bought. See section 12 |
| Fleet time | Builds run one at a time, with 3,000 free minutes a month. A portal takes 1 to 2 minutes and a run starts nothing new after 12, so one run updates roughly 6 to 12 portals. More clients need parallel runs or a paid build plan |
| Full check | About 17 minutes per set of changes. It was up to 40 before 25 December |
| Heavy work | Virus scanning, large file conversion, whole-email parsing and browser automation do not fit in a Worker. A shared job server was designed once and put off as extra complexity until a client needs it |
| Small team | One owner and AI agents. Anything that needs a person on call is expensive. See section 25 |

---

## 20. How tightly it is tied to Cloudflare and SQLite

Cloudflare products were counted on 24 December 2026 and the SQL on 25 December, over production code (tests, generated and packed files left out). Counts are of text matches, so treat them as sizes, not exact totals.

### What would move with little change

Hono, Preact, zod, all page markup and styles, permissions, money, dates, CSV, calendar and PDF code, provider definitions, the audit and outbox logic, and Web Crypto. Hono runs on Node and on AWS Lambda through an adapter.

### Cloudflare products in use

| Product | Used for | Files | Behind an interface? | Work to replace |
|---|---|---|---|---|
| D1 | All data | about 590 | **No.** Raw binding handed to every module | Very large (next table) |
| R2 | Files, attachments, backups, archives | 61 | No for the portal's own bucket; an S3 signer already exists for outside storage | Medium |
| Access | Staff sign-in | 7 | Yes, one `getIdentity` function | Medium: needs a new sign-in service |
| Workflows | Backups, automations, moves | 4 | Mostly, a flow definition of the kit's own | Medium |
| Queues | Outbox delivery, bulk email | 7 | Mostly, the outbox | Small |
| Durable Objects | Server link and reply presence over WebSockets | 14 | No | Medium: a stateful socket service |
| KV | Sessions, settings snapshot, caches | 14 | Partly, injected | Small |
| Rate limiting | Public hooks, keys, AI | 8 | Yes | Small, needs a shared counter |
| Analytics Engine | One point per request | 10 | Yes, a small one | Small |
| Workers AI | Default AI models | 5 | Yes, adapters | Small; other providers are plain HTTP |
| Email Routing | Inbound mail and forwarding | 5 | No | Medium: a new inbound mail pipeline |
| Email sending | One of several sending routes | few | Yes, email adapters | Small |
| `waitUntil` | Work after the response | 48 | Partly | Small on a server, awkward on Lambda |
| HTMLRewriter | Cleaning email HTML | 2 | No | Small but security-sensitive |
| Request data (country, network, visitor address) | Audit, limits | 18 | No | Small, depends on what sits in front |
| Cron | The tick | 10 | Yes | Small |
| Cloudflare's own API | Backups, usage budgets, website protection pages, mail routing | about 10 | No | Each needs an equivalent or goes away |

Two points that are easy to miss:

- Some features are **about** Cloudflare: website protection rules, page speed settings, access logs, mail routing. Clients' websites may stay on Cloudflare even if the portal moves, so these might stay as an integration.
- The deploy and fleet tool (19,000 lines) mostly creates and updates Cloudflare resources. It would be largely rewritten.

### SQLite-specific SQL

| Construct | Uses | Postgres equivalent | Kind of work |
|---|---|---|---|
| Numbered parameters `?1` | about 12,250 | `$1` | Mechanical; an adapter can rewrite them |
| `json_each(...)` | 510 | `jsonb_array_elements` or `= ANY($1)` | By pattern, then checked by hand |
| `json_extract`, `->>` with paths | about 540 | `->`, `->>`, `#>>`, jsonb operators | By pattern; result types differ |
| `INDEXED BY` | 195 | None. Remove and rely on the planner | Mechanical, then measure each |
| `COLLATE NOCASE` | 122, and more in migrations | `citext`, an ICU collation, or `lower()` indexes | A decision, then mechanical |
| `LIKE` ignoring case | up to 210 | `ILIKE` plus trigram indexes | By hand, easy to miss |
| `INSERT OR IGNORE` | 60 | `ON CONFLICT DO NOTHING` | Mechanical |
| `ON CONFLICT ... DO UPDATE` | about 135 | The same | Little |
| Date functions | about 103 | `timestamptz` functions | By hand |
| `rowid` for order | about 104 | An identity column | By hand; needs a schema change |
| Full-text search (FTS5) | 4 indexes and their triggers | `tsvector` or `pg_trgm` | Redesign and re-tune |
| Triggers | 85 | PL/pgSQL functions | Rewrite each |
| Changed-row counts | about 275 | The driver's row count | An adapter can map it |
| `batch` | about 365 | `BEGIN ... COMMIT` | An adapter can map it |
| `RETURNING` | 84 | The same | None |
| Loose types | Everywhere | Strict types | Shows up as runtime errors; tests find them |

The hardest part is not syntax. SQLite allows **one writer at a time**, so a whole batch is safe by nature. In Postgres two batches can run together. A conditional update of one row stays safe there, because the second writer waits and checks its condition again. What does not stay safe is a write that depends on **other** rows: "insert if nothing overlaps", "the highest number plus one", or a history row written from a quantity that is about to change. Those need a constraint, a lock or a stricter isolation level. There are about 80 such places; section 22 shows what happened when the patterns were run on a real Postgres.

---

## 21. Discussion A: Cloudflare to AWS

### Say what problem it solves first

"Move to AWS" can mean four different aims, each with a different answer:

| Aim | Does AWS help? | A smaller step that may be enough |
|---|---|---|
| Get past D1's limits | Yes, but so does Postgres with the app left on Cloudflare | Option 2 below |
| Heavy work (scans, conversion, browsers) | Yes | One job service beside the current portal |
| Less lock-in | Partly. Lambda, SQS and Cognito lock in as well; containers and Postgres do not | Put interfaces around data, files and sign-in |
| Satisfy a client that requires AWS | Yes | Offer it as a second, dearer edition |

### Options

| | 1. Stay | 2. Workers plus Postgres | 3. AWS serverless | 4. Containers on AWS | 5. Plain servers |
|---|---|---|---|---|---|
| Compute | Workers | Workers | Lambda | ECS on Fargate | A virtual server with Docker |
| Database | D1 | Postgres through Hyperdrive | Aurora or RDS | RDS or Aurora | Self-hosted Postgres |
| Code change | None | Data layer | Data layer and all platform parts | The same, but a normal Node process | The same as 4 |
| Idle cost per client | Almost none | A share of a database | Low compute, some database | Always-on compute, load balancer, database | One server shared by many |
| Operations | Almost none | Database only | Medium | Medium to high | High |
| Lock-in | High | Medium | High, to AWS | Low to medium | Low |
| Runs elsewhere later | No | Database yes | No | Yes | Yes |

### Service by service

| Today | On AWS | Watch for |
|---|---|---|
| Worker | Lambda with a function URL or API Gateway; or ECS Fargate behind a load balancer | Lambda cold starts for a bundle this size; a function in a private network needs a NAT gateway (about US$33 a month) to reach outside services; Fargate costs money while idle. AWS App Runner is closed to new customers, and AWS points to ECS Express Mode |
| D1 | RDS for PostgreSQL, Aurora serverless, or DynamoDB | DynamoDB would mean a new product: 400 KB an item, 100 items in a transaction, and this app is relational with filters people build themselves |
| Read replicas near users | Aurora replicas, or one region and a cache | One region is probably enough; measure from Mexico and India |
| KV | ElastiCache, DynamoDB with expiry, or a Postgres table | A Postgres table may be enough at this size |
| R2 | S3 | S3 charges for data going out; R2 does not |
| Queues | SQS with a dead-letter queue | Close match; at-least-once as now |
| Workflows | Step Functions, or Lambda durable functions (Node.js 22 and 24) | Durable functions look closer to the current code style. In Montreal since April 2026 |
| Durable Objects with WebSockets | A small always-on service, or API Gateway WebSockets plus a store | The server link needs one owner per connection |
| Cron | EventBridge Scheduler | Easy |
| Access | Cognito, or an outside OpenID provider, or Access kept in front of AWS | Access can protect an app hosted elsewhere through a tunnel, so sign-in need not move at once |
| Email Routing and sending | SES for both | SES receiving is limited to some regions (Montreal is one); new accounts start in a sandbox with a review |
| Workers AI | Bedrock, or only the outside providers | No free default model |
| Rate limiting, WAF, bot check | AWS WAF, a shared counter; Turnstile still works | WAF has a fixed monthly cost |
| Analytics Engine | CloudWatch metrics, or a Postgres table | CloudWatch custom metrics add up |
| Secrets Store | Secrets Manager or Parameter Store with KMS | KMS suits the envelope encryption well |
| CDN and DNS | CloudFront and Route 53, or Cloudflare kept in front | Keeping Cloudflare in front is common |
| Fleet and Workers Builds | CDK or Terraform with CodeBuild or GitHub Actions | One AWS account per client is possible with Organizations, and heavier than what exists now |

### Prices read on 24 December 2026

| Item | Price |
|---|---|
| Lambda requests | $0.20 per million, 1 million a month free |
| Lambda compute, x86 | $0.0000166667 per GB-second, 400,000 GB-seconds a month free |
| Aurora serverless, Standard | $0.12 per capacity-unit hour in the example region, can pause at 0 units; storage $0.10 per GB a month; I/O $0.20 per million |
| Smallest RDS PostgreSQL instance (db.t4g.micro) | about $12 a month in US East, from a third-party price list; storage and backups extra |
| New AWS accounts | Up to $200 of credits, for up to 6 months |

**What that means at the real size.** At 60,000 requests a month Lambda itself would cost about nothing. The bill would be the parts that charge whether used or not: a database instance, a load balancer, a NAT gateway if the network design needs one, WAF, secrets, logs. A database that pauses at zero is cheap but wakes slowly, and the two-minute cron would keep waking it unless the scheduler moved out of the database. The honest comparison is **fixed cost per client times number of clients**, against almost nothing today.

### If a move happened, a sensible order

1. Put interfaces around data, files, sign-in and live connections while still on Cloudflare. This is useful even if nothing moves.
2. Run the whole test suite against a second implementation of those interfaces.
3. Move the database first, with the app left where it is.
4. Move the compute.
5. Move sign-in and inbound mail last, or never.

---

## 22. Discussion B: D1 to Postgres

### When Postgres is clearly better

- One client nears 10 GB, or has many people writing at once.
- Reports need window functions over large tables, materialised views or parallel queries.
- Real transactions with row locks for stock, money and numbering.
- Extensions: vectors for AI search, geography, better text search.
- One database for a client's website and portal.
- Standard tools: any reporting tool can connect.

### When D1 is clearly better

- Dozens of tiny clients that are idle most of the day.
- Nobody wants to look after a database server.
- One database per client is the isolation story.

### Self-hosted, managed or in between

| | Self-hosted Postgres | Managed (RDS, Aurora, Neon, Supabase and so on) | D1 today |
|---|---|---|---|
| Money | Lowest per GB; one server can serve many clients | Fixed or usage-based per database | Close to nothing |
| Patching, major upgrades | You | Mostly the provider | None |
| Failover | You build it (a standby, automatic promotion, tests) | An option you pay for | Built in |
| Backups | You (pgBackRest or WAL-G, off-site, restore tests) | Built in, still test restores | Time Travel plus the kit's own export |
| Who wakes up at night | You | The provider for the server, you for the queries | Nobody so far |
| Blast radius | **One server down means every client on it is down** | One client if separate | One client |
| Location of data | Your choice | The provider's regions | A location hint only |

Self-hosting needs, at the least: a standby in another place, continuous log shipping to separate storage, tested restores, a connection pooler, monitoring of disk and replication lag, security updates, and someone who answers when it fails. For a team this small that is the real price, not the server.

### Reaching Postgres from Workers

**Hyperdrive** is Cloudflare's connection pooler for outside databases. It makes the middle path possible: keep the app, sign-in, files and mail where they are, and move only the data.

| Fact | Value |
|---|---|
| Price | Free plan: 100,000 queries a day. Paid: no query charge |
| Databases configured | 10 per account free, 100 paid |
| Connections to the database | About 20 per configuration free, up to 1,500 paid |
| Longest query | 60 seconds |
| Postgres versions | 9.0 to 18 |
| Private databases | Yes, through a Cloudflare Tunnel or Workers VPC |
| Not supported | `LISTEN` and `NOTIFY`, session-level advisory locks, SQL-level `PREPARE`, changing session state |

Watch the **distance**. A page here sends its reads in a few batches, usually 2 trips. That holds up only if the driver also sends a whole batch in one trip. Two drivers can; see the test below.

### How to separate clients

| Way | Isolation | Cost per client | Upgrades | Notes |
|---|---|---|---|---|
| A server per client | Strongest | Highest | One by one | Closest to today's promise |
| A database per client on a shared server | Strong | Low | One by one | Pooling per database; one server's failure hits all |
| A schema per client | Medium | Lowest | All tables times all clients | 225 tables times 100 clients is 22,500 tables |
| Shared tables with row-level security | Depends on every policy being right | Lowest | Once for everyone | Tenant columns exist, but this changes the product's promise |

The promise "your data is yours alone, in your own account" is part of what is sold. Any shared server changes that sentence.

### Ways to do the change

| Way | What it means | For | Against |
|---|---|---|---|
| A. An adapter that looks like D1 | Keep `prepare`, `bind`, `batch`; translate parameters and simple syntax on the way to Postgres | Least change to 590 files; both can run side by side | JSON, search, dates and collation still need hand work; hides Postgres's strengths |
| B. Rewrite for Postgres only | One dialect, Postgres features everywhere | Clean result | Months of work and no way back; small clients pay for a server they do not need |
| C. A query builder (Drizzle or Kysely) | Typed queries that can produce either dialect | Safer refactors | 3,500 statements to rewrite; bundle size; hand-tuned queries lose control |
| D. Postgres only for some tables | Heavy or analytical data moves, the rest stays | Small and reversible | No joins or transactions across the two |
| E. Stay, and split D1 further | One more database per heavy module | Little change | The 10 GB ceiling stays per database |

### Tested on a real PostgreSQL 16

On 24 December 2026 the risky logic was copied in small form and run on PostgreSQL 16, on one machine, with up to 20 connections writing at once. It was **not** run through Hyperdrive or inside a Worker.

**Bookings, today's logic (check that the slot is free, then insert), 50 rounds each:**

| Setup | Rounds with a double booking |
|---|---|
| No lock, 2 writers | 50 of 50 |
| No lock, 20 writers | 50 of 50, up to 20 bookings for one slot |
| One lock per portal, READ COMMITTED | **0 of 50** |
| The same lock, REPEATABLE READ | **50 of 50**: the lock is there and does nothing |
| No lock, SERIALIZABLE | 0 of 50, but 762 of 1,000 attempts failed and need a retry |

**Bookings, the possible fixes, with real time columns:**

| Setup | Writers | Rounds | Double bookings | Deadlocks |
|---|---|---|---|---|
| Exclusion constraint alone | 2 and 20 | 65 | 0 | 0 here; in an earlier run 1 of 20 rounds |
| Lock the room's row, then check and insert | 20 | 50 | 0 | 0 |
| **Row lock and constraint together** | 2 and 20 | 100 | **0** | **0** |
| Two rooms in one booking, always locked in the same order | 10 | 50 | 0 | 0 |
| Two rooms in one booking, mixed order | 10 | 10 | 0 | **10 of 10** |

So: lock the parent row first, and add the constraint later as a safety net. The constraint needs real time columns (times are text today), must leave out cancelled bookings, cannot see the "away until" rule in another table, and can answer with a deadlock error (`40P01`) as well as "slot taken" (`23P01`).

**The other risky patterns:**

| Pattern | Today's logic on Postgres | What fixes it |
|---|---|---|
| Stock history (one statement writes the history from the current quantity, the next changes the quantity) | History and quantity disagreed in 50 of 50 rounds. **Silent** | One statement that updates and writes the history from `RETURNING`: 50 of 50 right |
| Numbering (highest plus one) | 924 of 1,000 attempts failed with a duplicate error; no duplicate was ever saved. **Loud** | A counter row: 1,000 of 1,000, no gaps |
| "No more than N" | A limit of 5 let in up to 20 | A lock on the parent row |
| Claiming a job with one conditional update | Exactly one winner in 50 of 50 | Nothing needed |
| Updating several rows, such as spending limits | Same order: no trouble. Mixed order: 136 of 160 attempts deadlocked | One fixed order everywhere. D1 never punishes a wrong order, so only a test on purpose would notice |
| `changes()` between statements of a batch | Does not exist in Postgres | One statement with `WITH ... RETURNING` |

**A conditional update of one row is safe as it is.** `UPDATE ... WHERE status = 'draft'` and then checking that one row changed works the same in Postgres: the second writer waits, checks the condition again and changes nothing. Job and email leases work this way.

**How many places to read:** a text search on 24 December found about 14 inserts guarded by "not exists", 27 changes guarded by other rows, 15 count limits, 17 "highest plus one" and 8 uses of `changes()`. That is about 80 places, not thousands. Modules added since may add a few.

**One lock per portal is a sound first bridge.** Take one transaction-level advisory lock as the first statement of every write batch and writes line up as they do in SQLite. It must be its own statement, at READ COMMITTED. Limits: single writes outside a batch must go through the same adapter; two separate requests are not covered (nor are they on D1); a 2-second job makes every writer wait 2 seconds, so bulk work must run in short pieces. Lift it batch by batch, because one batch can carry statements from two modules.

### Drivers: can a whole batch travel in one trip?

Yes. 91 small statements through a proxy that adds 40 ms to each round trip:

| Driver and way of sending | Time | Trips | All or nothing? |
|---|---|---|---|
| `pg` 8.23, default | 3,744 ms | about 91 | Only inside a transaction |
| `pg` 8.23, `pipeline: true` | 45 ms | 1 | No, each statement stands alone |
| `pg` 8.23, pipeline with BEGIN and COMMIT in the same trip | 44 ms | 1 | Yes, **unless BEGIN itself fails**; then the writes behind it are saved anyway |
| `postgres.js` 4.3, `sql.begin` with a list | 128 ms | 3 | Yes |
| `postgres.js` 4.3, **`sql.batch([...])`** | 43 ms | **1** | **Yes** |

`sql.batch` behaves like D1's `batch()`: one trip, results in order, and a failure undoes everything.

**Not known: whether Hyperdrive keeps that.** Its documentation says it pools by transaction and asks for advisory locks "within an explicit transaction"; `sql.batch` sends no BEGIN. The live test, when a move is considered: 91 statements with `pg_backend_pid()` first and last; a failure in the middle, then a clean query on the same pool; the lock first in the batch with 20 writers; Hyperdrive's query cache off, because a write does not clear cached reads. Never set `prepare: false` with `postgres.js`: Cloudflare says queries then "hang or fail intermittently". If `sql.batch` fails there, `sql.begin` costs three trips instead of one. The test needs a temporary Worker and a reachable Postgres, and has not been run.

### Serverless Postgres and the two-minute tick

A Postgres that sleeps when idle, in the client's own account, passes the isolation, cost and small-team tests, with one condition: nothing may wake it. Neon's prices on 24 December: 100 compute-unit hours a month free per project, then US$0.106 per hour and US$0.35 per GB.

| | Compute-unit hours a month | Cost |
|---|---|---|
| Kept awake all month by the tick | 182 | About US$19 |
| Awake 8 hours on 22 working days | 44 | About US$5, or inside the free allowance |

On Aurora serverless the same habit at half a capacity unit is about US$44 a month. So the scheduler's list must leave the main database as part of such a move, and night jobs must be grouped: each wake costs at least five minutes of compute, and one job every five minutes keeps it awake for good. On D1 there is no reason to move the scheduler: it already remembers when the next job is due, and it was about 0.7 percent of the rows read and 4.5 percent of those written.

### Two dialects

**Two dialects forever is a cost of its own.** If small clients stay on D1 and big ones use Postgres, every query is written, tested and tuned twice. The present position: if a move ever starts, everyone moves in time.

### Decisions to make before any code

1. Keep text ids, or change to Postgres `uuid`?
2. Text times, or `timestamptz`?
3. JSON text, or `jsonb`?
4. How is case-insensitive matching done everywhere?
5. Isolation level and locks: READ COMMITTED with one lock per portal is the tested starting point. In what order is it lifted?
6. What replaces the search index and its triggers?
7. Where does the scheduler keep its state, so an idle database can sleep?
8. How is a live portal moved: a short stop, or two-way copying? At 3 to 15 MB, a stop of a few minutes is probably enough.

### A cheap experiment before deciding

Take Bookings, Stock and Invoices, where the risky patterns are. Run their existing tests against Postgres through a D1-shaped adapter that sends each batch in one trip and takes the portal lock, plus tests with two and twenty writers at once. Count how many fail, sort the causes, and time the fixes. That turns a guess about 590 files into a measurement.

The case for moving early is real: it is cheapest while databases are small, and D1 hides ordering mistakes that Postgres would punish. Against it: the slow part of a page is building it, which Postgres would not change; the largest main database is about 13 MB, under 0.2 percent of D1's 10 GB; and the hard part is a short, known list. `FOR UPDATE` does not exist in SQLite, so row locks cannot be added in advance; keeping one fixed order in multi-row updates can.

---

## 23. Costs, tenancy and where data is kept

### Platform cost per light client, at today's real use

| Setup | Fixed cost a month | Notes |
|---|---|---|
| Free plan | US$0 | Right for trials and idle portals |
| **Workers Paid, D1** | **US$5** | The sensible figure to plan with for an active client. Each client has their own account, so it is paid per client |
| Workers Paid, serverless Postgres that sleeps | About US$11.50 | Only if nothing wakes the database at night |
| The same, kept awake by the tick | About US$24.40 | |
| Always-on small Postgres server, per client | From about US$12 to US$13 for the database alone | Plus storage, backups and compute for the app |
| A Canada-only edition on AWS | About US$45 to US$65 | See below |

A price ceiling per client is a business figure and is not in this public file. When comparing, say which options survive at US$5, US$10, US$20 and US$50 a month per light client.

### One cloud account per client, or one shared account with a cell each

| Point | Finding |
|---|---|
| Workers for Platforms | A separate plan at US$25 a month. Not needed at this size: an ordinary paid account allows 500 Workers and 1,000 schedules, so one Worker per client works into the hundreds |
| Databases | Up to 100,000 on a paid account |
| Clients' own domains | A Worker's custom domain must be in the same account. A domain elsewhere needs Cloudflare for SaaS |
| Sign-in | The 50 seats and all usage limits are **shared by every client** in the account |
| Saving | Up to about US$500 a month at 100 active clients |
| What is given up | The client no longer owns the account and cannot leave by removing the Vendor's access. Every client sits behind one login, one bill and one possible suspension |

Position: one account per client stays the rule. A shared account is an option for small clients who do not care about ownership, looked at only when onboarding becomes the problem. **Clients are never put in shared tables.**

### Where data is kept

- D1, KV, R2, Queues and Workflows can be held to the European Union, the United States or FedRAMP. **None offers Canada**; "North America" is a preference, not a promise. A place is chosen when a database is made and never changes after.
- Cloudflare's Enterprise add-on can process traffic in Canada, but its logs can only be held in the US or the EU.
- New databases are now made beside the portal's main one, and the kit can move a main or an AI database to another region by copying it, comparing it and switching. All databases in use are in eastern North America since 25 December.
- Why it matters: with the AI database near, the AI page opened in 166 ms at the median. With it on another continent it took 272 to 335 ms (a small number of visits).

### A Canada-only edition, if a signed client pays for it

It would have to leave Cloudflare for data. What was checked: Amazon's email service can send and receive in Montreal; Lambda durable functions have been there since April 2026; Neon has no Canadian region; Supabase does, at US$25 a month.

The line usually missed is the network. A function that reaches a private database loses its way to the internet, and Oltrem calls many outside services. A NAT gateway is about US$33 a month before traffic, more than the smallest database (about US$13). The ways around it are a database with a public address (not acceptable here), one small server beside the database that somebody must patch, or a managed provider.

A sensible order, so that each piece is useful even if the client never signs:

1. The second staff sign-in door. Also solves the 50-seat limit.
2. Interfaces around the data, file and live-connection parts. Also lowers lock-in and helps tests.
3. The Postgres adapter, starting with Bookings, Stock and Invoices.
4. The AWS runtime.
5. A release path for AWS.

Steps 4 and 5 only make sense for a client who has signed. The legal side has not been checked by a lawyer.

---

## 24. When to act: the trigger table

The position is to **stay on Cloudflare and D1 and to move only when a named trigger is met**. The numbers are proposals to argue with.

| Trigger | Then |
|---|---|
| Any D1 database is projected to reach 8 GB within 18 months, after archiving | Split a module into its own database. Consider Postgres for that client only if that is not enough |
| Database calls timed by the portal pass 150 ms at the 95th percentile, or over 0.1 percent are refused as overloaded, for 7 days | Find the slow statements first, then split, then Postgres for that client |
| A run is stopped for CPU, or a client depends on the portal every day | Move that client to the US$5 plan |
| 35 sign-in seats in use at a client | Free unused seats, design the second door, decide by 45 |
| Onboarding takes over 2 hours a client, or upkeep over 5 hours a week | Automate account setup first, then look at a shared account |
| About 25 client portals | Weekly routine releases, then parallel groups |
| A serious prospect needs data in one country | EU or US: a D1 database fixed there. Canada or elsewhere: a separate edition, priced before it is promised |
| A signed client requires AWS | A separate edition, priced for it |
| Reports stay slow with daily counts | A read copy for reports, not a move |
| A client asks for heavy work such as virus scanning | One small service that keeps nothing on disk, takes one file at a time through a short-lived link, and is disclosed to clients |
| None of these | Stay |

**How the portal knows.** Cloudflare's own D1 time figure covers only the running of the SQL (0.5 to 1.4 ms at the 95th percentile here). It leaves out waiting, and requests refused for overload are not recorded. So the portal now times its own database calls from asking to answer and counts refusals, and shows both on System status.

---

## 25. The biggest risk that is not technical

The breadth of the product against one person. There are 51 modules, over 50 provider adapters and one owner who sells, installs, supports and decides. Each extra module and connection can break, change its interface or raise a support question.

| Fact | Detail |
|---|---|
| Portals | Single digits today, the test portal included. No target number for 12 months has been set. Think in three cases: 5 to 10, 25 and 100 |
| Outside services | Most adapters are tested against stand-ins, not used live. In live use are a few: two email providers, AI providers, analytics, an outside database and mail forwarding |
| Demand | No record of a client asking for AWS, Postgres, a named country or heavy jobs. The question is which doors to keep open, not which fire to put out |
| People limits | Setting up accounts, supporting people and handling a failed update probably bind before 50 clients, whatever the technology |

What already helps: add-ons are compiled in only when a client has them and most new ones start switched off; every client runs the same version; a full check takes about 17 minutes; an urgent fix can go out at once by a button that skips the waiting time but never the check; a release can be taken back within 7 days in seconds, without touching data.

Safeguards worth discussing, none built:

1. Sell and support a small core set first; everything else only on request.
2. One or two proven providers per category; mark the others "on request" until used live.
3. A warning when a company has only one Owner.
4. Count support time per client and module, so the next cut or build is chosen by numbers.

---

## 26. Discussion C: other core choices

Each has the current state, the alternative and the question worth asking.

| Topic | Today | Alternative | The real question |
|---|---|---|---|
| **Tenancy** | A copy and an account per client | One shared application for small clients, separate copies for large ones | At how many clients does the fleet cost more effort than shared tenancy costs in risk? |
| **Data layer** | Raw SQL in each module | A thin repository interface per module; or an ORM | Can an interface be added module by module without slowing hot queries? |
| **One Worker** | Everything in one program, 14.4 MiB (5.2 compressed) | Split mail, AI or jobs into their own service | Is there a measured problem, at under a quarter of the allowed size? |
| **Heavy jobs** | Not supported | One small container service that takes jobs from a queue and stores nothing | Is one shared service acceptable for private data, or one per client? |
| **Events** | An outbox in the database, a queue, a dead-letter queue | An event bus such as EventBridge, NATS or Kafka | Is there any consumer outside the portal yet? |
| **Scheduler** | Own table, a two-minute tick | A platform scheduler per job | Would exact times or many more jobs be needed? |
| **Sign-in** | Access plus own accounts | Own passkeys, or a service such as Auth0, WorkOS or Keycloak | Section 12 has the design for over 50 staff. What would an outside service add for its price? |
| **Permissions** | Own engine, compiled bitmaps | OpenFGA, Cedar or OPA | Would an outside engine give anything the client can see? |
| **Screens** | Server-rendered Preact and a little script | React single-page app; a native mobile app | Which tasks, if any, feel slow or need to work offline? |
| **Search** | SQLite FTS5 | Postgres search, Typesense, Meilisearch, OpenSearch | At what row count does the current search feel slow? |
| **Reports** | Queries on live tables plus daily counts | A read copy, ClickHouse, DuckDB on files | Which report is too slow or impossible today? |
| **AI knowledge** | Full-text search over documents | Vector search (pgvector, Vectorize) | Does keyword search give wrong answers often enough? |
| **Files** | R2, or an outside S3 store | S3 or self-hosted storage | Who pays for downloads? |
| **Backups** | Time Travel, encrypted exports | Provider snapshots, a second cloud | How long may a client be down, and how much may be lost? |
| **Observability** | Own health page, audit log, Analytics Engine | OpenTelemetry to Grafana, Sentry or Datadog | Who reads it, and what may leave the client's account? |
| **Releases** | A fleet pushing to each account | Each portal pulls its own update; blue-green deploys | What does 100 clients do to build time? |
| **Testing** | A full 17 minute check | Only the tests a change can affect, more machines | What would be missed? |
| **Languages** | TypeScript, and Go for the agent | Go or Rust for the server side | Is anything actually limited by the language? |
| **Data location** | Databases beside the main one in eastern North America, movable | Fixed regions per client | Does any client have a legal need? See section 23 |
| **Disaster** | Relies on one cloud provider | A second provider kept warm | What would a client pay for that? |

---

## 27. What any answer must respect

1. **Isolation.** One client's data never mixes with another's, and the client owns it.
2. **Small fixed cost.** A light client must stay very cheap to run, and an idle one almost free.
3. **No paid service may be required** for the core to work.
4. **No command line for the owner or for clients.** Setup and updates are a button or automatic.
5. **One version for everyone.** No client-specific forks.
6. **A very small team.** Nothing that needs a person on call around the clock.
7. **No long outage** when a live portal changes hosting or database, and a way back.
8. **Permissions, the audit log and undo keep working exactly as described.**
9. **Phone speed is not allowed to get worse** for people in Canada, Mexico or India.
10. **Emails are never sent twice**, and nothing is sent to a customer that a person did not set up.
11. **AI can never do more than the person or key behind it.**
12. **Fail closed.** If something cannot be checked, it is refused.

---

## 28. Prompts to start with

**Cloudflare to AWS**

- "Using sections 18, 20, 21 and 23, work out the monthly cost for 1, 10, 50 and 200 light clients for options 1 to 5. Show the fixed and the usage part separately, with links and dates for each price."
- "Which parts of Oltrem gain most from AWS, and which get worse? Rank them."
- "Argue against moving to AWS as strongly as you can. Then argue for it. Then say which case is stronger and what fact would change your mind."
- "Design option 4 so that one client's portal is still fully separate from the others. What does the fleet look like?"

**D1 to self-hosted Postgres**

- "Compare a database per client on one self-hosted Postgres with a small managed database per client, for 10 and for 100 clients. Include backups, failover, upgrades and the hours a month a person would spend."
- "Review the list of SQLite constructs in section 20. For each, give the exact Postgres rewrite, whether a tool can do it, and the bug most likely to slip through."
- "Section 22 lists the concurrency patterns that broke on Postgres. Which pattern is missing from that list, and what test with two writers would prove it?"
- "Plan the three-module experiment in section 22: steps, what to measure, and the result that should stop the project."
- "Is Workers plus Hyperdrive plus Postgres a good final state, or only a step on the way?"

**Business and sign-in**

- "Section 25 says breadth is the biggest risk. Which modules and providers would you put in a small core set for the first ten clients, and what would you stop building?"
- "Design the smallest safe way back in for a last Owner who has lost their mailbox. Say who could abuse it and how everyone would notice."
- "Attack the trigger table in section 24. Which trigger is missing and which number is wrong?"
- "At what number of clients does one cloud account per client stop being worth it, and what exactly would be given up?"

**Wider**

- "What will hurt first at 20, 100 and 500 clients?"
- "Which three interfaces, added now, would keep the most doors open for the least work?"
- "What in this design is unusual enough that a new engineer would struggle, and what would you simplify?"
- "Which of the decisions in section 4 would you reverse if you started today, and which would you defend?"

---

## 29. What is decided, what is open, what was ruled out

### Decided for now

- Stay on Cloudflare and D1. Postgres is a prepared way out, not a plan with a date.
- Plan with US$5 a month per active client. The free plan stays for trials and idle portals.
- One cloud account per client, one version for all, no shared tables.
- If Postgres ever comes, everyone moves in time. Two SQL dialects are not supported for good.
- The scheduler stays in D1.
- `INDEXED BY` hints stay. They keep D1 from reading whole tables.

### Ruled out, unless a new fact appears

| Idea | Why not |
|---|---|
| DynamoDB | 400 KB an item, 100 items in a transaction, and an app with about 225 related tables, about 3,500 SQL statements and filters people build themselves. It would be a new product |
| Rewriting the server side in Rust or Go | Time goes to waiting for the database and the network, not to the language |
| One server for all clients | Breaks isolation and puts patching and night outages on one person |
| All clients in shared tables | Breaks the promise that is sold |

### Built since the first questions about scale were raised (all live on 25 December)

- New databases are made beside the main one, and a database can be moved to another region.
- System status shows how long requests wait for the database, refusals, and sign-in seats in use.
- An alert says when a request was stopped for CPU. A typical request over the limit warns, and fails once Cloudflare stops one.
- Each day the portal checks its records' links and adds an index that a heavy read misses.
- Kept API answers are encrypted, and lists read only what they show.
- The full check went from up to 40 minutes to about 17, with nothing tested less.
- Three new add-ons: Website consent, Work orders and Estimating.

### Open questions

1. Does `sql.batch` stay one trip and one transaction through Hyperdrive?
2. Is the 1,000-query limit real on the free plan in practice? Relaxing it was estimated on a copy of a busy day: allowing 150 queries a tick instead of 45 saved only 3.5 percent of rows, so it is not urgent.
3. What is the smallest safe way back in for a last Owner who cannot sign in?
4. Which modules and providers form the core set that is sold first?
5. How are routine releases slowed or run in parallel before about 25 clients?
6. How should a shop use Work orders with no connection? Ticks made offline are not kept there yet.

---

## 30. How sure each claim is

| Claim | Basis |
|---|---|
| Counts of modules, routes, permissions, tables and code | Scripts on the code of 25 December. SQL and Cloudflare counts are text matches: good for size, not for a contract |
| CPU, runs and stops | Cloudflare's analytics for each portal. Sampled, so very rare events could be missed |
| Trips and page times | Measured in the test runtime with a fixed delay, warm, as the Owner. Not measured on phones |
| Fleet minutes | Cloudflare's build history, 300 builds |
| Postgres races, locks and deadlocks | PostgreSQL 16 on one machine, small copies of the logic, 10 to 50 rounds each |
| Driver trips | A local proxy that adds 40 ms. Not through Hyperdrive, not in a Worker |
| Costs | Arithmetic on published prices of 24 December, with the compute size assumed. Not quotes |
| Sign-in claims | Microsoft's and Google's reference pages. No real sign-in was tested |

**Not known:**

- Behaviour at the design target (100,000 contacts) on a live client. It is tested, not lived.
- How long any migration would take. This file gives sizes, not weeks.
- Cold start of this program on Lambda, and its CPU use on Node.
- Whether `sql.batch` stays one trip and one transaction through Hyperdrive.
- Whether 1,000 queries a request really hold on the free plan.
- Exact AWS prices for the regions and sizes that would be used. The small database price came from a third party and the NAT price is Amazon's example for Ohio.
- Legal questions about data in Canada, or fines for commercial email. No lawyer has checked them.
- Cloudflare and AWS change prices and limits often. Check any number again before relying on it.

---

## 31. Sources

Oltrem facts come from its repositories and live portals on 24 and 25 December 2026. Platform facts were read on 24 December, the sign-in pages on 25 December:

- [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) and [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [D1 limits](https://developers.cloudflare.com/d1/platform/limits/) and [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [D1 metrics](https://developers.cloudflare.com/d1/observability/metrics-analytics/) and [D1 data location](https://developers.cloudflare.com/d1/configuration/data-location/); [KV data location](https://developers.cloudflare.com/kv/reference/data-location/); [regions of the data localization add-on](https://developers.cloudflare.com/data-localization/region-support/)
- [Workers Builds limits and pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/); [Workers for Platforms price](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/pricing/); [Cloudflare for SaaS](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
- [Cloudflare One seats](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/seat-management/) and [Zero Trust prices](https://www.cloudflare.com/plans/sase-zero-trust.md)
- [Paid subscriptions from the command line](https://developers.cloudflare.com/changelog/post/2026-11-25-activate-pay-as-you-go-cli-mcp/), [creating accounts](https://developers.cloudflare.com/fundamentals/account/create-account/), [partner accounts](https://developers.cloudflare.com/tenant/how-to/manage-accounts/)
- [Hyperdrive with Postgres drivers](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/) and [how Hyperdrive pools connections](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/); [postgres.js](https://github.com/porsager/postgres)
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/16/transaction-iso.html)
- [Hyperdrive limits](https://developers.cloudflare.com/hyperdrive/platform/limits/), [pricing](https://developers.cloudflare.com/hyperdrive/platform/pricing/) and [supported databases and features](https://developers.cloudflare.com/hyperdrive/reference/supported-databases-and-features)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/) and [Lambda durable functions, supported runtimes](https://docs.aws.amazon.com/lambda/latest/dg/durable-supported-runtimes.html)
- [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/) and [RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/)
- [db.t4g.micro price, third-party list](https://www.bytebase.com/dbcost/rds/instance/db.t4g.micro/)
- [Neon pricing](https://neon.com/pricing) and [regions](https://neon.com/docs/introduction/regions)
- AWS: [email service places](https://docs.aws.amazon.com/general/latest/gr/ses.html), [durable functions in more places](https://aws.amazon.com/about-aws/whats-new/2026/04/lambda-durable-functions-16-new-regions), [functions in a private network](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.md), [network prices](https://aws.amazon.com/vpc/pricing/), [DynamoDB limits](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html)
- Sign-in: [Microsoft claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference), [Google OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect)
- [AWS App Runner availability change](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)

The AWS mapping, the options and the trade-offs in sections 21 to 26 are engineering judgement for discussion, unless a section says it was measured or tested.

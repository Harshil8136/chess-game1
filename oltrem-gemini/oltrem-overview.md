# Oltrem: the full technical overview

> A standalone briefing for discussing Oltrem's architecture with an AI assistant or an engineer who has never seen the code.
> Written 24 December 2026 from the code itself, and corrected the same day after a first review. Where a number was counted by script it is the count of that day; where something could not be confirmed it says so.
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
10. [All 48 modules](#10-all-48-modules)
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
23. [Discussion C: other core choices](#23-discussion-c-other-core-choices)
24. [What any answer must respect](#24-what-any-answer-must-respect)
25. [Prompts to start with](#25-prompts-to-start-with)
26. [Not confirmed](#26-not-confirmed)
27. [Sources](#27-sources)

---

## 1. How to use this file

Paste or attach the whole file, then ask one question at a time. A first message that works well:

> Read this whole document. It describes a real system called Oltrem. Do not assume anything it does not say; ask me instead. Treat section 24 as hard constraints. Separate facts from the document, facts you looked up (with the date and link) and your own opinion. When you recommend a change, give the effort, the risk, the monthly cost at our real size, and what we would lose. Argue the case for staying as we are just as hard as the case for changing.

Sections 21 to 23 are starting points for debate. They set out options and trade-offs, not decisions. Nothing in this file means a move has been decided.

If the assistant can only take part of the file, give it sections 2, 4, 6, 13, 18, 19, 20 and 24, plus the discussion section you care about.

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
| Kit | The product: 13 shared packages, 45 modules, the client template, the deploy and fleet tool, documentation |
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

| Layer | Choice (version on 24 Dec 2026) |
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

**Pages use the same API as everyone else.** A screen never touches the database. It calls the module's API routes in-process, so the permission check, the validation and the shape are the same for a person, an API key and an AI app. The Home page makes about 25 such inner calls. Reads started together are gathered into **one database batch**, so a warm Home opening sends 91 statements in 2 trips to the database (measured 24 December). Across 65 pages and searches the middle value is 2 trips and the most is 6.

There are **1,548 routes** in a full portal: 1,489 that need a signed-in person or a key, and 59 public hooks. Changing routes accept an idempotency key; lists carry ETags and rate-limit headers.

**Reads near the user.** Each request opens a D1 session. Reads may be served by a nearby replica; a bookmark cookie makes sure people see their own writes. Writes and hooks go to the primary, in North America on every portal checked. Replicas are switched on for the main database only, not for mail or AI.

---

## 8. Background work

| Part | How it works |
|---|---|
| Scheduler | One cron trigger every two minutes. One table of jobs with leases. At most three jobs a tick, so a tick stays within its CPU budget. Jobs with nothing to do sleep until something wakes them |
| Outbox | An event (an email, a webhook) is written to the database **in the same batch as the change**, then queued. If the queue fails the row is still there. States: pending, held, sent, done, dead. Retry waits: 1 minute, 5 minutes, 30 minutes, 2 hours, 12 hours |
| Durable flows | Long work (backup, automation runs, moving mail between databases) runs as steps in one Workflow class and survives restarts |
| Health and budgets | The portal measures its own daily use of database rows, KV writes and so on. It warns at 70 percent and pauses optional jobs at 90 percent |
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

## 10. All 48 modules

45 live in the kit and 3 (email, campaigns, mail) in the mail repository. "Always on" means there is no switch. "Add-on" means it is compiled in only when the client has it. "Off at first" means a new portal starts without it switched on.

Table counts are each module's own tables; shared kit tables (settings, audit log, jobs, alerts, outbox) are extra. "Location" means a scope in the company tree.

### By area

| Area | Modules |
|---|---|
| Platform | iam, users, alerts, backup, jobs, github (Deployments), providers, developer, connect |
| Customers and sales | crm, customers, quotes, forms, survey, bookings |
| Money | invoices, expenses, plans, moneyahead, jobcosts |
| Goods and work | receiving, stock, shipping, manufacturing, fieldjobs, checklists, assets |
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
- AI works with the asking person's rights. A change either runs at once with an Undo or waits as a card for approval; after it has read outside (untrusted) text, every change waits.
- Keeps chats, calls, a knowledge library (with full-text search), prompts and a usage meter (`ai_*` tables), in its own D1 database.
- Depends on IAM and the providers module; automations can use it as a step.

#### Alerts (`alerts`)

*3 permissions, no tables of its own.*

Always on. Records a platform problem once per key and emails the people named in settings: critical at once, warnings in one morning digest. It also turns server errors into alerts, and a manager or the raising part resolves them. Its records are in the kit's shared `oltrem_alerts` table. Depends on IAM; sends through the email module.

#### Reports (`analytics`)

*2 permissions, 3 tables of its own.*

Add-on, on at first. Charts of portal activity counted from the audit log, website visitor figures from connected analytics services, and each module's own report section. An hourly job builds daily and hourly counts (`analytics_*`), kept about 15 months; an optional Monday summary email starts off. Depends on IAM and the audit log.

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

Add-on, off at first. What each project or field job kept: invoiced before tax, less supplier bills, expenses, other costs and hours at each person's hourly cost (a separately protected right). Tables `jobcosts_rates`, `jobcosts_rows`. Reads other modules that are on.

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

Add-on, off at first. Customers on a weekly, monthly or yearly paid plan: a job creates each invoice once and lists due visits. Tables `plans_*`. Works with invoices, field jobs and CRM where present.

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

*3 permissions, 1 table of its own.*

Add-on, on at first. Clock in and out from a phone, breaks, manager corrections with a reason, weekly totals, payroll download, billable hours to a draft invoice. Table `timeclock_entries`. Uses IAM, audit, and optionally shifts and time off.

#### Time off (`timeoff`)

*2 permissions, 3 tables of its own.*

Add-on, on at first. Leave requests approved or declined per location, holidays, working days and optional yearly vacation allowance; colleagues see who is away, not why. Tables `timeoff_*`. Uses IAM, email and shifts.

#### Users (`users`)

*3 permissions, 4 tables of its own.*

Always on. Directory and profiles, switching accounts off, blocks, ending sessions, sign-in history, saved views and notifications; accounts themselves belong to IAM. Tables `users_*`.

#### Wiki (`wiki`)

*2 permissions, 4 tables of its own.*

Add-on, off at first. How-to and policy pages in a tree, with versions, review dates, required reading, question answering from the pages without AI, and live values from other modules. Tables `wiki_*`. Uses IAM.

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
| Capability | 216 of them, named `area.thing.verb`. Ten verbs only: read, edit, delete, manage, request, approve, send, export, share, run (a few older names are shorter) |
| Class | 57 read, 66 operate, 93 admin |
| Floor | The lowest rank that may hold it: 181 none, 8 Owner, 27 Vendor |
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
| ai | 15 | `ai.actions.run`, `ai.assistant.run`, `ai.billing.manage`, `ai.budget.manage`, `ai.data.read`, `ai.fleet.manage`, `ai.keys.manage`, `ai.knowledge.manage`, `ai.logs.export`, `ai.logs.read`, `ai.models.edit`, `ai.personal.read`, `ai.prompts.manage`, `ai.settings.manage`, `ai.usage.read` |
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
| core-audit | 5 | `system.audit.delete` (V), `system.audit.edit`, `system.audit.export`, `system.audit.read`, `system.audit.run` |
| core-config | 15 | `brand.key.manage` (V), `brand.kit.manage` (V), `brand.palettes.manage` (V), `look.brand.edit`, `look.brand.read`, `look.default.edit`, `look.lock.manage`, `look.person.edit`, `menu.everyone.edit`, `menu.own.edit`, `menu.lock.manage`, `menu.stars.edit`, `settings.manage`, `settings.features.manage`, `settings.read` |
| core-health | 1 | `system.read` (V) |
| crm | 12 | `crm.bin.delete` (O), `crm.bulk.edit`, `crm.delete`, `crm.edit`, `crm.export`, `crm.import.edit`, `crm.manage`, `crm.money.edit`, `crm.money.read`, `crm.others.read`, `crm.owner.edit`, `crm.read` |
| customers | 4 | `customers.import.edit`, `customers.edit`, `customers.services.manage`, `customers.read` |
| data | 7 | `data.delete` (O), `data.edit`, `data.hidden.read`, `data.insights.read`, `data.manage`, `data.questions.run`, `data.read` |
| developer | 2 | `developer.manage`, `developer.read` |
| email | 12 | `email.lists.export`, `email.lists.read`, `email.lists.edit`, `email.test.send`, `email.read`, `email.senders.edit`, `email.senders.manage`, `email.send`, `email.templates.html.edit`, `email.templates.read`, `email.templates.edit`, `email.html.edit` |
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

---

## 13. The data layer

### Shape

| | Main database | AI database | Mail database |
|---|---|---|---|
| Tables | 198 | 10 | 37 |
| Hand-made indexes | 459 (201 partial, 18 on expressions) | 6 | 43 |
| Triggers | 79 | 4 | 2 |
| Full-text search tables | 3 | 1 | 1 |
| Migration files | 213 | 4 | 30 |

The mail tables also exist in the main database, because a small portal may keep mail there, so the columns overlap. There are about 245 distinct tables, four distinct search indexes and no views.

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

- **No ORM and no query builder.** About 3,300 prepared statements in about 560 files.
- **The only transaction is `batch`**, a list of statements that succeed or fail together (332 uses). There is no read, think, then write inside one transaction. Code makes a write safe by putting the condition in the SQL and checking how many rows changed (266 places).
- Queries on hot paths name the index they must use (`INDEXED BY`, 169 places), because SQLite's planner chose badly when its statistics were stale or missing.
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

**The check.** One command, `verify`, runs 19 gates: agent files, tokens, identifiers, known risky patterns, duplicates, file size and shape, colours, counters that may only fall, dependencies, documents, format, lint, types, build, resource manifest, bundle size, script tests, package tests and coverage. It takes roughly 18 to 30 minutes. There are about 10,500 test cases in 1,001 files, and most database tests run on real D1 inside the Workers runtime rather than on mocks.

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
- A release can be started by hand from a button, and taken back within seven days.
- Each client portal is deployed from the Vendor's build system into **the client's own cloud account**.

**A new client.** The client's cloud account is created, the Vendor is given access, and the fleet creates the databases, storage, queue, secrets, sign-in door and domain, then deploys. The person installing does it from a page, not a terminal.

---

## 18. Size, usage and platform limits

### Code size

| Area | Source lines | Test lines |
|---|---|---|
| Shared packages | 135,000 | 98,000 |
| Modules in the kit | 359,000 | 181,000 |
| Client template | 6,000 | 17,000 |
| Mail modules | 68,000 | 37,000 |
| **Total** | **569,000** | **334,000** |

Lines include comments and blanks. The biggest parts are the shared screens (69,000), CRM (49,000), email (33,000), servers (23,000), AI (21,000) and connections (20,000). The deploy and fleet tool is 19,000.

The deployed program is about 3.9 MiB with every add-on, 2.4 MiB with only the core, and starts in about 75 to 105 milliseconds.

### Real usage today

These portals are **small**. This matters more than anything else when comparing costs.

| Measure | Typical light portal | Busy test portal |
|---|---|---|
| Requests a month | 30,000 to 60,000 | not separated from testing |
| Database size | 3 to 15 MB | similar |
| Rows written a month | 50,000 to 107,000 | higher |
| Rows read a day | far below the limit | 55,000 to 350,000 on a quiet day, up to about 780,000 on a heavy development day |
| Emails a month | tens | tens |
| CPU per run, 17 to 24 December, scheduled runs included | median about 2.5 ms, 95th percentile 32 to 34 ms | median about 8 ms, 95th percentile 59 ms (an earlier, heavier sample: 14 to 18 and 64 to 76) |
| Home page | | about 56 ms of CPU cold, 8 ms warm |

**Design target per client:** 100,000 contacts and 20,000 companies, a handful to a few dozen staff. No real portal is near that yet, so behaviour at that size comes from tests, not production.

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

- **The kit still designs for 50 database queries a request**, the free plan's older limit. Cloudflare's page now says 1,000. If that holds in practice, some of the most awkward code (packing many reads into one, small job batches) is more cautious than it needs to be.
- The slowest runs use several times the free plan's 10 ms of CPU. In 30 days to 24 December, about 136,000 runs over all portals, none was stopped for it. Cloudflare allows a Worker to go over "infrequently" and says one that does so consistently will be stopped, so this is a risk, not a right. The US$5 plan removes it, after one new deploy.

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
| Raw SQL in one dialect | 3,300 statements written for SQLite |
| No interactive transactions | Money-like flows need careful conditional SQL |
| Weak reporting tools | Heavy reports compete with daily work in the same database |
| An account per client | Setup needs the client to create an account and give access |
| Fleet time | Builds run one at a time, with 3,000 free minutes a month. A portal takes 1 to 2 minutes and a run starts nothing new after 12, so one run updates roughly 6 to 12 portals. More clients need parallel runs or a paid build plan |
| Slow full check | 18 to 30 minutes per change set |
| Heavy work | Virus scanning, large file conversion, whole-email parsing and browser automation do not fit in a Worker. A shared job server was designed once and put off as extra complexity until a client needs it |
| Small team | One owner and AI agents. Anything that needs a person on call is expensive |

---

## 20. How tightly it is tied to Cloudflare and SQLite

Counted by script on 24 December 2026 over production code (tests, generated and packed files left out). Counts are of text matches, so treat them as sizes, not exact totals.

### What would move with little change

Hono, Preact, zod, all page markup and styles, permissions, money, dates, CSV, calendar and PDF code, provider definitions, the audit and outbox logic, and Web Crypto. Hono runs on Node and on AWS Lambda through an adapter.

### Cloudflare products in use

| Product | Used for | Files | Behind an interface? | Work to replace |
|---|---|---|---|---|
| D1 | All data | about 500 | **No.** Raw binding handed to every module | Very large (next table) |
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
| Numbered parameters `?1` | 11,396 | `$1` | Mechanical; an adapter can rewrite them |
| `json_each(...)` | 470 | `jsonb_array_elements` or `= ANY($1)` | By pattern, then checked by hand |
| `json_extract`, `->>` with paths | 507 | `->`, `->>`, `#>>`, jsonb operators | By pattern; result types differ |
| `INDEXED BY` | 169 | None. Remove and rely on the planner | Mechanical, then measure each |
| `COLLATE NOCASE` | 107 (129 with migrations) | `citext`, an ICU collation, or `lower()` indexes | A decision, then mechanical |
| `LIKE` ignoring case | up to 205 | `ILIKE` plus trigram indexes | By hand, easy to miss |
| `INSERT OR IGNORE` | 59 | `ON CONFLICT DO NOTHING` | Mechanical |
| `ON CONFLICT ... DO UPDATE` | 130 | The same | Little |
| Date functions | about 96 | `timestamptz` functions | By hand |
| `rowid` for order | 101 | An identity column | By hand; needs a schema change |
| Full-text search (FTS5) | 4 indexes and their triggers | `tsvector` or `pg_trgm` | Redesign and re-tune |
| Triggers | 79 | PL/pgSQL functions | Rewrite each |
| Changed-row counts | 266 | The driver's row count | An adapter can map it |
| `batch` | 332 | `BEGIN ... COMMIT` | An adapter can map it |
| `RETURNING` | 77 | The same | None |
| Loose types | Everywhere | Strict types | Shows up as runtime errors; tests find them |

The hardest part is not syntax. SQLite allows **one writer at a time**, so a whole batch is safe by nature. In Postgres two batches can run together. A conditional update of one row stays safe there, because the second writer waits and checks its condition again. What does not stay safe is a write that depends on **other** rows: "insert if nothing overlaps", "the highest number plus one", or a history row written from a quantity that is about to change. Those need a constraint, a lock or a stricter isolation level.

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
| Worker | Lambda with a function URL or API Gateway; or ECS Fargate behind a load balancer | Lambda cold starts for a bundle this size; Fargate costs money while idle. AWS App Runner is closed to new customers, and AWS points to ECS Express Mode |
| D1 | RDS for PostgreSQL, Aurora serverless, or DynamoDB | DynamoDB would mean a redesign: the app is relational with ad-hoc filters |
| Read replicas near users | Aurora replicas, or one region and a cache | One region is probably enough; measure from Mexico and India |
| KV | ElastiCache, DynamoDB with expiry, or a Postgres table | A Postgres table may be enough at this size |
| R2 | S3 | S3 charges for data going out; R2 does not |
| Queues | SQS with a dead-letter queue | Close match; at-least-once as now |
| Workflows | Step Functions, or Lambda durable functions (Node.js 22 and 24) | Durable functions look closer to the current code style |
| Durable Objects with WebSockets | A small always-on service, or API Gateway WebSockets plus a store | The server link needs one owner per connection |
| Cron | EventBridge Scheduler | Easy |
| Access | Cognito, or an outside OpenID provider, or Access kept in front of AWS | Access can protect an app hosted elsewhere through a tunnel, so sign-in need not move at once |
| Email Routing and sending | SES for both | SES receiving is limited to some regions; new accounts start in a sandbox with a review |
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

Watch the **distance**. A page here sends its reads in a few batches, usually 2 trips. That holds up over distance only if the Postgres driver also sends a whole batch in one trip. If an adapter sends Home's 91 statements one after another, an ocean away at 100 ms each, that is 9 seconds.

### How to separate clients

| Way | Isolation | Cost per client | Upgrades | Notes |
|---|---|---|---|---|
| A server per client | Strongest | Highest | One by one | Closest to today's promise |
| A database per client on a shared server | Strong | Low | One by one | Pooling per database; one server's failure hits all |
| A schema per client | Medium | Lowest | All tables times all clients | 245 tables times 100 clients is 24,500 tables |
| Shared tables with row-level security | Depends on every policy being right | Lowest | Once for everyone | Tenant columns exist, but this changes the product's promise |

The promise "your data is yours alone, in your own account" is part of what is sold. Any shared server changes that sentence.

### Ways to do the change

| Way | What it means | For | Against |
|---|---|---|---|
| A. An adapter that looks like D1 | Keep `prepare`, `bind`, `batch`; translate parameters and simple syntax on the way to Postgres | Least change to 560 files; both can run side by side | JSON, search, dates and collation still need hand work; hides Postgres's strengths |
| B. Rewrite for Postgres only | One dialect, Postgres features everywhere | Clean result | Months of work and no way back; small clients pay for a server they do not need |
| C. A query builder (Drizzle or Kysely) | Typed queries that can produce either dialect | Safer refactors | 3,300 statements to rewrite; bundle size; hand-tuned queries lose control |
| D. Postgres only for some tables | Heavy or analytical data moves, the rest stays | Small and reversible | No joins or transactions across the two |
| E. Stay, and split D1 further | One more database per heavy module | Little change | The 10 GB ceiling stays per database |

**Two dialects forever is a cost of its own.** If small clients stay on D1 and big ones use Postgres, every query is written, tested and tuned twice. That should be decided on purpose.

### Decisions to make before any code

1. Keep text ids, or change to Postgres `uuid`?
2. Text times, or `timestamptz`?
3. JSON text, or `jsonb`?
4. How is case-insensitive matching done everywhere?
5. Which isolation level, and where are explicit locks needed?
6. What replaces the search index and its triggers?
7. Where does the scheduler keep its state, so an idle database can sleep?
8. How is a live portal moved: a short stop, or two-way copying? At 3 to 15 MB, a stop of a few minutes is probably enough.

### A cheap experiment before deciding

Take one module with real money logic and one with search, for example Invoices and CRM. Run their existing tests against Postgres through a D1-shaped adapter. Count how many fail, sort the causes, and time the fixes. That turns a guess about 560 files into a measurement.

---

## 23. Discussion C: other core choices

Each has the current state, the alternative and the question worth asking.

| Topic | Today | Alternative | The real question |
|---|---|---|---|
| **Tenancy** | A copy and an account per client | One shared application for small clients, separate copies for large ones | At how many clients does the fleet cost more effort than shared tenancy costs in risk? |
| **Data layer** | Raw SQL in each module | A thin repository interface per module; or an ORM | Can an interface be added module by module without slowing hot queries? |
| **One Worker** | Everything in one program, 3.9 MiB | Split mail, AI or jobs into their own service | Is there a measured problem, given a 75 to 105 ms start? |
| **Heavy jobs** | Not supported | One small container service that takes jobs from a queue and stores nothing | Is one shared service acceptable for private data, or one per client? |
| **Events** | An outbox in the database, a queue, a dead-letter queue | An event bus such as EventBridge, NATS or Kafka | Is there any consumer outside the portal yet? |
| **Scheduler** | Own table, a two-minute tick | A platform scheduler per job | Would exact times or many more jobs be needed? |
| **Sign-in** | Access plus own accounts | Own passkeys, or a service such as Auth0, WorkOS or Keycloak | What happens when a client has over 50 staff, the free limit usually quoted for Access? |
| **Permissions** | Own engine, compiled bitmaps | OpenFGA, Cedar or OPA | Would an outside engine give anything the client can see? |
| **Screens** | Server-rendered Preact and a little script | React single-page app; a native mobile app | Which tasks, if any, feel slow or need to work offline? |
| **Search** | SQLite FTS5 | Postgres search, Typesense, Meilisearch, OpenSearch | At what row count does the current search feel slow? |
| **Reports** | Queries on live tables plus daily counts | A read copy, ClickHouse, DuckDB on files | Which report is too slow or impossible today? |
| **AI knowledge** | Full-text search over documents | Vector search (pgvector, Vectorize) | Does keyword search give wrong answers often enough? |
| **Files** | R2, or an outside S3 store | S3 or self-hosted storage | Who pays for downloads? |
| **Backups** | Time Travel, encrypted exports | Provider snapshots, a second cloud | How long may a client be down, and how much may be lost? |
| **Observability** | Own health page, audit log, Analytics Engine | OpenTelemetry to Grafana, Sentry or Datadog | Who reads it, and what may leave the client's account? |
| **Releases** | A fleet pushing to each account | Each portal pulls its own update; blue-green deploys | What does 100 clients do to build time? |
| **Testing** | A full 18 to 30 minute check | Only the tests a change can affect, more machines | What would be missed? |
| **Languages** | TypeScript, and Go for the agent | Go or Rust for the server side | Is anything actually limited by the language? |
| **Data location** | A hint for the database region | Fixed regions per client | Does any client have a legal need? |
| **Disaster** | Relies on one cloud provider | A second provider kept warm | What would a client pay for that? |

---

## 24. What any answer must respect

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

## 25. Prompts to start with

**Cloudflare to AWS**

- "Using sections 18, 20 and 21, work out the monthly cost for 1, 10, 50 and 200 light clients for options 1 to 5. Show the fixed and the usage part separately, with links and dates for each price."
- "Which parts of Oltrem gain most from AWS, and which get worse? Rank them."
- "Argue against moving to AWS as strongly as you can. Then argue for it. Then say which case is stronger and what fact would change your mind."
- "Design option 4 so that one client's portal is still fully separate from the others. What does the fleet look like?"

**D1 to self-hosted Postgres**

- "Compare a database per client on one self-hosted Postgres with a small managed database per client, for 10 and for 100 clients. Include backups, failover, upgrades and the hours a month a person would spend."
- "Review the list of SQLite constructs in section 20. For each, give the exact Postgres rewrite, whether a tool can do it, and the bug most likely to slip through."
- "Where does code written for a single-writer database break under Postgres's default isolation level? Give patterns to search for and a safe fix for each."
- "Plan the two-module experiment in section 22: steps, what to measure, and the result that should stop the project."
- "Is Workers plus Hyperdrive plus Postgres a good final state, or only a step on the way?"

**Wider**

- "What will hurt first at 20, 100 and 500 clients?"
- "Which three interfaces, added now, would keep the most doors open for the least work?"
- "What in this design is unusual enough that a new engineer would struggle, and what would you simplify?"
- "Which of the decisions in section 4 would you reverse if you started today, and which would you defend?"

---

## 26. Not confirmed

- **Behaviour at the design target** (100,000 contacts) on a live client. It is tested, not lived.
- **How much code depends on SQLite's single writer.** Nobody has counted it.
- **How long any migration would take.** This file gives sizes, not weeks.
- **Cold start of this program on Lambda**, and its CPU use on Node. Never measured.
- **Exact AWS prices** for the regions and sizes that would be used. Only those in section 21 were read, and one came from a third party.
- **Free seat limit of Cloudflare Access.** Confirmed at 50 on 24 December 2026. Further people are blocked, not billed, until seats are bought (see reply 2).
- **Test share inside the Workers runtime.** Most database tests run there; the exact share was not counted.
- **Counts** come from scripts that match text. They are good for size, not for a contract.
- Cloudflare and AWS change prices and limits often. Check any number again before relying on it.

---

## 27. Sources

Oltrem facts come from its repositories on 24 December 2026. Platform facts:

- [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) and [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [D1 limits](https://developers.cloudflare.com/d1/platform/limits/) and [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [Hyperdrive limits](https://developers.cloudflare.com/hyperdrive/platform/limits/), [pricing](https://developers.cloudflare.com/hyperdrive/platform/pricing/) and [supported databases and features](https://developers.cloudflare.com/hyperdrive/reference/supported-databases-and-features)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/) and [Lambda durable functions, supported runtimes](https://docs.aws.amazon.com/lambda/latest/dg/durable-supported-runtimes.html)
- [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/) and [RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/)
- [db.t4g.micro price, third-party list](https://www.bytebase.com/dbcost/rds/instance/db.t4g.micro/)
- [AWS App Runner availability change](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)

The AWS mapping, the options and the trade-offs in sections 21 to 23 are engineering judgement for discussion, not measured results.

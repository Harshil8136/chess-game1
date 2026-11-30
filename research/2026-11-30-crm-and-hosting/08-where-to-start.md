# Where to start in Oltrem: a CRM on par with the best

[Back to the index](README.md)

**Start with the engine underneath every great CRM: objects.** Upgrade Oltrem's Records ("Lists") into an object engine with:

- real field types and links between records
- board and calendar views
- a timeline on every record
- per-record access

Salesforce, HubSpot, Jira, Twenty and Attio are all built on this one idea. On top of it, a CRM, a service desk and a Jira-like tracker are mostly *templates*: preset objects, pipelines and views. Built once, it serves all three. Skipped, it means three separate apps.

> [!IMPORTANT]
> **The first six batches (about 400 to 570 hours, estimate)** turn Oltrem into a usable sales CRM: object engine, record page with timeline, views, a one-press "Sales CRM" template, record access, and imports. Email sync comes straight after, because it is what makes people actually use a CRM. Everything later (service desk, projects, AI, reports) reuses the same engine.

## 1. What the best CRMs are really built on

| Product | Built on | The thing people love | Learn from it | Skip |
| --- | --- | --- | --- | --- |
| Salesforce | Metadata: every object, field, layout, rule and screen is data | Fits any process | Everything defined as data, not code | The complexity that needs certified admins |
| [HubSpot](https://www.hubspot.com/products/crm) | Objects (contacts, companies, deals, tickets) linked by "associations" | Free, easy, one timeline per contact, deal board | Ease, timeline, free entry, payment links, tickets in a shared inbox | The upsell wall (paid "hubs") |
| Jira | Issue types, custom fields, workflows (statuses and the moves allowed between them) | Boards, sprints, powerful search | A status workflow engine and boards | Configuration sprawl |
| [Twenty](https://docs.twenty.com/user-guide/data-model/overview) | An open data model: objects, fields, relations, records | Clean views, custom objects, API generated from the model | An API that follows the data model; standard objects People, Companies, Opportunities, Notes, Tasks | Needing a server (Oltrem stays on Workers) |
| Attio | Records built automatically from email and calendar | Contacts and companies appear without typing | Auto-capture from email; relationship strength | Nothing: copy the idea |
| Pipedrive | The pipeline and the "next activity" on every deal | Sales discipline | Every deal always has a next step | Narrow scope |
| Airtable, Notion | Linked records, rollups, many views of one table | Flexibility | Rollups, galleries, views | Weak permissions |
| Odoo, Zoho | Many apps sharing one database | One suite for the business | Oltrem already works like this | Dated screens |

*HubSpot's and Twenty's rows draw on their pages, opened 30 Nov 2026; the others come from general product knowledge.*

**The pattern:** every one of them is an object engine plus views plus a timeline plus automation. They differ in which templates ship and how easy they are.

## 2. Why the object engine comes first

```mermaid
flowchart TB
    OE[Object engine<br/>objects, field types, relations,<br/>indexed fields, record access]
    OE --> RP[Record page<br/>fields, related lists, timeline]
    OE --> VW[Views<br/>table, board, calendar, filters]
    OE --> API[API and webhooks<br/>generated per object]
    OE --> IMP[Import, export, duplicates]
    RP --> EM[Email and calendar sync<br/>lands on the timeline]
    VW --> CRM[Sales CRM template<br/>companies, people, deals]
    VW --> SD[Service desk template<br/>tickets, SLAs]
    VW --> PJ[Projects template<br/>issues, sprints, boards]
    OE --> WF[Workflows<br/>triggers on any object]
    OE --> RPT[Reports<br/>totals on any object]
    EM --> AI[AI<br/>summaries, scoring, search]
    RPT --> AI
```

| If we started instead with | What goes wrong |
| --- | --- |
| Email sync | Emails need contacts, companies and deals to attach to; those don't exist yet |
| A Deals module on its own | It becomes a one-off; tickets and issues would each need their own copy |
| Jira-like projects | Different buyer from Oltrem's (small businesses); still needs the same engine |
| AI | AI on empty data is a demo, not a feature |
| Reports | Nothing to report on yet |

## 3. Where Oltrem's Records stands today

Records is a good start, a list builder with no code. It is not yet an object engine:

| Today (main, 28 Nov 2026) | Needed for a CRM |
| --- | --- |
| 9 field kinds: short and long text, number, date, yes/no, choice, email, phone, web link | Add: money, multi-choice and tags, person (a staff member), **relation (a link to another record)**, rating, address, date and time, formula, rollup |
| Up to 30 fields, 100 lists | About 100 fields per object; lists become objects |
| Values stored as one JSON object per record | Keep the JSON, plus a small index for the fields people filter and sort on |
| Search by text; filter by one choice or yes/no field | Filters with AND/OR on any indexed field; saved views (Oltrem has saved views already) |
| One table view, 50 a page | Table, board (drag between stages), calendar, gallery |
| No links between lists | One-to-many and many-to-many relations; related lists on the record page |
| Who added and changed it last | Full field history, comments with @mentions, a timeline with notes, tasks, emails and files |
| Access by place (role at a place) | Plus record owner, team, and "mine / my team / all" per role |
| Import 1,000 rows (128 KB), export 5,000 | Background import of 100,000+ rows with column mapping and duplicate checks |
| Undo for 24 hours | Keep, and extend to bulk edits |

> [!NOTE]
> **Evolve Records in place, don't start over.** Lists become objects, and existing lists and routes keep working. Records already has permissions by place, audit, trash and undo, CSV with formula defusing, search and the privacy answer. All of it carries over.

## 4. The engine's key design choices (free-plan safe)

| Decision | Recommended | Why | Rejected |
| --- | --- | --- | --- |
| How field values are stored | **JSON per record (as today) plus an index table only for fields marked "filter and sort"**, up to about 5 to 8 per object | A save writes about 8 rows (record, index rows, audit, timeline): about 12,000 saves a day inside Free's 100,000 written rows | One row per field value (a save could write 30+ rows and eat the daily write budget); new SQL columns per field (schema changes at run time) |
| Relations | **One links table** (from record, to record, relation), indexed both ways | Any object links to any other; related lists are one indexed query | A column per relation |
| Timeline | One append-only activity table, newest first, old months archived to R2 | Fast record pages; keeps the 500 MB database small | Reading the audit log for timelines |
| Rollups and formulas | Computed when a record is saved, or on Oltrem's tick, stored with the record | Reads stay under 10 ms of CPU | Computed on every page view |
| Pipelines and stages | A choice field marked as the pipeline, with stage order, probability and "won/lost" | Deals, tickets and issues all reuse it | A separate Deals table |
| Record access | Owner and team fields on every record, checked in the query | Fast "only my deals" lists | Filtering after reading (wastes rows read) |
| API | Routes generated from the object definitions, with Oltrem's API keys | One API for every object, like Twenty | A hand-written API per module |
| Customers (portal sign-in) | A People record can be linked to a Customer account | Keeps the portal sign-in separate and safe | Merging the two |

## 5. The first six batches

Each batch is shippable on its own, follows Oltrem's rules (tests, docs, phone test steps, one push per batch), and stays inside Workers Free. Hours are estimates.

| Batch | What it delivers | People notice | Hours |
| --- | --- | --- | --- |
| **0. Make room** (prerequisite) | Free up Oltrem's daily job budget (about 449 of 450 used on 28 Nov); raise the Worker and stylesheet size budgets (needs your yes); add a storage meter | Nothing yet | 15 to 25 |
| **1. Object engine** | New field kinds incl. relation, money, person, tags; index table; links table; lists become objects with up to about 100 fields | Lists can link to each other ("this person works at this company") | 80 to 110 |
| **2. Record page and timeline** | A full page per record: fields, related records, timeline (notes, tasks, changes, files), comments with @mentions, follow a record | Everything about a customer on one page | 70 to 100 |
| **3. Views** | Board (drag between stages), calendar, filters with AND/OR, better saved views, bulk edit with undo | The deal board | 90 to 120 |
| **4. "Sales CRM" in one press** | Companies, People, Deals (pipeline, stages, value, probability, close date, next step), Activities; a pipeline summary on Home | A working CRM in a minute, with no setup | 50 to 70 |
| **5. Record access** | Owner and team on records; per role "mine / my team / everyone"; share one record | "Sales reps see only their deals" | 50 to 80 |
| **6. Import and duplicates** | Background import of large files with column mapping; from HubSpot, Twenty, Pipedrive or Excel exports; duplicate detection by email or domain; merge | Bring your data in on day one | 60 to 90 |
| **Total** | | | **415 to 595** |

After these, follow the phases in [03](03-oltrem-crm-feasibility.md#4-hours-and-phases): **email and calendar sync next**, then workflows and reports, then money, API and AI, then the service desk and projects templates.

## 6. "And much more": where Oltrem can beat them

| Advantage | Why the others can't easily match it |
| --- | --- |
| **The client owns everything.** Their own Cloudflare account, their data, $0 hosting up to about 30 staff | Every SaaS CRM holds the data and charges per seat |
| **One portal for the whole business.** CRM plus quotes, invoices, bookings, tasks, time off, shifts, files, mail | HubSpot and Salesforce sell each "hub" separately; Twenty is CRM only |
| **A customer portal included.** Customers sign in at `/account` to see quotes, invoices, files and messages | HubSpot and Salesforce charge extra for portals |
| **Audit and undo on everything** | Usually an enterprise-tier feature |
| **Phone-first screens** | Most CRMs are desktop-first with a separate app |
| **WhatsApp as a first-class channel** (logged on the contact, through Meta's Cloud API) | Where WhatsApp is how business is done (Mexico, India, Latin America), most CRMs treat it as an add-on |
| **Local payments and invoicing** (Mercado Pago now; Mexico's electronic invoicing through an authorised provider later) | Global CRMs rarely handle local rules |
| **Bilingual later** (English first, Spanish on request) | |

## 7. How we'll know it's working

| Signal | Target for the first clients |
| --- | --- |
| Time to a working CRM from a fresh portal | Under 10 minutes (template plus import) |
| Staff using it daily | At least 70% of seats in week 4 |
| Deals with a next step set | Over 80% (the Pipedrive discipline) |
| Emails landing on the right record (after email sync) | Over 90% automatically |
| Free-plan headroom per client | Under 60% of every daily limit; shown on Status |

## 8. Decisions only you can make

The full list of choices, with options and a recommendation for each, is the decision register in [09](09-how-we-build-it.md#3-the-decision-register-batches-0-to-6).

1. **Go ahead with batch 0**, including raising Oltrem's size budgets for the CRM modules.
2. **Evolve Records into objects in place** (recommended), or build a separate CRM module beside it.
3. **Which first client tests it beside Twenty.**
4. **WhatsApp and Mexican e-invoicing:** later differentiators, or early ones for the first client's market.

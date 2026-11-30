# Oltrem with everything on top: Workers Free vs Workers Paid

[Back to the index](README.md)

**The plan:** Oltrem plus everything discussed. That means a full CRM, two-way email and calendar, sequences, workflows, reports, a service desk, Jira-like projects, search and AI, all on Cloudflare, one account per client.

> [!IMPORTANT]
> **The damage, in one table**
>
> | | Workers Free | Workers Paid |
> | --- | --- | --- |
> | Hosting cost per client | **$0** | **$5 a month** for a typical client up to about 100 staff (usage above the included amounts is cents to a few dollars) |
> | Best for | 1 to about 30 staff | about 30 to 200+ staff, or years of email history |
> | Build effort (same code for both) | 2,130 to 3,140 hours, about 60% Claude | same |
> | Calendar time (you + 2 friends, part-time) | 7 to 10 months for everything; a sellable CRM in 5 to 6 | same |
> | Outside services required | Google and Microsoft APIs (free) for email and calendar | same |
> | The one big extra cost | Staff sign-in: Zero Trust is free to 50 people, then **$7 per person per month**, on either plan | same |
>
> Figures from Cloudflare's and Oracle's pages opened on 30 Nov 2026; capacity and hours are estimates, marked as such.

## 1. Allowances side by side (per client account)

| Service | What Oltrem uses it for | Workers Free | Workers Paid ($5/month) |
| --- | --- | --- | --- |
| Workers requests | Every page, save, API call, hook | 100,000 a day | 10 million a month, then $0.30 per million |
| CPU per request | All work in one request | **10 ms** | 30 s default, up to 5 min |
| CPU included | | n/a | 30 million CPU-ms a month, then $0.02 per million |
| Memory | | 128 MB | 128 MB |
| Subrequests per request | Calls to Google, Microsoft, D1, R2 | 50 | 10,000 |
| Cron triggers | Oltrem's tick | 5 per account | 1,000 |
| D1 database size | All CRM data | **500 MB** per database, 5 GB per account, 10 databases | **10 GB** per database, 5 GB included then $0.75 per GB-month |
| D1 rows read | Lists, searches, reports | 5 million a day | 25 billion a month |
| D1 rows written | Saves, timeline, audit, synced email | 100,000 a day | 50 million a month, then $1 per million |
| D1 queries per request | | 50 | 1,000 |
| D1 point-in-time restore | Undo a bad day | 7 days | 30 days |
| KV | Settings snapshot, sessions | 100,000 reads, 1,000 writes a day | 10 million reads, 1 million writes a month |
| R2 file storage | Files, email bodies, archives, backups | 10 GB, 1M writes, 10M reads a month (both plans), then $0.015 per GB-month | same |
| Queues | Email sync, imports, webhooks | 10,000 operations a day (about 3,300 messages) | 1 million a month, then $0.40 per million |
| Workflows | Multi-step automations, sequences | 10 ms CPU per step, 1,024 steps, 100 running at once | 30 s to 5 min per step, 10,000 steps, 50,000 running at once |
| Durable Objects | Live boards, two people on one deal | 100,000 requests a day, SQLite storage | 1 million requests a month included, then usage |
| Workers AI | Summaries, drafts, scoring | 10,000 neurons a day | the same 10,000 a day free, then $0.011 per 1,000 |
| Vectorize | AI search over notes and email | 5 million stored, 30 million queried dimensions a month | 10 million stored, 50 million queried included, then cents |
| Containers | Rare heavy jobs | Not available | Available |
| Zero Trust (staff sign-in) | Oltrem's door today | 50 people free, then $7 per person a month (separate product, same on both) | same |

## 2. To what extent: capacity per client (estimates)

Assumptions: a staff member makes about 2,500 requests on a working day, plus 20% background work; a CRM row is about 0.5 KB with indexes; a synced email keeps about 0.5 KB of details in D1 and its body (about 15 KB compressed) in R2, attachments left in the mailbox.

| Measure | Workers Free | Workers Paid | First limit hit |
| --- | --- | --- | --- |
| Staff using it daily | **about 30** | about 100 within the included requests; more at cents per million | Requests a day (Free); sign-in seats past 50 (both) |
| Records (contacts, companies, deals, activities together) | about 500,000 to 800,000 rows | about 15 to 20 million rows | Database size |
| Synced email kept in the database | about 12 to 18 months for 25 staff at 100 emails each a day, then archive to R2 | 15+ years | Database size |
| Email bodies in R2 | about 650,000 (10 GB) | same; then $0.15 per extra 10 GB a month | R2 storage |
| Emails synced a day | about 2,500 to 5,000, batched per mailbox | 100,000+ | Queue operations, rows written |
| Import in one day | about 60,000 to 80,000 rows (shares the 100,000 daily writes) | millions | Rows written |
| Contacts in sequences at once | a few thousand, run from a scheduled scan | tens of thousands | Rows read and written |
| AI search index | about 13,000 records at 384 dimensions | about 26,000 included, then about $0.20 a month per million more | Stored dimensions |
| AI summaries a day | small: tens to a couple of hundred with a small model (rough estimate) | same free amount, then pay per use | Neurons |
| Live board viewers | dozens | hundreds | Durable Object requests |
| Point-in-time restore | 7 days back | 30 days back | Plan |

### Which limit a growing client hits first

```mermaid
flowchart LR
    A[5 staff<br/>Free, no limits near] --> B[25 staff<br/>Free: watch rows read<br/>and database size]
    B --> C[~30 to 40 staff<br/>Free runs out of<br/>requests a day]
    C --> D[Move to Paid, $5]
    D --> E[50 staff<br/>Zero Trust seats:<br/>$7 per extra person]
    E --> F[100+ staff<br/>Paid usage: a few dollars;<br/>seats dominate the cost]
```

## 3. Every feature: what you get on each plan

| Feature | On Workers Free | On Workers Paid | Dropped or limited on Free |
| --- | --- | --- | --- |
| Companies, people, deals, timeline | Full | Full | None |
| Views, filters, bulk edit | Full; bulk edits run in batches of a few hundred | Full; thousands at once | Instant edits to very large selections |
| Search | Full-text over everything | Same | None |
| Imports | Split into background chunks; big files take a few days | One run, minutes | Same-day import of large files (over ~80,000 rows) |
| Two-way email (Gmail, Outlook) | Recent mail (e.g. the last 90 days on connect), then live; old metadata archived to R2 after about a year | Years of history kept live | Full history import; keeping years of email in the database |
| Calendar sync, booking page | Full | Full | None |
| Sequences | Run by a scheduled scan; a few thousand contacts at once | Tens of thousands | Very large sequences |
| Multi-step workflows | Each step under 10 ms; heavy steps split | Steps up to minutes | Heavy single steps (big transforms, long code) |
| Reports and dashboards | Pre-computed totals, refreshed on a schedule | Pre-computed, plus live reports over large data | Live reports over hundreds of thousands of rows |
| PDFs (quotes, invoices) | Made in the browser | Made on the server too | Server-made PDFs |
| Service desk | Full for a small team | Full | None for up to about 30 agents |
| Projects (Jira-like) | Full for small teams; live boards | Full | Very large boards (thousands of open issues at once) |
| AI helpers | A small daily allowance | Same free amount, then pay per use | Daily AI on every email |
| AI search | About 13,000 records | Larger, for cents | AI search over a big history |
| Public API and webhooks | Within 100,000 requests a day | High volume | Heavy integrations |
| Backups | Nightly to R2, 7-day point-in-time restore | 30-day restore | Restores older than 7 days (nightly copies still cover it) |

## 4. What must be dropped

**On Workers Free (all fixable by moving that client to Paid):**

- Clients over about 30 daily staff.
- Live reports over large data: every chart is a pre-computed total.
- Same-day imports of big files, and full email history on connect.
- Heavy single steps in workflows (anything over 10 ms of CPU).
- Keeping years of email in the database: older items archive to R2.
- Server-made PDFs: they are made in the browser.

**On both plans (the edge of the whole design):**

- Ready-made apps (Twenty, Odoo): they can't run on Workers.
- An app marketplace, CPQ pricing engines, field service with route planning.
- Analytics over many millions of rows (connect the client's own warehouse instead).
- Running each client's own custom code inside their portal (that needs Workers for Platforms, a separate paid product).
- Native phone apps: an installable web app instead.
- Calling and SMS without an outside service (Twilio or WhatsApp's API).
- Certifications such as SOC 2 or HIPAA: an audit process, not code.

## 5. Best cases

| Client profile | Plan | Monthly hosting | Why |
| --- | --- | --- | --- |
| 1 to 10 staff, a small sales team | Free | $0 | Far inside every limit |
| 10 to 30 staff with email sync | Free | $0 | Fits with batching and archiving |
| 30 to 50 staff, or heavy imports and email | Paid | $5 | Requests and database room |
| 50 to 100 staff | Paid | $5 plus about $7 for each person past 50 (up to about $355) | Sign-in seats dominate |
| 100+ staff | Paid | $5 to $10 plus seats | Consider building Oltrem's own staff sign-in (below) |

> [!TIP]
> **Staff sign-in is the hidden cost.** Oltrem's staff door is Cloudflare Access today, free for 50 people. Oltrem already signs *customers* in with an emailed code. Extending that to staff, with passkeys and the same audit trail, is an estimated **60 to 100 hours** of security-sensitive work. It would remove the $7 per person past 50 on both plans. Build it only when the first client over 50 staff signs.

## 6. Cost at scale (hosting only, your side)

Each client runs in its own Cloudflare account, so hosting is the client's own bill, passed through in the price.

| Your client base | Free clients | Paid clients | Total hosting a month |
| --- | --- | --- | --- |
| 10 small clients | 10 | 0 | $0 |
| 30 clients, 5 bigger ones | 25 | 5 | about $25 |
| 100 clients, 20 bigger ones | 80 | 20 | about $100 to $150 |

None of it is shared. A busy client never slows down or costs the others anything.

## 7. Slide-ready summary

1. **One codebase, two plans.** Every feature runs on Workers Free; Paid only lifts the ceilings.
2. **$0 for small businesses** (up to about 30 staff); **$5 a month** for bigger ones.
3. **Each client in its own Cloudflare account:** their data, their limits, their bill.
4. **Build: 2,130 to 3,140 hours** for everything, a sellable CRM after about 1,260 to 1,850 (estimates).
5. **What we don't do:** host ready-made apps, enterprise analytics, marketplaces or certifications.
6. **The one cost to plan for:** staff sign-in past 50 people, or about 60 to 100 hours to build our own.

## Sources

- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [R2 pricing](https://developers.cloudflare.com/r2/pricing/), [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/), [Workflows limits](https://developers.cloudflare.com/workflows/reference/limits/), [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/)
- [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/), [Vectorize pricing](https://developers.cloudflare.com/vectorize/platform/pricing/)
- [Cloudflare Zero Trust plans](https://www.cloudflare.com/plans/zero-trust-services/)
- Oltrem's door (Cloudflare Access): the oltrem-admin repository, `docs/architecture.md`, main on 28 Nov 2026
- KV figures are from general knowledge, not an opened page. Every capacity figure in section 2 is an estimate from the stated assumptions.

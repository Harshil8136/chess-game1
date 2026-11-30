# CRM, Oltrem and hosting: research pack (30 Nov 2026)

> [!NOTE]
> This folder answers the questions asked on 29 and 30 November 2026 about the CRM trial, Twenty, a custom CRM inside Oltrem, and where to host it all. It is written by hand and lives outside `synced-docs/`, so no docs sync overwrites it. This repository is **public**, so these files hold no hostnames, account ids, client names or secrets.

## The answers in one table

| Question | Short answer | Read |
| --- | --- | --- |
| Did the CRM People tool change the CRMs' own code? | No. It is a separate helper next to each CRM, talking to it from the outside | [01](01-questions-and-answers.md#q4) |
| Will updating a CRM to its developers' latest version break it? | No for the CRM. At worst one helper action fails until the helper is fixed | [01](01-questions-and-answers.md#q4) |
| How do we keep Twenty updatable while adding custom code? | Never fork it; customise through settings, workflows, API and webhooks; staging copy first | [02](02-twenty-staying-updatable.md) |
| Can Twenty run fully on Cloudflare's free plan? | No. It needs an always-on Node server, PostgreSQL and Redis | [02](02-twenty-staying-updatable.md#can-twenty-run-on-cloudflare) |
| Should we build our own full custom CRM? | Not from scratch. Use Twenty now; if custom, build it as Oltrem modules | [03](03-oltrem-crm-feasibility.md) |
| Can Oltrem sell CRM, Salesforce-like and Jira-like features on Cloudflare? | Yes for CRM, partly for Jira, no for all of Salesforce | [03](03-oltrem-crm-feasibility.md) |
| Where should Oltrem start to match Salesforce, HubSpot, Jira and Twenty? | With an object engine (Records upgraded: relations, views, timeline, record access); six batches, about 415 to 595 hours, then email sync | [08](08-where-to-start.md) |
| Which ONE stack: Cloudflare Free, Workers Paid or Oracle OCI? | Oltrem CRM: Cloudflare Free, moving a client to Paid only on a trigger. Twenty: Oracle OCI. AWS is not a cheaper fourth choice | [06](06-choose-one-stack.md) |
| Oltrem with everything on top: what's the damage on Free and on Paid? | $0 per client up to about 30 staff on Free, $5 a month on Paid; 2,130 to 3,140 build hours; staff sign-in past 50 people is the one big extra cost | [07](07-oltrem-everything-free-vs-paid.md) |
| How do we build it so you approve every choice and Claude does the work? | You answer decision cards per batch (D-01 to D-23, each with a recommendation); Claude writes the code, tests and docs, runs the full check and pushes; you phone-test | [09](09-how-we-build-it.md) |
| Cloudflare Free vs Workers Paid ($5) vs a VPS: the numbers | Free fits small clients; $5 removes the CPU and database ceilings; a VPS runs ready-made apps like Twenty | [04](04-hosting-compared.md) |
| Host everything on a VPS: what's the best way? | Containers per app, Cloudflare Tunnel and Access in front, backups to R2 | [04](04-hosting-compared.md#hosting-the-whole-thing-on-a-vps) |
| Can we get a new free Oracle (OCI) server? | Not a second free account for the same person; the free compute is one 2 OCPU / 12 GB pool, already in use | [05](05-oracle-oci-free-tier.md) |

## How the pieces fit

```mermaid
flowchart LR
    U[Staff and customers<br/>phone or computer] --> CF[Cloudflare edge<br/>DNS, WAF, Zero Trust Access]
    CF --> OW[Oltrem portal<br/>one Worker per client<br/>D1, R2, Queues, Workflows]
    CF --> T[Cloudflare Tunnel]
    T --> VPS[VPS<br/>Twenty CRM + Postgres + Redis<br/>official image, unchanged]
    OW -- public API and webhooks --> VPS
    CW[Custom connectors<br/>Cloudflare Workers, free] -- public API --> VPS
    VPS -- nightly backup --> R2[(R2 bucket<br/>10 GB free)]
```

## Files

| File | What it covers |
| --- | --- |
| [01-questions-and-answers.md](01-questions-and-answers.md) | Every question asked, with the answer given and the reasoning |
| [02-twenty-staying-updatable.md](02-twenty-staying-updatable.md) | How to customise Twenty and still take every update; why Twenty can't run on Cloudflare alone |
| [03-oltrem-crm-feasibility.md](03-oltrem-crm-feasibility.md) | What Oltrem has, the full CRM / Salesforce / Jira feature map, hours, phases, risks |
| [04-hosting-compared.md](04-hosting-compared.md) | Cloudflare Free vs Workers Paid vs VPS: metrics, limits, pros and cons, what to accept and drop |
| [05-oracle-oci-free-tier.md](05-oracle-oci-free-tier.md) | Oracle's Always Free compute today, its rules, and a second server |
| [06-choose-one-stack.md](06-choose-one-stack.md) | The decision: which one stack under which conditions, and AWS's free tier if none fits |
| [07-oltrem-everything-free-vs-paid.md](07-oltrem-everything-free-vs-paid.md) | Oltrem with every feature discussed: allowances, capacity, what each plan gets and drops, best cases, cost at scale, slide summary |
| [08-where-to-start.md](08-where-to-start.md) | Where to start: what the best CRMs are built on, Records today, the engine's design, the first six batches, where Oltrem can win |
| [09-how-we-build-it.md](09-how-we-build-it.md) | How we build it: the approve-then-build loop, what never happens without a yes, the decision register for batches 0 to 6 |

## How sure each kind of fact is

| Kind of fact | Source | Confidence |
| --- | --- | --- |
| Cloudflare and Oracle limits and prices | Their official pages, opened 30 Nov 2026 (linked in each file) | High; prices change, so recheck before quoting a client |
| Oltrem's modules | The oltrem-admin repository, main on 28 Nov 2026 | High |
| Hours and calendar time | Estimates from the feature list, not measured | Medium; use as a range |
| Salesforce, HubSpot, Jira scope | General product knowledge; their pages were not opened | Medium |

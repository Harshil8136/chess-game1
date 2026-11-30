# Questions and answers, 29 to 30 Nov 2026

[Back to the index](README.md)

Each question is quoted as asked, then the answer given and why. Earlier questions in the day were build requests; they are listed briefly with what shipped.

## Contents

- [Q1. The console's top section moves when a pop-up opens](#q1)
- [Q2. More manage options for CRM People](#q2)
- [Q3. Better look for CRM People](#q3)
- [Q4. Tool or codebase change? Will CRM updates break it?](#q4)
- [Q5. Twenty: many users, custom code and connectors, staying updatable](#q5)
- [Q6. Twenty fully on Cloudflare's free plan?](#q6)
- [Q7. Our own full custom CRM?](#q7)
- [Q8. Oltrem with every CRM, Salesforce and Jira feature?](#q8)
- [Q9. This research pack: metrics, VPS, Oracle](#q9)

<a id="q1"></a>
## Q1. The console's top section moves when a pop-up opens

> "Whole top section part changes space and positioning with the open popup thing for all pages and sections"

**Done.** Two causes, two fixes, both live:

1. The section launcher in the top bar changed width with each page's name. It now has one fixed width on screens 768 px and wider.
2. Opening a pop-up scrolled the page behind it inside the admin frame. Pop-ups now remember and restore every scroll position around them.

<a id="q2"></a>
## Q2. More manage options for CRM People

> "Can you improve manage options for CRM PEOPLE, give more access and feature to me for this crms?"

**Done in two batches** (your pick: "Both, in two batches").

| Batch | What you can do now |
| --- | --- |
| 1. Everyday tools | One "Everyone" tab across all four CRMs; a sheet per person; edit name and email; set a typed or generated password; add one person to several CRMs at once with one shared password; see each CRM's built-in admin sign-in |
| 2. Access roles | Odoo: sales levels (none, own, all, manager). EspoCRM: Sales rep, Manager, Read only, made in one press. Twenty: its own roles. Monica: none (it has no roles) |

A fix followed: EspoCRM's Sales rep could not create records until the person was in a team. Giving that role now also puts the person in a "Sales" team, checked with a throwaway account.

<a id="q3"></a>
## Q3. Better look for CRM People

> "Please change and improve uiux and visual of how all looks there"

**Done with batch 1:** tabs with counts, person rows with initials and role badges, a sheet per person, plain confirmations before anything risky.

<a id="q4"></a>
## Q4. Tool or codebase change? Will CRM updates break it?

> "did you made a tool for people management based on their code and architecture or did you like made codebase level changes? and will this affect if we update CRMs codebase to latest version"

**A separate tool. No CRM's own code was changed.** Each CRM runs its developers' official image, and a small helper container sits beside it.

```mermaid
flowchart LR
    C[Console: CRM People page] -->|signed request| H[People helper<br/>our code, own container]
    H -->|public REST API| E[EspoCRM]
    H -->|public JSON-RPC| O[Odoo]
    H -->|admin GraphQL + 1 database write| T[Twenty]
    H -->|small PHP script on its database| M[Monica]
```

| CRM | How the helper talks to it | Risk after a CRM update | If it breaks |
| --- | --- | --- | --- |
| Odoo | Public, documented JSON-RPC | Low | Fix the helper only |
| EspoCRM | Public, documented REST API | Low | Fix the helper only |
| Twenty | Its admin GraphQL API for roles; one direct database write to rename a person (no API exists for it) | Medium | Fix the helper only; the CRM keeps working |
| Monica | A small script against its database | Medium | Fix the helper only |

**Worst case:** one action on the People page shows an error until the helper is updated. The CRMs themselves are never at risk from the helper.

<a id="q5"></a>
## Q5. Twenty: many users, custom code and connectors, staying updatable

> "what do you recommend to ensure that we can always update to all future applicable updates as well from twentys devs"

**Never fork or edit Twenty's code.** Every customisation goes through Twenty's own extension points or sits outside it. Full plan: [02-twenty-staying-updatable.md](02-twenty-staying-updatable.md).

<a id="q6"></a>
## Q6. Twenty fully on Cloudflare's free plan?

> "is it possible to have twenty CRM fully Cloudflare FREE tier made?"

**No, not without rewriting Twenty, which ends its updates.** Twenty needs an always-on Node server, a background worker, PostgreSQL and Redis. A free Worker gets 10 ms of CPU per request and no always-on process, and Cloudflare's database (D1) is SQLite. **Instead:** Twenty on the server, Cloudflare free in front, custom connectors on free Workers, backups to R2. Details: [02](02-twenty-staying-updatable.md#can-twenty-run-on-cloudflare).

<a id="q7"></a>
## Q7. Our own full custom CRM?

> "I was request to have our own FULL custom CRM. do you recommend it?"

**Not from scratch, at least not first.** The basics take weeks, but the long tail takes years: email and calendar sync, imports and duplicate merging, record-level permissions, reports, workflows, a good phone view. Recommended:

1. The client goes live on Twenty now and earns value immediately.
2. Note which Twenty features they actually use.
3. If custom is worth it, build exactly that list as Oltrem modules, which already have sign-in, permissions, audit, mail, files and backups. Move their data through Twenty's API.

<a id="q8"></a>
## Q8. Oltrem with every CRM, Salesforce and Jira feature?

> "if I were to sell oltrem and all CRM features like Twenty and all other CRMS provide currently, is it possible under our current cloudflare stack? and how much dev hours, claude hours ..."

**Yes for a CRM, partly for Jira, no for all of Salesforce.** A sellable CRM is about 1,260 to 1,850 hours of total effort (about 60% Claude). The CRM, a service desk and Jira-like projects together come to about 2,100 to 3,100 hours. Full breakdown: [03-oltrem-crm-feasibility.md](03-oltrem-crm-feasibility.md).

<a id="q9"></a>
## Q9. This research pack: metrics, VPS, Oracle

> "Cloudflare FREE tier - worker paid $5 ... if we go with a VPS and host whole thing there whats best way ... getting a new instance of FREE tier oracle VPS OCI?"

See [04-hosting-compared.md](04-hosting-compared.md) and [05-oracle-oci-free-tier.md](05-oracle-oci-free-tier.md).

# Twenty: customise it and still take every update

[Back to the index](README.md)

**Rule one: never fork or edit Twenty's source code.** A fork means merging every Twenty release by hand, forever, and it usually ends with the fork falling behind. Everything custom goes through Twenty's own extension points, or runs outside Twenty and talks to it through its public API.

## Where each kind of customisation goes

```mermaid
flowchart TB
    subgraph Inside["Inside Twenty, as settings (carried across updates)"]
        DM[Data model<br/>custom objects and fields]
        V[Views, pipelines,<br/>record page layouts]
        R[Roles and permissions]
        W[Workflows<br/>incl. code steps]
    end
    subgraph Outside["Outside Twenty, our code (talks only to the public API)"]
        C1[Connector Workers<br/>Cloudflare, free]
        C2[Services on the server<br/>own container]
        H[CRM People helper]
    end
    Outside -- REST / GraphQL API key --> API[Twenty public API]
    API -- webhooks --> Outside
    API --- Inside
    IMG[Official Twenty image<br/>pinned version] --- Inside
```

| Need | Put it here | Survives Twenty updates? |
| --- | --- | --- |
| New record types (for example Bookings, Properties) and fields | Twenty settings: Data model | Yes; Twenty migrates it |
| Pipelines, boards, saved views, page layouts | Twenty settings | Yes |
| Who sees and edits what | Twenty roles | Yes |
| Simple automations ("when a deal is won, create a task") | Twenty Workflows | Yes, as long as the workflow steps exist |
| Custom logic in an automation | A Workflow code step | Mostly; recheck after major releases |
| Connectors to other systems (accounting, WhatsApp, website, payments) | A separate Cloudflare Worker or server container using Twenty's API and webhooks | Yes, while the public API keeps its shape |
| A screen Twenty doesn't have | An Oltrem page or a small separate web app reading Twenty's API | Yes |
| Changing how Twenty's own screens behave | **Not possible without a fork.** Ask Twenty upstream, or build the screen outside | n/a |

## How to update safely

```mermaid
flowchart LR
    A[New Twenty release] --> B[Read its release notes]
    B --> C[Back up Postgres<br/>to R2]
    C --> D[Update the staging copy<br/>one version at a time]
    D --> E{Our checks pass?<br/>helper, connectors, workflows}
    E -- yes --> F[Update production<br/>change the image tag]
    E -- no --> G[Fix our code<br/>never Twenty's]
    G --> D
    F --> H[Keep the old tag<br/>for a quick rollback]
```

1. **Pin the image version** in the server manifest. Updating means changing one version number.
2. **Back up first.** Twenty runs its own database migrations on start; a backup is the rollback path.
3. **Go one version at a time**, as Twenty's self-hosting upgrade notes ask, rather than jumping several versions.
4. **Staging copy first.** A second, empty-ish Twenty on the server takes the update a day before production.
5. **An after-update check** calls every API our helper and connectors use, so a breaking change shows up at once.
6. **Keep every customisation as a script** in a repository (objects, fields, roles, workflows), so a fresh Twenty can be rebuilt and we know exactly what was added.

## What our current helper relies on in Twenty

| Action | How | Risk | Better option |
| --- | --- | --- | --- |
| List people, invite, remove | Twenty's API | Low | None needed |
| Change a role | Twenty's admin GraphQL (`updateWorkspaceMemberRole`) | Medium: an admin API can change | Recheck after each release |
| Rename a person | A direct database write, because Twenty has no API for it | Medium to high | Move to an API if Twenty adds one; until then, test after each update |

<a id="can-twenty-run-on-cloudflare"></a>
## Can Twenty run on Cloudflare alone?

**No, not without a rewrite, and a rewrite ends Twenty's updates.**

| Twenty needs | Cloudflare free offers | Fit |
| --- | --- | --- |
| An always-on Node.js server (about 1 to 2 GB memory, our estimate) | Workers: 10 ms CPU per request, 128 MB memory, nothing always on | No |
| A background worker (email sync, workflows) | Queues and Workflows, but they run Worker code, not Twenty's | No |
| PostgreSQL | D1 is SQLite; Hyperdrive only connects to a Postgres hosted elsewhere | No |
| Redis | No Redis; KV and Durable Objects work differently | No |
| Run Twenty's container image | Cloudflare Containers can, but only on the paid Workers plan, and containers sleep when idle | Paid, and a poor fit for background jobs |

| Option | Monthly cost | Keeps Twenty updatable? | Verdict |
| --- | --- | --- | --- |
| Twenty on the current server, Cloudflare free in front | $0 | Yes | **Recommended** |
| Cloudflare Containers + outside Postgres + outside Redis | $5 plus container time, plus database costs | Yes | More cost and moving parts for no gain |
| Rewrite Twenty for Workers and D1 | $0 to run, months to build | No | Not recommended |

What *does* run on Cloudflare's free plan, around Twenty: the tunnel, Zero Trust sign-in (free to 50 users), DNS and firewall, caching of Twenty's static files, every custom connector as a Worker, and backups in R2 (10 GB free).

Sources: [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Cloudflare Zero Trust plans](https://www.cloudflare.com/plans/zero-trust-services/), [Twenty user guide](https://docs.twenty.com/user-guide/introduction).

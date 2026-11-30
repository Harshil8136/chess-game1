# Hosting compared: Cloudflare Free, Workers Paid ($5) and a VPS

[Back to the index](README.md)

> [!NOTE]
> To pick **one** stack by conditions, see [06-choose-one-stack.md](06-choose-one-stack.md). This file holds the numbers behind that choice.

**If mixing is allowed, a hybrid works best.**

- Oltrem and every custom connector stay on Cloudflare, on the free plan per client account. Move a client to Workers Paid ($5 a month) only when that client outgrows it.
- Off-the-shelf apps that need a real server (Twenty, Odoo, Postgres) live on the VPS, behind Cloudflare Tunnel and Zero Trust.

Putting *everything* on a VPS gives up what makes Oltrem cheap to run and to sell.

```mermaid
flowchart TB
    Q1{Is it our own code,<br/>written for Workers?} -- yes --> Q2{Fits 10 ms CPU,<br/>500 MB database?}
    Q2 -- yes --> F[Cloudflare Free<br/>$0 per client]
    Q2 -- no --> P[Workers Paid<br/>$5 per client account]
    Q1 -- no: an off-the-shelf app<br/>needing Node, Postgres, Redis --> V[VPS behind<br/>Cloudflare Tunnel + Access]
```

## 1. The numbers side by side

All Cloudflare figures are per account, from Cloudflare's docs on 30 Nov 2026. Oracle figures are from Oracle's docs the same day.

| Metric | Cloudflare Free | Workers Paid ($5/month) | VPS: Oracle Always Free |
| --- | --- | --- | --- |
| Monthly cost | $0 | $5, then usage | $0 |
| Requests | 100,000 a day | 10 million a month, then $0.30 per million | Whatever the server handles |
| CPU per request | **10 ms** | 30 s default, up to 5 min | No limit |
| CPU included | n/a | 30 million CPU-ms a month, then $0.02 per million | 2 OCPUs (Arm), always on |
| Memory | 128 MB per isolate | 128 MB per isolate | **12 GB** total |
| Subrequests per request | 50 | 10,000 | No limit |
| Cron triggers | 5 per account | 1,000 | Unlimited (systemd timers) |
| SQL database | D1: **500 MB per database**, 5 GB per account, 10 databases | D1: 10 GB per database, 5 GB included then $0.75 per GB-month | PostgreSQL or anything, limited by disk |
| Database reads and writes | 5 million rows read, 100,000 written a day | 25 billion read, 50 million written a month included | No metering |
| Database queries per request | 50 | 1,000 | No limit |
| Key-value (KV) | 100,000 reads, 1,000 writes a day, 1 GB | 10 million reads, 1 million writes a month, 1 GB | Redis, in memory |
| File storage | R2: 10 GB, 1M writes, 10M reads a month (same on both plans, then paid) | Same, then $0.015 per GB-month | **200 GB** block storage total |
| Queues | 10,000 operations a day | 1 million a month, then $0.40 per million | Any queue you run |
| Workflows (long jobs in steps) | 10 ms CPU per step, 1,024 steps, 100 running at once | 30 s to 5 min per step, 10,000 steps | Any job runner |
| Containers | Not available | Available (paid plan only) | Podman or Docker, unlimited |
| Workers AI | 10,000 neurons a day | Same free amount, then $0.011 per 1,000 | Whatever 2 Arm cores can run (slow for AI) |
| Staff sign-in (Zero Trust) | 50 users free, then $7 per user | Same (separate product) | Same, when put behind Cloudflare |
| Locations | Global edge (300+ cities) | Global edge | **One** region |
| Scaling | Automatic | Automatic | Manual: a bigger server |
| Who patches the OS and runtime | Cloudflare | Cloudflare | **You** |
| Single point of failure | No | No | **Yes**: one server |
| Can run Twenty, Odoo, Postgres | No | Only through Containers plus outside databases | Yes |

### What $5 actually buys a CRM client

A client with 25 staff making about 3,000 requests each per working day sends about 1.6 to 2.3 million requests a month, well under the 10 million included. At 5 ms of CPU each, that is about 11 million CPU-ms, under the 30 million included. **So the bill stays at a flat $5** unless the client is much bigger. What changes is the ceilings: 30 s instead of 10 ms per request, 10 GB instead of 500 MB per database, and 1,000 instead of 50 queries per request.

## 2. Each option: pros, cons, accept, drop

### Option A: Cloudflare Free only (Oltrem today)

| Pros | Cons |
| --- | --- |
| $0 per client, forever, and each client's limits are its own | Every screen must stay under 10 ms of CPU |
| No servers to patch; Cloudflare handles security | 500 MB per database caps how much history a client keeps |
| Global and fast everywhere; scales by itself | Heavy work (big imports, PDFs, reports) must be split into small steps |
| Each client isolated in its own account | Tied to Cloudflare's APIs (D1, R2, Queues) |

| You must accept | You must drop |
| --- | --- |
| Pre-computed reports, never computed per request | Off-the-shelf apps (Twenty, Odoo, EspoCRM) |
| Old history archived from D1 to R2 | Long-running jobs over 10 ms per step |
| 1,000 KV writes a day: counters in D1, not KV | Heavy work like virus scanning or reading whole emails |
| About 5 cron triggers: one scheduler fanning out jobs | Clients over 50 staff without paying Zero Trust |

**Best case:** a small business (1 to 25 staff) on Oltrem with the CRM modules, paying you for the service while hosting costs nothing.

### Option B: Workers Paid, $5 a month per client account

| Pros | Cons |
| --- | --- |
| Same code, same design, but the CPU and database ceilings lift | $5 a month per client account ($60 a year), plus any usage above the included amounts |
| 30 s to 5 min of CPU: imports, PDFs and reports in one go | Breaks the "free forever" principle; needs a card on each client account |
| D1 up to 10 GB per database | Costs can grow with usage; set a spending limit |
| Containers become possible for one-off heavy tasks | Still not a home for Twenty-style apps (Containers sleep, no managed Postgres) |

| You must accept | You must drop |
| --- | --- |
| A monthly bill per client (pass it on in the price) | Nothing technical |
| Watching usage and a spending limit | The "$0 forever" sales line, for that client |

**Best case:** a bigger or busier client (25 to 200 staff, years of history) on the same Oltrem code. Switch one client at a time, only when its Status page shows it near the free limits.

### Option C: everything on a VPS

| Pros | Cons |
| --- | --- |
| Runs anything: Twenty, Odoo, Postgres, Redis, long jobs | You patch, monitor and back up the operating system and every app |
| No per-request limits; 12 GB of memory on Oracle's free tier | One server in one region: if it is down, everything is down |
| Predictable cost ($0 on Oracle free) | Scaling means a bigger server and a migration |
| Data in one place you control | Oracle can reclaim idle free servers and limits one free account per person |
| | Every client shares one server unless you buy more |

| You must accept | You must drop |
| --- | --- |
| Operations work every week (updates, disk, backups, alerts) | Cloudflare's global edge speed for the app itself |
| Arm-only container images on Oracle's free shape | Automatic scaling and zero-maintenance hosting |
| Capacity planning: the 12 GB fills up | Per-client account isolation (clients share a server) |
| A tested restore plan | The ability to sell "runs on your own account at $0" |

**Best case:** off-the-shelf software that needs a real server, for a handful of clients.

### Option D: hybrid (recommended)

| Part | Where | Why |
| --- | --- | --- |
| Oltrem portal and CRM modules | Cloudflare Free per client; Paid for big clients | $0, global, isolated per client |
| Custom connectors (WhatsApp, payments, website, accounting) | Cloudflare Workers | Free and close to the API they call |
| Twenty (or another off-the-shelf app) | VPS, official image, pinned version | It needs Node, Postgres and Redis |
| Sign-in, DNS, firewall, tunnel | Cloudflare free | No open ports on the server |
| Backups | R2, encrypted | Off the server, 10 GB free |

<a id="hosting-the-whole-thing-on-a-vps"></a>
## 3. Hosting the whole thing on a VPS: the best way

If a client or an app must live on a server, this is the setup that keeps it safe and updatable. It is what the current server already does for the CRM trial.

```mermaid
flowchart LR
    I[Internet] --> CF[Cloudflare<br/>DNS, WAF, Access sign-in]
    CF --> TUN[Cloudflare Tunnel<br/>no open inbound ports]
    subgraph VPS[VPS]
        TUN --> RP[Reverse proxy]
        RP --> A1[App group: Twenty<br/>server + worker + Postgres + Redis<br/>own folder, own memory cap]
        RP --> A2[App group: another app<br/>fully separate]
        AG[Host agent<br/>health, logs, updates]
        BK[Backup job<br/>encrypted]
    end
    BK --> R2[(Cloudflare R2)]
    AG --> CON[Admin console]
```

1. **One app group per app.** Each app gets its own containers, database, cache and folder, with memory and CPU caps, so removing one never touches the others.
2. **No open ports.** Cloudflare Tunnel makes an outbound connection; the firewall allows no inbound web traffic. Zero Trust Access asks for sign-in before anyone reaches the app.
3. **Official images, pinned versions.** Update by changing a version number, staging copy first, old version kept for rollback.
4. **Backups off the server.** Nightly database dumps, encrypted, to R2. Test a restore every month; a backup never restored is a hope, not a backup.
5. **Automatic operating-system security updates**, with reboots in a quiet window.
6. **Health checks and alerts.** Each app answers a health check; failures alert you before clients notice.
7. **Leave headroom.** Keep about a quarter of memory free; on Oracle's free shape that means about 9 GB for apps.

### Would Oltrem itself run on a VPS?

Technically yes: Cloudflare's runtime (`workerd`) is open source and runs Worker code anywhere. But D1, R2, Queues and Workflows would each need a replacement (a SQLite file, S3-style storage, a queue), and every client would share one server. **Not recommended:** it turns a $0, zero-maintenance, per-client product into a server you run for everyone.

### Rough memory budget on a 12 GB server (estimates)

| Use | Memory |
| --- | --- |
| Operating system, agent, proxy, tunnel | about 1.5 GB |
| Twenty: server and worker | about 1.5 to 2.5 GB |
| Twenty: Postgres | about 1 GB |
| Twenty: Redis | about 0.3 GB |
| **Twenty in total** | **about 3 to 4 GB** |
| Left for other apps and headroom | about 6 to 7 GB |

Once the trial ends and the three CRMs not chosen are removed, Twenty fits comfortably.

## Sources

- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/) and [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Cloudflare D1 limits](https://developers.cloudflare.com/d1/platform/limits/) and [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/), [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/), [Workflows limits](https://developers.cloudflare.com/workflows/reference/limits/), [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/), [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- [Cloudflare Zero Trust plans](https://www.cloudflare.com/plans/zero-trust-services/)
- [Oracle Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
- KV figures and Twenty's memory use are from general knowledge, not opened pages; recheck before quoting.

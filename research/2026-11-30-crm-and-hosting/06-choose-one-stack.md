# Choose one stack: Cloudflare Free, Workers Paid or Oracle OCI

[Back to the index](README.md)

**One question decides it: are we running Twenty, or building the CRM inside Oltrem?**

- **Oltrem CRM (our own code): Cloudflare Free.** Switch a client to **Workers Paid** only when one of its triggers below fires.
- **Twenty (or any ready-made CRM): Oracle OCI.** It is the only one of the three that can run it.
- **AWS is not a fourth choice.** Its free plan closes after 6 months, and it has no always-free server or SQL database.

```mermaid
flowchart TB
    S([Start]) --> Q1{Our own code, written<br/>for Cloudflare Workers?<br/>e.g. Oltrem CRM}
    Q1 -- No: ready-made app<br/>Twenty, Odoo, EspoCRM --> Q4{Fits in 2 OCPU / 12 GB,<br/>one region OK,<br/>we can run a server?}
    Q4 -- Yes --> OCI[Oracle OCI Always Free]
    Q4 -- No --> OTHER[Another stack:<br/>paid VPS or managed cloud]
    Q1 -- Yes --> Q2{Any Paid trigger?<br/>see the table}
    Q2 -- No --> FREE[Cloudflare Free]
    Q2 -- Yes --> Q3{Client pays<br/>at least $5 a month?}
    Q3 -- Yes --> PAID[Cloudflare Workers Paid]
    Q3 -- No --> FIX[Stay Free: archive to R2,<br/>pre-compute, split jobs]
```

## The conditions

### Pick Cloudflare Free when ALL of these are true

| Condition | Threshold | Why |
| --- | --- | --- |
| The code is ours and written for Workers | Oltrem and its modules | Ready-made apps can't run on Workers |
| Every request finishes its work in under 10 ms of CPU | Screens, saves, API calls | The hard per-request limit |
| The client's database stays under about 400 MB | 500 MB is the hard cap per database; keep a margin | D1's free limit |
| Under 100,000 requests a day | About 30 busy staff | Workers' daily free limit |
| 50 or fewer staff sign in | Zero Trust is free to 50 users | The 51st costs $7 a month |
| No always-on process is needed | Background work fits in Queues and Workflows steps | Workers don't run continuously |
| Budget is $0 | | The selling point: "runs on your own account at $0" |

**Why choose it:** $0 per client forever, no servers to patch, fast everywhere, each client isolated in its own account, and Oltrem already runs this way.
**What you accept:** designing every feature around 10 ms and 500 MB.
**What you drop:** ready-made apps like Twenty, long single jobs, heavy processing.

### Switch a client to Workers Paid ($5 a month) when ANY of these is true

| Trigger | Free limit it breaks | Paid gives |
| --- | --- | --- |
| The database passes about 400 MB | 500 MB per database | 10 GB per database |
| A feature needs over 10 ms of CPU in one go (big imports, PDFs, live reports) | 10 ms per request | 30 s default, up to 5 min |
| Over 100,000 requests a day | 100,000 a day | 10 million a month included |
| A page needs over 50 database queries | 50 per request | 1,000 per request |
| Queues traffic over 10,000 operations a day (big email syncs) | 10,000 a day | 1 million a month included |
| More than 5 scheduled jobs needed | 5 cron triggers | 1,000 |
| An occasional heavy task needs a container | No Containers | Containers available |

**Why choose it:** the same Oltrem code with the ceilings lifted, for a flat $5 for a typical small client.
**What you accept:** $5 a month per client account, a card on that account, and a spending limit to watch.
**What you drop:** the "$0 forever" line for that client. Nothing technical.

> [!TIP]
> Paid is per client account, so it is never all-or-nothing. Keep every client on Free and move only the one that hits a trigger, passing the $5 into its price.

### Pick Oracle OCI (Always Free) when ALL of these are true

| Condition | Threshold | Why |
| --- | --- | --- |
| The software is ready-made and needs a real server | Node, PHP, Postgres, Redis, always-on workers (Twenty, Odoo) | Only a server can run it unchanged |
| It fits the free pool | 2 OCPUs (Arm) and 12 GB of memory, 200 GB disk, in total | Oracle's Always Free allowance |
| The software has Arm (ARM64) images | Twenty does | The free shape is Arm only |
| One region and one server are acceptable | No automatic failover | A single point of failure |
| Someone looks after the server | Updates, backups, monitoring (our host agent and console do most of it) | Nobody else patches it |
| Usage keeps memory above 20% | A running CRM does | Oracle reclaims idle free servers |

**Why choose it:** it runs anything, unchanged and fully updatable; 12 GB of memory for $0; the server and console already exist.
**What you accept:** running a server, one region, Oracle's idle and one-account rules.
**What you drop:** Cloudflare's global speed and auto-scaling for the app itself, and per-client account isolation (clients share the server).

## The same choice for each product

| Product | Choose | Because | Move when |
| --- | --- | --- | --- |
| Oltrem portal and Oltrem CRM modules | **Cloudflare Free** | Our code, built for the limits, $0 per client | A Paid trigger fires for that client |
| A big or busy Oltrem client | **Workers Paid** | Same code, ceilings lifted | It needs more than 10 GB of data: archive, or split databases |
| Twenty for the current client | **Oracle OCI** | Needs Node, Postgres, Redis | It outgrows 12 GB, or needs failover: paid VPS |
| Custom connectors around Twenty | **Cloudflare Free** | Small, event-driven code | Rarely |

If you must have **one stack for everything**:

- **Twenty in the picture:** Oracle OCI, since it can run every piece, but Oltrem loses its $0 per-client model.
- **Building the CRM in Oltrem instead:** Cloudflare Free, with Paid per client as needed.

## If none of the three fits: AWS and the rest

### AWS free tier today

AWS changed its free tier on 15 July 2025. New accounts get $100 in credits (up to $200 by completing setup activities). The **Free plan closes the account after 6 months** or when credits run out; a **Paid plan** keeps going at normal prices. More than 30 services stay "always free" within monthly limits.

| AWS service | Always-free allowance | Equivalent we use |
| --- | --- | --- |
| Lambda (functions) | 1 million requests and 400,000 GB-seconds a month | Workers |
| Step Functions (workflows) | 4,000 state transitions a month | Workflows |
| SQS (queues) | 1 million requests a month | Queues |
| SNS (notifications) | 1 million publishes, 100,000 HTTP deliveries, 1,000 emails a month | Queues and email |
| DynamoDB (NoSQL) | 25 GB storage (general knowledge, not opened) | D1, KV |
| CloudFront (CDN) | 1 TB out and 10 million requests a month (general knowledge, not opened) | Cloudflare edge |
| EC2 servers, RDS databases, S3 storage | **Not always free** for new accounts: only from the credits, for up to 6 months | Oracle server, D1, R2 |

| AWS: pros | AWS: cons |
| --- | --- |
| Every service exists, and it scales to any size | No always-free server and no always-free SQL database |
| Always-free Lambda, queues and DynamoDB are generous | The Free plan closes after 6 months; then everything is billed |
| Strong compliance (SOC 2, HIPAA) for enterprise clients | Data leaving AWS (egress) is billed; Cloudflare R2 has none |
| | Much more setup (IAM, VPCs, API Gateway) for the same result |

**Verdict:** AWS is right when a client *requires* AWS, or needs enterprise compliance and is paying for it. It is not a cheaper or simpler home than Cloudflare (for Oltrem) or Oracle (for Twenty).

### Other options when a fourth stack is truly needed

| Need | Option | Note |
| --- | --- | --- |
| More than 12 GB, or a second server for failover | A paid Arm VPS (for example Hetzner) or Oracle Pay As You Go | A few dollars to tens of dollars a month; check current prices |
| Managed Postgres without running a server | Supabase (free tier exists, with pausing and size limits) | Good for a Postgres-backed app; Twenty still needs its own server |
| A client that mandates Google Cloud | Google Cloud's always-free tier (a small e2-micro server, Cloud Run) | Smaller than Oracle's free server; from general knowledge, check before use |

## Sources

- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/), [Zero Trust plans](https://www.cloudflare.com/plans/zero-trust-services/)
- [Oracle Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm), [Oracle Cloud Free Tier FAQ](https://www.oracle.com/cloud/free/)
- [AWS Free Tier](https://aws.amazon.com/free/), [AWS free plans (Billing docs)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html), [AWS free serverless offers](https://aws.amazon.com/free/serverless)
- [AWS Free Tier explained, 2026 (Rackspace)](https://spot.rackspace.com/blog/aws-free-tier), for the July 2025 change

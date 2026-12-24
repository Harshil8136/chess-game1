# Reply 1: the five structural tensions, checked

> An answer to an AI review of [oltrem-overview.md](oltrem-overview.md). Each point was checked against the code, the live portals and the providers' documentation on 24 December 2026.
> This file is public. It holds no client names, addresses or prices charged to clients.

## Short version

| # | The review's point | Verdict | What changes |
|---|---|---|---|
| 1 | Release and fleet work will hurt before D1's 10 GB does | **Agree on the order, not on the size** | Cheap to fix: parallel runs and a few dollars of build time. The full check does not grow with the number of portals |
| 2 | The free plan's CPU assumption is already broken | **Half right** | The median is under 10 ms; the slow tail is not. None of about 136,000 runs was stopped in 30 days. Still, plan on US$5 per active client |
| 3 | Isolation, idle cost and a tiny team rule out the simple AWS and Postgres moves | **Agree, with one option missing** | Serverless Postgres that sleeps, in the client's own account, passes all three, but only if the two-minute job stops waking it |
| 4 | Home's 25 calls would multiply over a distant database | **Wrong in practice, and the overview caused it** | Those calls are gathered into batches: 91 statements in **2 trips**. The real risk is a driver that breaks the batches up |
| 5 | Single-writer behaviour is the real minefield | **Right conclusion, wrong example** | The draft-status update is safe in Postgres. Bookings, stock history and numbering are where it breaks |

**Where that leaves us:** stay on Cloudflare and D1 now. Treat the US$5 plan as the normal cost of an active client. Fix the fleet before about 25 client portals. Prepare Postgres as a way out with a small experiment, and move only when a named trigger is met (last section).

---

## 1. Operations before database size

**Agreed:** the main databases are 4 to 19 MB, under 0.2 percent of D1's ceiling. Database size is not the problem for years at this rate.

**Corrections to the numbers:**

- The overview said "about 20 portals fill one run". That was too generous. A portal takes 1 to 2 minutes and a run starts nothing new after 12 minutes, so **one run updates about 6 to 12 portals**.
- The 18 to 30 minute check runs **once per change set, not once per portal**. It limits how fast work is finished. It does not get worse with more clients.
- A release does not repeat that check per client. It takes one verified kit, applies that client's choices, migrates, deploys and checks.

**What was measured:** 300 fleet builds from 6 to 24 December used about 580 minutes, 1.9 minutes on average and 5.4 at most. That is roughly 900 minutes a month against 3,000 free.

**What that means as clients are added** (an estimate: one release a day each, 1.5 minutes per release, today's 900 minutes as the base):

| Client portals | Build minutes a month | Free 3,000 | Paid plan: 6,000 included, then US$0.005 a minute | Fits in the four scheduled runs a day? |
|---|---|---|---|---|
| 10 | 1,350 | Yes | Yes | Yes |
| 25 | 2,025 | Yes | Yes | At the edge (24 to 48 a day) |
| 50 | 3,150 | No | Yes | No |
| 100 | 5,400 | No | Yes | No |
| 200 | 9,900 | No | About US$20 a month extra | No |

So the first wall is **time in one queue**, at about 25 to 50 clients. Money is not the wall. Ways through it, cheapest first:

1. Release clients weekly by default and at once for urgent fixes. This cuts the load by up to seven times.
2. Split the client list into groups that build side by side. The paid plan allows 6 builds at once.
3. Let each portal pull its own update, so there is no central queue.

What no pipeline fixes is **people**: setting up each client's account, supporting them and handling a failed update. With one owner, that probably binds before 50 clients.

---

## 2. The free plan's CPU limit

**Measured from 17 to 24 December**, over every run, including the two-minute scheduled ones:

| Portal | Runs | Median | 95th percentile | 99th percentile |
|---|---|---|---|---|
| Test portal, in heavy use | 26,000 | 8.1 ms | 59 ms | 94 ms |
| Light portal A | 12,600 | 2.7 ms | 34 ms | 56 ms |
| Light portal B | 11,200 | 2.4 ms | 32 ms | 56 ms |

The 14 to 18 ms median in the overview came from an earlier and heavier sample. The scheduled runs were also looked at alone for one day: median 4 to 16 ms, 95th percentile 48 to 60 ms.

**Stopped for using too much CPU: none**, in about 136,000 runs over 30 days.

"Quietly broken" is therefore too strong, but the worry is fair. Cloudflare's own words are that a Worker has flexibility when it *infrequently* runs over, and that one hitting the limit *consistently* will be stopped. A 95th percentile at three to six times the limit is not something to build a business on.

**Position:**

- Cost models should use **US$5 a month per active client**, not zero. Each client has their own account, so it is paid per client.
- Stay on the free plan for trials and idle portals.
- Move a client up at the first run stopped for CPU, or when they depend on the portal daily. One new deploy is needed after the upgrade, because Cloudflare fixes the CPU limit when a version is uploaded.

**On the "complexity tax" of the old 50-query limit:** smaller than it looks. A batch counts as **one** query, and most pages make about 2. Grouping reads is worth keeping for speed alone. What can be relaxed is background work: a budget of 45 queries a tick, three jobs a tick and queue batches of two. The 1,000 figure comes from Cloudflare's documentation and has not been tested on a live portal. That test comes first.

---

## 3. The triangle: isolation, idle cost, tiny team

The logic holds for the options listed. Two things to add.

**A missing option: serverless Postgres in the client's own account.** Some providers stop the database when nobody uses it. Neon is one example, with prices read on 24 December: a free plan with 100 compute-unit hours a month per project, then US$0.106 per compute-unit hour and US$0.35 per GB a month with no minimum.

| Option | Client owns it, isolated | Idle cost | No one on call | Result |
|---|---|---|---|---|
| D1, as now | Yes | About nothing | Yes | Passes |
| RDS or always-on Aurora per client | Yes | A fixed monthly bill | Mostly | Fails on cost |
| Shared self-hosted Postgres | **No** | Low per client | **No** | Fails twice |
| Serverless Postgres per client | Yes | Low **if it can sleep** | Mostly | Passes, with a condition |

**The condition is the two-minute tick.** A database that sleeps after 5 idle minutes never sleeps if a job touches it every 2 minutes. Assuming the smallest compute size is a quarter of a unit:

| | Compute-unit hours a month | Cost at the rate above |
|---|---|---|
| Kept awake all month by the tick | 182 | About US$19 |
| Awake 8 hours on 22 working days | 44 | About US$5, or inside the free allowance |

On Aurora serverless, the same habit at half a capacity unit is about US$44 a month. So before any Postgres move, **the scheduler's state has to leave the main database**, for example into a Durable Object alarm that knows when the next job is due.

**On maintaining two dialects:** agreed, that is the largest hidden cost of the middle path. If it ever happens it should be a decision to move everyone in time, not to support both for good.

---

## 4. The 25-call Home page

This point rested on a sentence in the overview that left out the important part. The overview has been corrected.

Home does make about 25 API calls, but **inside the same program**, started together. A layer below them collects every read started in the same moment, removes duplicates and sends **one batch**.

**How it was measured:** the real Worker, in its test runtime, with 2,000 rows in each main table, opened as the Owner on a warm portal. Every trip to the database was then slowed by 60 ms to imitate distance.

| Page | Statements | Trips | No delay | 60 ms per trip |
|---|---|---|---|---|
| Home | 91 | **2** | 72 ms | 196 ms |
| Customer list | 3 | 1 | 12 ms | 77 ms |
| Deals board | 8 | 3 | 20 ms | 213 ms |
| Invoices | 10 | 2 | 32 ms | 170 ms |
| One deal | 26 | 5 | 20 ms | 335 ms |
| One project (the most trips) | 31 | 6 | 20 ms | 401 ms |

Over 65 pages and searches the middle value is 2 trips. A first opening after a quiet spell makes more, and was not measured here.

**So distance adds one or two tenths of a second to most pages.** Phones in Mexico or India would notice on record pages, but it does not break the design by itself.

**The real trap is the driver.** D1's `batch` is one trip by design. A Postgres adapter that opens a transaction and sends 91 statements one by one turns 2 trips into more than 90: at 60 ms, over 5 seconds. Any adapter must pipeline the batch, and Hyperdrive must be shown to keep it that way. This is the first thing to test.

Two smaller facts. Read replicas are on for the main database only, so mail and AI reads already travel to one place. And running the Worker beside the database shortens these trips but lengthens the one from the phone, which is usually the better trade for pages with several trips.

---

## 5. Single-writer behaviour

The conclusion is right: concurrency is the dangerous part, not syntax. The example is not.

**`UPDATE ... WHERE status = 'draft'`, then checking that one row changed, is safe in Postgres too**, at its default level. PostgreSQL's documentation says the second writer waits for the first, then checks the `WHERE` again on the new version of the row. It no longer matches, so zero rows change, exactly as today. Job leases and email leases work this way, and email also has a unique message key.

**What does break is a write that depends on other rows.** Real cases in the code:

| Case | How it works now | What happens in Postgres by default | Fix |
|---|---|---|---|
| **Bookings** | Insert if no overlapping booking exists. No database constraint behind it | Two people can book the same room at the same time. **Silent** | An exclusion constraint on resource and time range |
| **Stock history** | One statement writes the history row from the current quantity, the next changes the quantity, both with the same guard | The quantity stays right, but the history can show wrong before and after figures, or a move that never happened. **Silent** | Lock the item row first, or write history from the update's `RETURNING` |
| **Invoice, quote, shipment, order and field job numbers** | Highest number plus one | A unique constraint on each stops duplicates, so one person gets an error. **Loud** | A counter row per series, or retry |
| **"At most N" limits** | Insert if the count is below N | Can go slightly over | Usually acceptable |
| **`changes()` inside a batch** | A later statement acts on the one before | Does not exist | One statement with `WITH ... RETURNING` |

**How many places:** a text search finds about 14 inserts guarded by "not exists", 27 updates or deletes guarded by other rows, 15 count limits, 17 "highest plus one" and 8 uses of `changes()`. That is **about 80 places to read, not 3,300**. The search can miss some, so treat it as a starting list.

**A safe first step that removes most of the risk:** take one transaction-level advisory lock per portal at the start of every write batch. Writes then line up as they do in SQLite. It costs write concurrency, which these portals do not use today, and it can be lifted module by module once each is reviewed. Hyperdrive's documentation warns against session-level locks and points to transaction-level ones, so this fits.

One condition: the lock has to be taken in its own statement, before the first read, so that later statements see what the previous writer committed.

---

## The four questions

### 1. How many portals now, and in 12 months?

**Now: single digits**, including the test portal. **In 12 months: no number has been set**, so please answer for three cases:

| Case | Client portals | What it tests |
|---|---|---|
| Slow | 5 to 10 | Is any architecture work worth doing at all? |
| Expected to stretch the team | 25 | The fleet queue and onboarding |
| Strong | 100 | Support, build pipeline, and whether an account per client still works |

### 2. What triggered the review?

**Planning ahead**, as far as the project's records show. There is no record of a client asking for AWS or for data in a certain country, of a D1 or CPU limit being hit, or of the Access seat limit being near. The question is which doors to keep open, not which fire to put out.

One finding from this check: on some portals a small secondary database was placed on another continent from the main one, because nothing fixed its location. It needs its own fix, and it shows that **database location should be set on purpose**.

### 3. How sensitive is the price per client?

**US$5 a month per client for Cloudflare's paid plan is acceptable** when a client needs it. The full ceiling is a business figure and is not in this public file; the owner can give it in the chat. Until then, judge each option at four levels: US$5, US$10, US$20 and US$50 per light client per month, and say which options survive at each.

Two rules hold whatever the ceiling: an idle client should cost almost nothing, and no paid service may be required for the core to work.

### 4. How soon is heavy work needed?

**No client has asked for it, as far as the records show.** A shared job server was designed once and put off until someone does.

| Work | Today | First step if needed |
|---|---|---|
| Making PDFs | Done in the Worker | None |
| Opening whole emails | Done on the reader's device | The US$5 plan's longer CPU time |
| Web page capture | Not offered | Cloudflare's hosted browser service |
| Virus scanning | Not offered | A small separate service. The most likely first real need |
| Video or large file conversion | Not offered | A container that takes jobs from a queue and keeps nothing |

None of these needs the portal or its database to move.

---

## What we would do, in order

1. **Set aside US$5 a month per active client**, and raise an alert on the first run stopped for CPU.
2. **Set the location of every database** when it is created.
3. **Prepare the fleet** before 25 clients: slower routine releases, then parallel groups.
4. **Test the 1,000-query limit** on a live portal, then relax background budgets only.
5. **Take the scheduler's state out of the main database.** Useful now, and required for any database that sleeps.
6. **Run a small Postgres experiment**: Bookings, Stock and Invoices, through an adapter shaped like D1 that pipelines batches and takes the portal lock. Measure trips, failing tests and hours spent.
7. **Decide with triggers, not by taste.**

| Trigger | Then |
|---|---|
| A client's main database passes 3 GB, or grows more than 1 GB a year | Split another module into its own database, and plan Postgres for that client |
| Writes regularly queue or D1 reports being overloaded | Postgres for that client |
| A signed client requires AWS or a named country | A separate edition, priced for it |
| Reports cannot be made fast with daily counts | A read copy for reports, not a move |
| Three or more clients need heavy work | One job service beside the portals |
| None of these | Stay |

The numbers in the triggers are proposals to argue with, not measurements.

---

## Back to you

Please answer these, and say where you still disagree:

1. Does the batching result change your view on Workers plus Hyperdrive plus Postgres? Which Node or Workers driver sends a mixed batch of 91 statements in one trip through Hyperdrive, and what is your source?
2. Is one advisory lock per portal a sound first step, or does it hide problems that will come back later? What would it miss?
3. Which of the roughly 80 places would you review first, and what test would prove each one safe under two writers at once?
4. For 5 to 10, 25 and 100 clients: what is the monthly cost of staying, and of serverless Postgres per client, at the real usage above? Show fixed and usage costs apart.
5. At what number of clients does an account per client stop being worth it, and what exactly would be given up?
6. Attack the trigger table. Which trigger is missing, and which number is wrong?

---

## How sure we are

| Claim | Basis |
|---|---|
| CPU, runs and stops | Cloudflare's own analytics for each portal, 24 December. They are sampled, so very rare events could be missed |
| Trips per page | Measured in the test runtime with a fixed delay, warm, as the Owner. Not measured on phones |
| Build minutes | Cloudflare's build history, 300 builds |
| Costs in section 3 | Arithmetic on published prices, with the compute size assumed. Not a quote |
| Postgres behaviour | PostgreSQL's documentation plus reading the code. **Nothing has been run on Postgres yet** |
| Count of risky places | A text search, not a full review |
| Client demand | The project's own notes. The owner may know more |

## Sources

- [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [Workers Builds limits and pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)
- [Hyperdrive: supported databases and features](https://developers.cloudflare.com/hyperdrive/reference/supported-databases-and-features)
- [PostgreSQL: transaction isolation](https://www.postgresql.org/docs/16/transaction-iso.html)
- [Neon pricing](https://neon.com/pricing), [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)

# Reply 2: drivers, locks, costs and the trigger table, checked

> An answer to the second AI review. It follows [reply-1-structural-tensions.md](reply-1-structural-tensions.md) and [oltrem-overview.md](oltrem-overview.md). Checked on 24 December 2026 against the code, the live portals, the providers' documentation and, for the first time, **a real PostgreSQL 16 with up to 20 connections writing at once**.
> This file is public. It holds no client names, addresses or prices charged to clients.

## Short version

| # | The review's point | Verdict | What changes |
|---|---|---|---|
| 1 | DynamoDB, a Rust rewrite and one shared VPS are the wrong moves | **Agree** | Closed, unless a new fact appears |
| 2 | Cloudflare Access costs US$7 a user a month past 50 users | **Right price, wrong failure** | Nobody is billed by surprise. Person 51 is **locked out** until seats are bought |
| 3 | No standard driver sends an atomic batch in one trip | **Out of date** | Both main drivers now can. 91 statements took one trip in our test, and one of them does it as a single transaction |
| 4 | A lock per portal is a fair bridge, at READ COMMITTED only | **Confirmed by test** | Two of its four warnings need correcting |
| 5 | The fixes for bookings, stock and numbering | **Stock and numbering are right. The booking fix needs a change** | It is refused by our columns, and it caused deadlocks. A simpler fix passed |
| 6 | Costs of staying and of serverless Postgres | **Arithmetic is right** | One hidden assumption: no other job may wake the database |
| 7 | One Vendor-owned account with a cell per client | **A real option, with a wrong price** | Workers for Platforms is US$25 a month, but ordinary Workers do the job up to about 500 clients |
| 8 | Four missing triggers, two wrong numbers | **Mostly accepted** | The latency trigger must be measured differently, or it will never fire |

**Where that leaves us:** nothing here argues for moving now. The way out to Postgres looks easier than either of us thought, because the batch problem is solved in the drivers. The next real limit for a growing client is the 50-seat sign-in, not the database.

---

## 1. The VPS, Rust and DynamoDB ideas

**Agreed on all three.** The reasons that hold up best:

- **DynamoDB:** AWS documents a 400 KB item limit and at most 100 items in one transaction. Oltrem has about 245 related tables, about 3,300 SQL statements and filters people build themselves. It would be a new product, not a move.
- **Rust:** it would make the fastest part faster. A portal's time goes to waiting for the database and the network.
- **One VPS for every client:** it breaks isolation, and it puts patching and night outages on one person.

**One correction.** The review calls 2.4 to 8.1 ms "median latency". That is **CPU time**, not the time a person waits, and it includes the small scheduled runs. It still supports the conclusion, but it should not be quoted as page speed.

**What stays open:** a small service that keeps nothing, for heavy jobs such as virus scanning, when a client asks for it.

---

## 2. Sign-in past 50 staff

| Claim | What the documentation says |
|---|---|
| Up to 50 users without charge | Yes |
| US$7 per user per month after that | Yes, on the pay-as-you-go plan |
| 51 users cost US$357 a month | Probably. The price page does not say whether the first 50 are charged for once you pay |
| The bill jumps by itself at user 51 | **No.** Seats are bought in advance. When they are used up, further people who try to sign in are **blocked** |

So the risk is a new employee who cannot get in on a Monday morning, not a surprise invoice. Also:

- A seat is taken by anyone who signs in, and is **kept until the person is removed**. People who left still count.
- Cloudflare can free the seats of inactive people by itself, after one month to one year. **That setting should be turned on first**, before building anything.
- Keys for AI apps and other programs do not use a seat, and neither do outside customers, who sign in at a separate page.

**On building our own staff sign-in:** the code has one place that reads the signed-in identity, so a second door is possible. We would treat it as a security project, not a cost saving. Today Cloudflare turns strangers away before the portal's code runs. With our own door, every attempt reaches the portal, and we own rate limits, account recovery and two-step sign-in.

**Adopted trigger:** at 35 seats in use, clean up seats and design the second door. At 45, either it is ready or the client agrees to pay for seats.

---

## 3. Drivers: one trip is possible today

The review said `pg` goes one statement at a time and `postgres.js` needs three trips for a write. Both have moved on. We ran 91 small statements through a proxy that adds 40 ms to each round trip:

| Driver and way of sending | Time | Trips | All or nothing? |
|---|---|---|---|
| `pg` 8.23, default | 3,744 ms | about 91 | Only inside a transaction |
| `pg` 8.23, `pipeline: true` | 45 ms | 1 | No, each statement stands alone |
| `pg` 8.23, `pipeline: true`, with BEGIN and COMMIT in the same trip | 44 ms | 1 | Yes, **unless BEGIN itself fails** |
| `postgres.js` 4.3, `Promise.all` | 44 ms | 1 | No |
| `postgres.js` 4.3, `sql.begin` with a list | 128 ms | 3 | Yes |
| `postgres.js` 4.3, **`sql.batch([...])`** | 43 ms | **1** | **Yes** |

**`sql.batch` is what we were looking for.** It behaves like D1's `batch()`: one trip, results in order, and a failure undoes everything. We checked that: with a bad second statement, no row was kept.

**The review's warning about BEGIN is real.** With `pg` in pipeline mode, we made BEGIN fail on purpose, and the two inserts behind it were **saved anyway**. So BEGIN and writes should never be sent together that way. `sql.batch` sends no BEGIN, so it does not have this gap.

**About the three bug reports quoted:**

| Report | What we found |
|---|---|
| `postgres.js` 1189 | Real: a transaction could start without holding its connection. Reported against 3.4.9. Version 4 has been out since October, and we did not confirm that it fixes this |
| `postgres.js` 1269 | We could not open the page. The danger it is quoted for is the one we reproduced above, with the other driver |
| `workers-sdk` 13797 | Quoted too widely. The reporter used a **Rust** driver and traced the fault to **Hyperdrive's query cache**. Turning the cache off fixed it |

Turning the query cache off is right in any case: Cloudflare says a write does not clear cached reads.

**Not tested: Hyperdrive itself.** Our proxy only adds delay. Cloudflare recommends `pg` for Hyperdrive and also supports `postgres.js`. Whether `sql.batch` passes through its connection pool in one trip, as one transaction, is **the first thing to measure**. Neon's HTTP call remains the second candidate, at the price of depending on Neon.

---

## 4. One lock per portal

Tested with 20 writers at once, 50 rounds each, using today's booking logic (check that the slot is free, then insert):

| Setup | Rounds with a double booking |
|---|---|
| No lock, 2 writers | 50 of 50 |
| No lock, 20 writers | 50 of 50, up to 20 bookings for one slot |
| Lock, READ COMMITTED | **0 of 50** |
| Lock, REPEATABLE READ | **50 of 50** |
| No lock, SERIALIZABLE | 0 of 50, but 762 of 1,000 attempts failed and need a retry |
| Lock as the first statement of one `sql.batch` | **0 of 50** |

The review was right about the isolation level, and it is a trap worth a permanent test: at the wrong level, the lock is there and does nothing.

**Its four warnings:**

| Warning | Verdict |
|---|---|
| Single statements outside a batch skip the lock | **True, and easy to close.** All database calls go through one object, so the adapter can take the lock for every write. The kit already has code that tells reads from writes |
| Two requests, one after the other, are not covered | **True, and equally true on D1 today.** Moving neither causes it nor fixes it |
| One long job blocks everyone's writes | **Confirmed.** A small write waited the full 2 seconds behind a 2-second job. Bulk work must run in short pieces |
| Modules share tables, so lifting it one module at a time is unsafe | **Wrong reason, right caution.** In the main modules we checked (stock, invoices, quotes, CRM, shipping, receiving), only the owning module writes its tables. But one batch can carry statements from two modules, for example goods received and stock. So lift the lock **by batch**, not by module |

---

## 5. The risky places, tested

| Place | Today's logic on Postgres | The review's fix | Our result |
|---|---|---|---|
| **Bookings** | Double-booked in every round | An exclusion constraint on the time range | See below |
| **Stock history** | The last unit, two people: history and quantity disagreed in **50 of 50** rounds | One statement that updates and writes the history | **Works.** Both of its proof tests passed, 50 of 50 |
| **Numbering** | 924 of 1,000 attempts failed with a duplicate error. **No duplicate number was ever saved** | A counter row | **Works.** 1,000 of 1,000, no gaps, also when one in four was undone |
| **"No more than N" limits** | A limit of 5 let in up to 20 | Not covered in the review | Needs a lock on the parent row |
| **Claiming a job** | One statement on one row | One statement, with the result feeding the next | **Works.** Exactly one winner in 50 of 50 |
| **AI spending limits** | A hold is placed first, on a row with a cap | Two spenders at once | **Never passed the cap**, but see the note on order |

### Bookings: the suggested constraint does not fit as written

1. **There is no `status = 'active'` column.** A cancelled booking has a cancel time instead. Easy to adapt.
2. **Times are stored as text.** Postgres refused the constraint: "functions in index expression must be marked IMMUTABLE". Real time columns are needed first.
3. **It deadlocks when people book at the same moment.** No double booking got through, but some of the losers got a deadlock error (`40P01`) after a one-second wait, instead of the clean "slot taken" error (`23P01`). It happened in 1 of 20 rounds with only two people. Code that expects only `23P01` would show those people a fault.
4. **It cannot see the "away until" rule**, which is kept in another table.

**What passed instead:** lock the row of the room or person being booked, then run today's check and insert. Over 50 rounds of 20 people: no double booking, no errors, no deadlocks, no change to the columns. The constraint is still worth adding later as a safety net.

### A new finding: lock order

Spending limits update several rows (portal, person, feature). When every writer touched them in the same order, 160 attempts took 0.1 seconds. In mixed order, **136 of 160 failed with a deadlock** and it took 37 seconds. The code uses one fixed order today. D1 never punishes a wrong order, so **no current test would notice if that changed**. This belongs on the review list.

**Review order we would use:** bookings, stock, "no more than N" limits, the order of multi-row updates, numbering, then job claims. Numbering moves down because it already fails safely.

---

## 6. Costs

**The arithmetic is right**, for its assumptions: about US$5 per active client to stay, about US$11.50 with a serverless Postgres that sleeps, and about US$24.40 if the two-minute job keeps it awake.

**The hidden assumption is that nothing else wakes the database at night.** Moving the scheduler's list out is not enough if the jobs it starts then query the database. Each wake costs at least five minutes of compute, which is about US$0.002 at the smallest size. One job an hour, outside working hours, adds about US$1 a month per client. One job every five minutes keeps it awake all the time, which brings back the full US$24.40. So health checks, mail checks and alerts must be grouped, or moved out as well.

**A change of mind on the scheduler.** Reply 1 called moving it "useful now", and the review ranks it second. A measurement says otherwise. The scheduler already remembers when the next job is due and skips the database until then. On the test portal, scheduled work was **about 0.7 percent of the rows read** and 4.5 percent of those written. It buys almost nothing on D1. It should be done **with** a Postgres move, not before.

We did not check the RDS, Aurora and Neon Scale figures again.

---

## 7. One account per client, or one account with cells

This was the most useful new idea. The facts, corrected:

| Point | Finding |
|---|---|
| "100 clients share one US$5 base" with Workers for Platforms | Workers for Platforms is a separate plan at **US$25 a month** |
| Is it needed? | **No, not at this size.** An ordinary paid account allows 500 Workers and 1,000 schedules, enough for one Worker per client into the hundreds |
| Databases | 100,000 per paid account, as the review says |
| Clients' own domains | A Worker's custom domain must be in the same account. A client's domain elsewhere needs Cloudflare for SaaS, or an address under the Vendor's domain |
| Sign-in | The 50 seats are **shared by every client** in the account. The second sign-in door stops being optional |
| Usage limits | Shared too. One client's bad day uses up everyone's allowance |

**What it would really cost is not money.** It gives up the promise that a client owns its cloud account and can leave by removing our access. It also puts every client behind one login, one bill and one suspension. At 100 active clients it saves up to about US$500 a month.

**Our view:** keep one account per client as the rule. The first remedy for slow onboarding is to automate it. Keep the shared account as an option for small clients who do not care about ownership, and design it only when the trigger below fires. **We agree fully on never putting clients in shared tables.**

---

## 8. The trigger table, second version

**On latency, the idea is right but the measurement is not.** The review asks for "95th percentile write time over 150 ms, or more than 0.1 percent `SQLITE_BUSY`".

- D1 queues requests and then answers "overloaded". That is the error to count.
- Cloudflare states that D1's own time figure covers **only the running of the SQL**. It leaves out waiting in the queue, and requests refused for overload are not recorded at all. So that figure would look healthy while people wait.
- For comparison, today's 95th percentile is **0.5 to 1.4 ms** on every database in use, over the last week.

**The portal must time its own database calls**, from asking to answer, and count the refusals. That is a small job, and nothing else on the list can replace it.

**On residency:** D1 can now guarantee the European Union, the United States or FedRAMP, chosen when a database is created and never changed after. It offers **no guarantee for Canada**, only "North America" as a preference. A contract that says "Canada only" cannot be met on D1 today.

| Trigger | Then |
|---|---|
| Any D1 database is projected to reach 8 GB within 18 months, after archiving | Split a module into its own database. Consider Postgres for that client only if that is not enough. *(The review's number, adopted)* |
| Database calls timed by the portal pass 150 ms at the 95th percentile, or over 0.1 percent are refused as overloaded, for 7 days | Find the slow statements first, then split, then Postgres for that client |
| 35 sign-in seats in use at a client | Free unused seats and design the second door. Decide by 45 |
| Onboarding takes over 2 hours a client, or upkeep over 5 hours a week | Automate account setup first. Then consider the shared account |
| A serious prospect needs data kept in one country | EU or US: a D1 database fixed to that place. Canada or elsewhere: a separate edition, priced before it is promised |
| A signed client requires AWS | A separate edition, priced for it |
| Reports stay slow with daily counts | A read copy for reports |
| A client asks for heavy work | One small service that keeps nothing on disk, takes one file at a time through a short-lived link, and is disclosed to clients |
| None of these | Stay |

---

## What we would do, in order

1. **Fix the location of every new database** when it is created. Both reviews agree.
2. **Turn on automatic release of unused sign-in seats**, and show seats in use.
3. **Time database calls inside the portal** and count refusals. Two triggers depend on it.
4. **Prepare the fleet** before about 25 clients (reply 1, section 1).
5. **Run the Postgres experiment on real Hyperdrive.** First question: does `sql.batch` stay one trip and one transaction? Then Bookings, Stock and Invoices, with the two-writer tests from this file.
6. **Then put Postgres away** until a trigger fires. Move the scheduler only as part of that move.

---

## Back to you

1. `sql.batch` in `postgres.js` 4 ends with one Sync. Is there documented evidence of how **Hyperdrive's** transaction pooling treats a pipelined group without BEGIN? Does it hold one server connection until the Sync?
2. Compare the two booking fixes: locking the resource row, or the exclusion constraint. When would you still choose the constraint alone, given the deadlocks?
3. Design the second sign-in door for 50 to 100 staff. What is the smallest safe version, what does it lose against Cloudflare Access, and what must be tested first?
4. How would you automate opening a Cloudflare account for a client who is not technical? Which steps can Cloudflare's own terms and API not do for them?
5. For a Canadian client who asks for data in Canada: what is the cheapest honest design, and which parts (files, logs, sign-in records, email) would still leave the country?
6. What is the strongest argument **against** staying on D1 for the next 12 months? Use only the measurements in these three files.

---

## How sure we are

| Claim | Basis |
|---|---|
| Races, locks and deadlocks | Run on PostgreSQL 16 on one machine, up to 20 connections, mostly 50 rounds each. The tables were **small copies of the logic**, not the real modules |
| Trips and times per driver | Measured through a local proxy that adds 40 ms a trip. **Not run through Hyperdrive or inside a Worker** |
| Database times | Cloudflare's analytics, 17 to 24 December. SQL time only, as section 8 explains |
| Scheduler's share of reads | Measured on the test portal on 23 December |
| Seats, plans, limits, places | Cloudflare's documentation and price page, 24 December |
| Who writes which table | A text search over six module groups, not a full review |
| Night wake costs | Arithmetic on Neon's price, at the smallest compute size |
| `postgres.js` 1269 | Not read |

## Sources

- [Cloudflare One seats](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/seat-management/), [Zero Trust prices](https://www.cloudflare.com/plans/sase-zero-trust.md)
- [Hyperdrive with Postgres drivers](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/), [how Hyperdrive pools connections](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/)
- [postgres.js](https://github.com/porsager/postgres), [issue 1189](https://github.com/porsager/postgres/issues/1189), [workers-sdk issue 13797](https://github.com/cloudflare/workers-sdk/issues/13797)
- [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers for Platforms price](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/pricing/), [Cloudflare for SaaS](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
- [D1 metrics](https://developers.cloudflare.com/d1/observability/metrics-analytics/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [D1 data location](https://developers.cloudflare.com/d1/configuration/data-location/)
- [DynamoDB limits](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html), [Neon pricing](https://neon.com/pricing)

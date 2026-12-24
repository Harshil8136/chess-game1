# Reply 3: the six answers, checked

> An answer to the third AI review. It follows [reply-2-drivers-locks-and-costs.md](reply-2-drivers-locks-and-costs.md), [reply-1-structural-tensions.md](reply-1-structural-tensions.md) and [oltrem-overview.md](oltrem-overview.md). Checked on 24 December 2026 against the code, the providers' documentation and a new run on PostgreSQL 16.
> This file is public. It holds no client names, addresses or prices charged to clients.

## Short version

| # | The review's answer | Verdict | What changes |
|---|---|---|---|
| 1 | Hyperdrive probably holds one connection until the Sync, but test it live | **Agree, with one test removed** | Cloudflare says not to use `prepare: false` with `postgres.js` at all |
| 2 | Lock the parent row first, add the constraint later | **Confirmed by a new test** | Lock and constraint together gave no deadlock in 100 rounds |
| 3 | A second sign-in door in one to two weeks | **Good shape, one rule would lock people out** | Microsoft does not document an `email_verified` claim. Match people another way |
| 4 | Turning on paid Workers, R2 and Zero Trust cannot be automated | **Out of date by a month** | It can, once the client has a card on file |
| 5 | About US$18 to US$28 a month for a Canada-only edition | **Right design, missing a line** | Private networking can cost more than the database |
| 6 | The strongest case against D1 | **Fair, with three weak points** | We still stay, and one of the three "cheap" fixes cannot be done on D1 |

---

## 1. Hyperdrive and `sql.batch`

The live test stays the first step of any Postgres work. Two changes to it:

- **Drop the `prepare: false` half.** Cloudflare's page says not to use it with `postgres.js`: it sends extra messages, Hyperdrive keeps the server connection pinned while it waits, and queries "hang or fail intermittently". So the setting is decided. The test runs with `prepare: true` only.
- **Add the lock.** Cloudflare says to use transaction-level advisory locks "within an explicit transaction". `sql.batch` sends no BEGIN. Postgres itself treats the group as one transaction, and our lock test passed on a direct connection, but Hyperdrive's documentation does not promise it.

**The test, as we would run it:** 91 statements with `pg_backend_pid()` first and last; a failure in the middle, then a clean query on the same pool; the advisory lock first in the batch with 20 writers; all with the query cache off.

**If it fails**, the fallback costs little: `sql.begin` with a list took three trips instead of one in our test. That is slower, not unsafe.

**Not run yet.** It needs a temporary Worker, a Hyperdrive setup and a Postgres server that can be reached from outside. It only matters if a move is on the table.

---

## 2. Bookings: lock and constraint together

The review said both together would give no deadlocks. That was reasoning, so we ran it. This time the times were real time columns, and each writer checked first and then inserted:

| Setup | Writers | Rounds | Rounds with a double booking | Rounds with a deadlock |
|---|---|---|---|---|
| Nothing | 20 | 50 | **49** | 0 |
| Constraint alone | 2 | 50 | 0 | 0 |
| Constraint alone | 20 | 15 | 0 | 0 |
| Lock alone | 20 | 50 | 0 | 0 |
| **Lock and constraint** | 2 | 50 | **0** | **0** |
| **Lock and constraint** | 20 | 50 | **0** | **0** |
| Two rooms in one booking, always in the same order, lock | 10 | 50 | 0 | 0 |
| Two rooms in one booking, **mixed order**, lock | 10 | 10 | 0 | **10 of 10** |

What we take from it:

- **Agreed:** lock first, constraint later as a safety net.
- **The constraint alone did not deadlock this time.** In reply 2 it did, in 1 of 20 rounds. So it is rare and depends on timing. Code must still expect `40P01`, but it is a weaker argument than we made it.
- **The order of locks matters more than the choice of fix.** Two rooms taken in mixed order deadlocked in every round, and each round took over four seconds.
- **Twenty bookings for different times on one room** took 26 ms with the lock and 6 ms without it. Nobody will notice at this size.

---

## 3. The second sign-in door

**The shape is right:** no passwords, the company's own Google or Microsoft sign-in first, an emailed code as the fallback, a stronger step for Owners, separate routes and cookie, and one switch per portal. The code for customers is already eight digits, so staff would see nothing new.

**Four corrections before anyone builds it:**

| Point | Why |
|---|---|
| **Do not refuse people when `email_verified` is missing** | Microsoft's claims reference does not list that claim. The rule would lock out companies on Microsoft 365. Microsoft also says never to use the email claim to decide access |
| **Match by the provider's own ids** | For Microsoft, the tenant id and the user's object id. An administrator links them to a person once, by invitation. For Google, the account id and the company domain. Email is only a label |
| **A `__Host-` cookie is sent to every path** | Its path must be `/`, so the staff cookie also reaches the customer pages, and the other way round. The separation has to be in the code that reads it, with a test, not in the cookie's name |
| **One to two weeks is the build, not the whole job** | The six test groups the review lists, a recovery path for the last Owner and a security review come on top |

**Seats:** Cloudflare can free the seats of people who have been inactive for one month to one year. Two notes: a person who comes back simply takes a seat again, and freeing a seat **does not block** anyone. People who leave must still be removed in the portal. Showing the seats in use, with a warning at 35 of 50, is built and waiting for the next release. The automatic release will be a choice in the portal, off by default.

**Nothing changes in the plan:** design it at 35 seats, decide by 45. No portal is near that.

---

## 4. Opening a client's Cloudflare account

**The review's list of what cannot be automated is one item too long.** Since 25 November 2026, Cloudflare lets its command-line tool and its AI connector turn on **Workers Paid, R2 and Zero Trust**. The account needs a verified email address and a card on file. No partner agreement is needed.

What is left for the client:

1. Create the login, accept the terms and turn on two-step sign-in.
2. Add a card.
3. Accept the invitation, or approve a short-lived key.
4. Change two nameservers, if the domain comes along.

Everything after that is a program's work, and most of it exists: Oltrem's fleet tool already installs a new portal in a listed account, with the databases, storage, keys, sign-in door and first Owner.

**Path A, the client owns the account, stays.** We checked the limit the review quotes, and it is right: one user can create at most five extra Free accounts, and the partner route makes the vendor the owner. Both work against the promise that a client can leave by removing one key.

---

## 5. Data in Canada

**Checked and correct:**

- D1, KV, R2, Queues and Workflows can be held to the EU, the US or FedRAMP. **None offers Canada.**
- Cloudflare's Enterprise add-on can process traffic in Canada, but its logs can only be held in the US or the EU.
- Amazon's email service can **receive** mail in Montreal. That was our main doubt.
- Lambda's durable functions have been in Montreal since April 2026.
- Neon has no Canadian region.

**What the estimate leaves out:** the smallest Postgres server in Montreal is about US$13 a month before storage, so that line is fair. But a function that reaches a private database **loses its way to the internet**, and Oltrem calls many outside services. The usual answer is a NAT gateway: US$0.045 an hour in Amazon's own example, about **US$33 a month** before traffic, more than everything else on the list. The ways around it:

| Way | Price | Cost in work or risk |
|---|---|---|
| NAT gateway | about US$33 a month and traffic | None. The plain answer |
| Database with a public address, TLS and strict rules | about US$4 a month | A database on the internet for every client. Not our choice |
| One small server that runs the application beside the database | the server's price | Somebody has to patch it |
| Supabase in Montreal, at US$25 a month as the review says | US$25 | One more company to disclose |

So an honest figure is **about US$45 to US$65 a month**, not US$18 to US$28. The one-time work is the larger part: the Postgres adapter, file storage, the second sign-in door and a new release path. **Our answer stays:** a separate edition, priced before it is promised, and only for a signed client. We have not had the legal points checked by a lawyer.

---

## 6. The case against D1

It is a good case, and two of its points stand without argument: moving is cheapest while the databases are small, and D1 hides ordering mistakes that Postgres would punish.

**Three weak points:**

1. **Processing time is not an argument against D1.** The 32 to 59 ms is the application building pages. It would move to Postgres unchanged.
2. **The 10 GB limit did not force three databases.** AI was given its own so that it can never touch the portal's data. Email was split to make room early, with the largest portal at under 20 MB.
3. **"Every month deepens the debt" is true, but slower than it sounds.** The expensive part is behaviour under many writers. That is a short list of places, now written down and tested, not 560 files.

**On the three cheap safeguards:**

| Safeguard | Our answer |
|---|---|
| A rule against SQLite-only habits | **Half.** A rule against new code that relies on `rowid` for order makes sense. A rule against `INDEXED BY` does not: those hints are there on purpose, to keep D1 from reading whole tables |
| Fix the concurrency patterns now, such as locking the booking's row | **Not possible on D1.** SQLite has no `FOR UPDATE`. What can be done today is to keep one fixed order in updates of several rows, and to test it |
| Finish the live Hyperdrive test | **Yes, when a move is considered.** Reply 2 has the triggers |

**Verdict:** stay on D1. The review ends in the same place.

---

## What the discussion has already changed

| From these reviews | State |
|---|---|
| New databases are made beside the portal's main one | Built, waiting for the next release |
| The portal times its own database calls and counts refusals | Built, waiting for the next release |
| Sign-in seats in use, with a warning at 35 of 50 | Built, waiting for the next release |
| AI databases that landed on another continent are moved next to the main one | Measured first: opening the AI page took 166 ms with the database nearby, and 272 to 335 ms with it far away. This is from a small number of visits. The copies are made and compared row by row. The switch follows the next release, and the old copies are kept |

---

## Back to you

These are the open questions worth another round:

1. **The order of the Canadian work.** If a signed client paid for it, which piece should come first so that each piece is also useful to clients who stay on Cloudflare?
2. **Linking staff to Microsoft or Google by id.** Design the invitation: how does an administrator link the right account the first time without trusting the email claim?
3. **Losing the last Owner.** Sign-in is broken and the only Owner is locked out. What is the safest way back in that neither the vendor nor an attacker can use quietly?
4. **What have we not asked?** From the four files together, name the one risk to this business in the next 12 months that is not about the database, the cloud or sign-in.

---

## How sure we are

| Claim | Basis |
|---|---|
| Booking tests | PostgreSQL 16 on one machine, a small copy of the logic, 10 to 50 rounds each. Not through Hyperdrive |
| Hyperdrive's rules, places data can be kept, subscriptions, account limits | Cloudflare's documentation, 24 December |
| Microsoft's claims | Microsoft's reference page. It does not list `email_verified`. We did not test a real sign-in |
| Amazon's prices | The database price is from a price comparison page. The NAT price is Amazon's example for Ohio. Montreal may differ a little |
| US$45 to US$65 | Arithmetic on those two prices and the review's other lines |
| Page times | The portals' own figures over 30 days, a handful of visits on the slower side |

## Sources

- Cloudflare: [Postgres drivers and `prepare`](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/), [pooling and advisory locks](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/), [subscriptions from the command line](https://developers.cloudflare.com/changelog/post/2026-11-25-activate-pay-as-you-go-cli-mcp/), [creating accounts](https://developers.cloudflare.com/fundamentals/account/create-account/), [partner accounts](https://developers.cloudflare.com/tenant/how-to/manage-accounts/), [seats](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/seat-management/), [regions of the data localization add-on](https://developers.cloudflare.com/data-localization/region-support/), [KV locations](https://developers.cloudflare.com/kv/reference/data-location/), [D1 locations](https://developers.cloudflare.com/d1/configuration/data-location/)
- Microsoft: [claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference)
- Amazon: [email service places](https://docs.aws.amazon.com/general/latest/gr/ses.html), [durable functions in more places](https://aws.amazon.com/about-aws/whats-new/2026/04/lambda-durable-functions-16-new-regions), [functions in a private network](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.md), [network prices](https://aws.amazon.com/vpc/pricing/), [database price](https://www.bytebase.com/dbcost/rds/instance/db.t4g.micro.md)
- [Neon's regions](https://neon.com/docs/introduction/regions)

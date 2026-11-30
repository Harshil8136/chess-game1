# How we build it: you decide, Claude builds

[Back to the index](README.md)

**You review and approve every choice; Claude does all the work in the codebase.** That means code, database changes, tests, documentation, checks and pushes. Each batch starts with its decisions in front of you and ends with short phone test steps. Nothing that costs money, adds a resource, or can't be undone happens without your yes.

## 1. The loop for every batch

```mermaid
sequenceDiagram
    autonumber
    participant Y as You
    participant C as Claude
    participant R as Oltrem repository
    participant P as Client portals
    C->>Y: Decision cards for the batch, each with a recommended option
    Y->>C: Approve, or pick another option
    C->>R: Build the whole batch: code, tests, docs, phone test steps
    C->>R: Full check (pnpm verify) must pass, then one push
    R->>P: Fleet update reaches every portal
    C->>Y: What changed + 5 to 10 minute phone test steps
    Y->>C: Works, or what to change
    C->>Y: Fixes, then the next batch's decisions
```

| Step | Who | Your time |
| --- | --- | --- |
| Decisions for the batch, each a card with options and a recommendation | You answer, Claude prepares | 5 to 15 minutes |
| Build: code, migrations, tests, documentation, budgets, the full check, the push | Claude | none |
| Phone test of what changed | You | 5 to 10 minutes |
| Feedback and fixes | You say what's off; Claude fixes | a few minutes |

**What this changes in the estimates.** The build hours in [03](03-oltrem-crm-feasibility.md) and [08](08-where-to-start.md) now become almost all Claude's session time. Your share drops to about 10% (decisions and phone tests), roughly **1 to 3 hours a batch**. The calendar is set mainly by how quickly decisions and phone tests come back. At about one batch a week, batches 0 to 6 take **7 to 10 weeks**.

## 2. What Claude never does without your yes

| Kind of step | Example |
| --- | --- |
| Anything that costs money | Workers Paid, Zero Trust seats, a paid outside service |
| A new Cloudflare resource, binding, secret or variable | A second database, a new queue, an API key |
| Raising a budget or a limit in the kit | Worker size, stylesheet size, daily job budget |
| A destructive database change | Dropping or renaming a column, deleting data |
| Changes to sign-in or the permission model's defaults | Who sees what by default |
| Publishing or sharing outside the project | Public docs, emails to clients |
| A new dependency | A new npm package |

Everything else (code, tests, docs, additive database changes, screens) Claude does and reports.

## 3. The decision register: batches 0 to 6

Every choice the first six batches need, with Claude's recommendation. You can approve them all at once, or one by one as each batch starts. Status is **Waiting for you** on all of them.

### Batch 0: make room

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-01 | Worker size budget (today about 1,024 KiB, nearly full) | Keep; raise by 50%; raise to 2 MiB | **Raise by 50%** | Room for the CRM modules; Cloudflare's own limit is far higher |
| D-02 | Stylesheet budget (today 208 KiB, nearly full) | Keep; raise to 256 KiB; raise to 320 KiB | **256 KiB** | Board, calendar and record page styles |
| D-03 | Where CRM background work runs (the daily job budget was about 449 of 450 runs on 28 Nov) | New scheduled jobs; ride on the existing tick; trim older jobs first | **Ride on the existing tick, and trim** | Stays inside the budget with no new cron trigger |

### Batch 1: object engine

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-04 | Records becomes the object engine | Evolve in place; build a new module beside it | **Evolve in place** | Keeps existing lists, permissions, audit, undo, CSV |
| D-05 | What the screens call it | "Lists"; "Objects"; "Tables" | **"Objects" in settings; each shows its own name (Companies, Deals)** | The standard term in HubSpot, Salesforce and Twenty |
| D-06 | New field types in this batch | Relation, money, person, tags, date and time, rating, address; formula and rollup later | **All seven now; formula and rollup in batch 3** | Enough for a real CRM; formulas need the views first |
| D-07 | Size limits | Fields per object 30 / 100 / 200; objects per company 100 / 200 | **100 fields, 200 objects** | Matches what small businesses use; keeps pages fast |
| D-08 | Fields that can be filtered and sorted quickly, per object | 5; 8; 12 | **8** | Each costs one extra row per save; 8 keeps saves cheap |

### Batch 2: record page and timeline

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-09 | How long the timeline stays in the database before moving to R2 | 6; 12; 24 months | **12 months** | Keeps the 500 MB database comfortable; older items still open from R2 |
| D-10 | How @mentions and follows notify | In the portal only; plus an email each time; plus a daily summary email | **In the portal, plus an optional daily summary** | Fits the quiet-portal rule; no email floods |

### Batch 3: views

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-11 | Moving a deal to Lost on the board | Just move; ask for a reason | **Ask for a reason (a short list plus "other")** | Win and loss reports need it |
| D-12 | Bulk edit size | 100; 500; 1,000 records at once | **500, with undo** | Fits the free plan's daily writes |

### Batch 4: "Sales CRM" in one press

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-13 | Default deal stages | Lead, Qualified, Proposal, Negotiation, Won, Lost; or your own list | **That list, editable after** | The common sales pipeline |
| D-14 | Money | One company currency; several currencies | **One company currency, set in Settings** | Simpler; multi-currency later if a client needs it |
| D-15 | Where the template appears | On for every portal; one press in Get started | **One press in Get started** | No surprise screens; extras stay off by default |

### Batch 5: record access

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-16 | What a standard staff member sees by default | Only their own records; their team's; everything | **Their team's** | Common default; Owners and the Vendor always see everything |
| D-17 | Sharing one record with a person outside its team | Allowed for the record's owner; managers only; off | **Record owner and managers** | Practical without loosening defaults |

### Batch 6: import and duplicates

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-18 | Largest import file on the free plan | 10,000; 50,000; 100,000 rows | **50,000 rows, run in the background** | About a day of the free plan's writes; bigger files on Workers Paid |
| D-19 | How duplicates are found | Email for people, web domain for companies; also by name | **Email and web domain; name only as a hint** | Few false matches |
| D-20 | Merging duplicates | Automatic; ask each time | **Ask each time** | A wrong merge is hard to undo |

### Across all batches

| # | Decision | Options | Recommended | Why |
| --- | --- | --- | --- | --- |
| D-21 | Where the work happens | This thread; a dedicated "Build Oltrem CRM" thread | **A dedicated thread** | Keeps the CRM build in one place you can find |
| D-22 | First client to test it | The current CRM client beside Twenty; your friend's portal; a sandbox | **Your friend's portal first, then the CRM client** | Real use without risking the client's daily work |
| D-23 | WhatsApp and Mexican e-invoicing | Early (after batch 6); later (after email sync) | **Later** | Email sync matters more for a CRM; WhatsApp follows |

## 4. How Oltrem's own rules shape the work

| Oltrem rule | Effect on this build |
| --- | --- |
| Work on `main`; a short branch only for stored data, sign-in or permission changes | Batches 1, 5 and 6 change stored data or permissions, so each goes through a short branch, merged fast-forward |
| `pnpm verify` green before every push | Claude runs it before each push; no gate skipped |
| Docs in the same commit | Each batch updates its module README, the phone test list and a record |
| Real data only, fail closed | No sample data in templates; empty states say what to do next |
| Phone first | Every new screen is designed for a phone first |
| One of each resource per client | All CRM data in the client's one database and one bucket |

## 5. To start

Approve the register (all recommended, or with changes by number), and the first step is batch 0 in a dedicated thread.

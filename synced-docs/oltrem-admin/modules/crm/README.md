# @oltrem/crm

The CRM: companies, contacts and deals, and the activities logged on them (notes, calls, meetings,
emails, tasks), linked to each other. Deals move through the stages of a pipeline, each with its
chance of winning, so an amount is also shown weighted; a deal in an open stage longer than the
stage allows is stalled. Any object takes custom fields.

## Using it

```ts
const crm = createCrm<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // crm.currency
  bucket: (env) => env.FILES, // a record's files, under crm/
  send: tell('crm', CRM_MESSAGE.id), // followers and mentions
  writesLeft: async (env) => rowsLeftToday(env), // null = no limit
  report: (error) => report(error, 'crm'),
});
const modules = [iam.module, /* ... */ withPages(crm.module, crmPages)];
```

It returns `store` and the manifest, stands on IAM and the audit log, adds settings
`crm.currency`, `crm.form_answers`, `crm.lead_owner` (a person or `team`, on `/crm/leads`),
`crm.case_hours` (`CASE_HOURS`), `crm.case_targets` (`CASE_PACE`: standard, half, double),
`crm.case_mailboxes` (none), `crm.buying_roles`, `crm.follow_up_days` (off, 2 to 14) and `crm.follow_up_text`, and jobs
`crm.purge` and `crm.follow_ups`; no secret or variable. No `bucket`: files refused; no
`send`: nobody told; `mailOn` makes Email actions Write links.

`store.fromAnswer(env, answer)` takes a website form answer (the template joins forms to it): by
email it adds or finds the contact and company, notes the answer, adds a "Reply to" task due now
and, in `deal` mode, a deal, in `case` mode a case (channel form, medium) instead of the task; each
only when none is open, owned by the lead owner if they read the CRM; with `team`, whoever reads it
with the fewest open leads, not anyone off today. The audit actor is the system.

Ten capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record,
pipeline and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (move to the bin, put
back), `crm.manage` (pipelines, stages, custom fields, products), `crm.money.read` (see deal amounts
and totals), `crm.money.edit` (change them), `crm.owner.edit` (reassign), `crm.bin.delete` (remove
from the bin for good; Owner floor) and `crm.export` (download a list, fresh sign-in, once the Owner
sets its window).
`crm.others.read` (`joins` read) is deals owned by others: without it lists, board, search, a
record's links, Today, Team, the bin and files show only deals they own, another's is not found, and
the deal tiles, reports and feed are refused; other objects are not narrowed. Without `crm.money.read` every amount the CRM
answers is null (timeline, CSV, custom money fields) and no list sorts or filters by one.

## The objects

Standard objects are typed tables. Limits: `LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned), industry, phone, city, country, owner |
| Contact | Name, email (one a contact), phone, job title, lifecycle stage (`LIFECYCLES`), company, owner; a company whose domain matches the address is linked (never free mail) |
| Email (H1) | With Mail, each kept message (not spam) and inbox reply links to its contacts and their companies (`store.mailKept`) and sets their last contacted day. The Email panel lists the newest 20 (a deal's: its contacts' and company's). Erase forgets them. Email actions open Write when Mail is on |
| Deal | Name, amount (smallest unit), currency, close date, stage, company, owner; likely amount, days in stage, stalled |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when, due, done; on up to 20 records |
| Case | A client's request: subject, status (`CASE_STATUSES`), priority, channel, company, contact, deal, owner; first-answer and solve targets (`CASE_TARGETS`) in business hours (`CASE_HOURS`; set on create and priority change), `dueAt` the next; a call, meeting or email logged on it answers it; mail to a `crm.case_mailboxes` address opens one per thread (sender made a contact; no robots, 5 a day each); more mail reopens it, our reply is its first answer; views Open, Mine, Late, No one on it, Waiting on client, Solved (counts: `/overview?of=cases`); a client sees theirs on their account page (subject, date, `CASE_CUSTOMER_WORDS`); Team counts open cases |
| Project | Work for a client or ourselves: name, status (`PROJECT_STATUSES`; Done or Cancelled set `doneAt`), client company (none is Internal), deal (linked both ways), owner, start and due days; late past its due day while open; its tasks are task activities logged on it, 50 on its Tasks panel (open first); views Open, Mine, Late, Internal, Unassigned, Done; a board by status |
| Pipeline | Up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days before a deal is stalled (`STALL_DAYS`, 14) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. A contact on a deal has a buying role (`crm.buying_roles`) as the label.
Removing moves a record to the bin (`crm_bin`: a copy with its links and timeline lines). After
`BIN_DAYS` (30) the daily `crm.purge` job erases it (50 a run; none while writes are low; an
empty bin sleeps a week); its files are not served meanwhile. A company with over 500 records is refused (`4308`). Put back, links
return where the other end remains; a taken address is refused (`4305`). Removed for good, its
timeline, files, followers and notes only on it go too. The privacy answer finds the bin.

The standard details (`DETAILS` in `src/types.ts`, migration 0119) add status (`STATUSES`),
source, address, LinkedIn, language and more; size, type, revenue, tax ID and payment terms on
companies; birthday on contacts; priority, billing and competitor on deals.
Last contacted and next activity are kept from activities. A won deal makes
its company and contacts clients. Views: `VIEWS_OF`; Renewing soon is 60 days or missed.

Custom fields (100 an object, `CRM_FIELD_KINDS`) keep values as JSON on the record; 8 an object
are filterable, through an index row a value. A field may be asked in the add
form; removed, it waits 30 days (**Put back**), then `crm.purge` drops its values.

## Timeline, files, followers and mentions

Each company, contact and deal keeps a timeline, newest first, 20 a page: made, changed, stage
moves, links, activities, files. `GET .../timeline?only=` narrows it (`activity`, `notes`,
`activities`, `deals`, `system`); a line an API key made carries the key's name as `byName`.

Files (`FILE_TYPES`, 10 MB, 50 a record) sit under `crm/<company>/<id>`; only a picture opens in place.

Following: the maker follows; any reader may. A change, stage move, activity or file reaches each
follower but the actor through `send` (notification or email, by choice). A note may mention up to
10 readers (`GET /people`).

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | Deal tiles (`/deal-figures`: open pipeline, won this quarter, win rate, average size and days; money right; 5 minutes). **Table** (quiet empty cells; a next step's site), **Board** (`?layout=board`: 20 a lane, closed 90 days; drag or Move; phone: stage chips, one lane, `?lane=`), **Calendar** (`?month=`: 3 a day, **+N more**, **No close date (N)**; phone agenda) |
| `/crm/clients` | Overview tab: four tiles, What needs you (`/overview`, one batch of 3 statements) |
| `/crm/contacts`, `/companies` | **Table** (name fixed; a head sorts, `&sort=&dir=`; late rows tinted; the total by the views) or **Board** by status; views, search, **Add** |
| `/crm/:object/:id` | A mark before the name (letters or an icon); the facts strip; three columns: About (coloured groups, empties folded), the middle's **Overview** (composer, Brief of the long texts, tasks, **Upcoming**, Email) / **Activity** (logged) / **History** (`&only=` notes, activities, deals, system), Related (count pills, unlink under "…", Portal access **Invite**); phone and panel `?tab=` with counts; **Follow**, **Call**, **Email**, **Add a deal**, **More** |
| `/crm/today` | **List** (`/due?list=1`): late band, figures, day by hour on the portal's clock (0188), **Done**, **Log a call**; **Board**: work by day |
| `/crm/team` | Each person: leads, clients, open deals, open and late activities, off today |
| `/crm/reports` | Deal tiles, pipeline by stage, won/lost and win rate by owner (90 days, `?days=30\|365`), won by month (12 months), activities per person (7 days); CSV each but the months |
| `/crm/contacts/import` | Rights first; **Continue with Google** or a CSV, any headings: **Match columns**, **Check**, then 50 rows a call with a bar; the result names skipped rows (**Copy**) |
| `/crm/:object/new` | What a related panel's **+ Add** opens: company filled in, linked back |
| `/crm/fields` | Custom fields (drag or Up/Down: `PUT /fields/order`; **Change** with its look: section, colours, bands, old after, 0187; **Remove**), built-in ones, removed ones (**Put back**); buttons only for `crm.manage` |

`/crm/bin` lists the bin (name, kind, the day it goes for good) with **Put back** and, for the
Owner, **Remove for good**. **Download CSV** (`crm.export`): the narrowed list, in pages of 1,000.
Counts stop at 1,001 (`COUNT_CAP`).

Every list has **Filter**: up to 12 rules as chips above the table, All or Any, `?filter=`; each
field kind has its conditions (`OPS_FOR`), dates in the portal's zone. **Columns** (`?cols=`) and ticks:
the bar sets stage (lost asks why), owner, close date, status or lifecycle, up to `BULK` (50);
**Undo** lasts 15 minutes. Bulk, Undo, restore and remove wait (`4307`) under 10,000 free writes
left, other saves under 2,000. Search and "contains" fit D1's 50-byte `LIKE`.

**Add** asks a few fields; **More details** has the rest; pasting a signature or address fills empty ones (`/ui/crm-add.js`), and an email or domain already here is named (`GET /same`); records to link are typed to find
(`RecordPicker`). A list asked with `count=0` skips its total. A record opened from a list opens in a panel (`data-peek`).
The sidebar has two rows under Customers: **Clients** (an overview, Contacts, Companies, Portal
access, Privacy requests) and **Sales** (Deals, Today, Reports, Quotes, Invoices). A contact or
company shows what the other parts hold for its people (`related`), and a deal by its own id too (`?deal=`); each Add opens a new quote or invoice for them.
`store.docEvent` writes a quote's or invoice's step (sent, resent, accepted, declined, withdrawn, paid, void) as one done activity (deal, else contact, company or address): **email** for sent and resent, **note** for the rest. `store.dealWon` moves a deal to its pipeline's won stage when a customer accepts a quote (the quotes setting is off by default), with the quote's total as its amount when the currencies match, unless the won stage asks for what it lacks. Both skip below the write floor and never throw.
Home: CRM steps in Get started (`onboarding`, `crm.manage`; leads need `formsOn`); figures `deals`, `clients`.

## The routes

All under `/api/crm`; the manifest lists each with its summary (`/schema` tells AI apps the
fields and conditions). Each object has its list, `export`, `bulk` and `/undo/:id` (`crm.bulk.edit`), `/:id` and links; `POST /contacts/import` needs `crm.import.edit`.
`GET /feed/:object` (`crm.export`), the Power BI and Excel feed: flat rows of deals, companies, contacts or activities, 1,000 a page by id, CSV or `?format=json`, `?after=` (the `Link` header, JSON `next`). A key reads it at `/hooks/api/crm/feed/deals` unless the fresh sign-in window is on.
`GET /pipelines` also gives the buying `roles`.
AI apps ask first for bulk, Undo, restore, import and any change to fields, pipelines or stages;
`createCrm({ ai })` adds Summarise and Suggest a next step to contact and deal pages (`POST /contacts|deals/:id/ai/summarise|next-step`, `GET /ai/state`) for `crm.read` with `ai.assistant.run`, from the timeline as that person sees it; a next step is only a proposed task. Closed AI shows its reason.
The AI guide offers `find_contacts`, `add_contact`, `find_deals` and `log_crm_activity`.

**Draft follow-ups** (`crm.follow_up_days`, off): daily, `crm.follow_ups` (50 a run) gives a contact whose newest thread is ours, N to N+14 days old, a task "Follow up: <subject>" with `crm.follow_up_text` and `data.follow_up`; **Send follow-up** opens Write. Nothing sends by itself.

Products (0152), what quote and invoice lines are taken from: the Products page (`/crm/products`,
Sales tabs) and `GET /products` (`crm.read`; `after`, `limit`, `archived=1`, `q` starts a name or
code, or is any word of them), `GET /products/:id`; `POST /products`, `PATCH /products/:id`, `POST /products/:id/archive` and
`/restore` need `crm.manage`. Name, code (SKU, unique when not empty), description, unit, price, 20
details. The price and the quantity `breaks` (0168: up to 10 of `{from >= 2, price}`, `from` rising, applied on a line's quantity) are `null` without `crm.money.read`, set only with `crm.money.edit`. Archived,
never removed. Client prices (0169) replace price and breaks on that company's quotes and invoices, same money
rights: `GET /products/:id/prices`, `PUT`/`DELETE /products/:id/prices/:companyId`, `GET /products/prices?company=`. `store.exists` says which deal, company and contact ids are in the company.

Module parts: search, and the privacy answer (contacts by email). Every change is audited with
ids and field keys only, never values (`crm.<object>-create`, `crm.link`, `crm.erase`...). A stage move keeps the stages by id and
the days in the old one. Undo reads a bulk change's timeline lines.

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |
| `0115` | `crm_timeline`, `crm_files`, `crm_follows` |
| `0118` | `crm_bin`; foreign-key-first indexes; `crm_stages.required`, `crm_deals.lost_reason`; a partial index of activity lines |
| `0121`, `0122`, `0126`, `0128` | Indexes (linked lines, bin, board lanes, closed deals, calls, due activities); `renews_on` |
| `0137`, `0138`, `0139` | Fields: `help`, `in_add`, `removed_at`; ten ready-made details; owner indexes (Team, Unassigned, shared leads) |
| `0140` | `crm_search` (full-text, no content) and `crm_owner_counts`, kept by triggers, so search, Team, board totals and the pipeline report read a few rows at 100,000 contacts. From 3 letters search matches word starts, each needed |
| `0144` | Activities join `crm_search`; Clients overview indexes. |
| `0145` | `crm_cases`; triggers keep `due_at`, `crm_search` (kind 5) and the counts; Open/Solved indexes lead with a nulled column. |
| `0146` | `crm_projects`; triggers keep `crm_search` (kind 6) and the counts; open, late (partial), client and deal indexes |
| `0147` | Mine, Unassigned: one (owner, updated) range; Overdue: one partial next-activity range. One or two letters search the newest 2,000 (`SHORT_SCAN`) |
| `0148` | `crm_emails`, the Email panel's rows (H1): no message copy, one index |
| `0152` | `crm_products`: unique code when not empty |
| `0168`, `0169` | `crm_products.breaks`; name and code search indexes; `crm_product_prices` |
| `0177` | `crm_emails_stale`: sent threads by day, for the follow-up job |
| `0179` | `crm_cases.thread_id` (support mail) |
| `0187`, `0188`, `0189` | `crm_fields.look`; open activities by due day; products in `crm_search` (any word) |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key), `4306` a stage needs
more first, `4307` too few database writes left today, `4308` too much linked to remove.

Not built yet: pages for a stage's required fields and a lost reason on one move (the API takes them); record access; duplicates; automatic sequences by choice.

## Tests

`test/crm.test.ts` (manifest, records, rights), `views`, `team`, `emails`, `scale` (rows at 100,000 contacts), `reporting`, `safety`, `products`, `timeline`, and the pages on the real API; the template's screens test holds each list, a record and the fields page to 10 queries.

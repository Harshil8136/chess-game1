# @oltrem/crm

The CRM: companies, contacts and deals, and the activities logged on them (notes, calls, meetings,
emails, tasks), linked to each other. Deals move through the stages of a pipeline, each stage with
its chance of winning, so a deal's amount is also shown weighted; a deal that sits in an open stage
longer than its stage allows is stalled. Any object takes custom fields.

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

It returns `store` and the manifest, stands on IAM and the audit log, and adds settings
`crm.currency`, `crm.form_answers`, `crm.lead_owner` (picked on `/crm/leads`: a person, or `team`), `crm.case_hours` (`CASE_HOURS`) and `crm.case_targets` (`CASE_PACE`: standard, half, double), `crm.buying_roles` and job `crm.purge`; no secret or variable. Without
`bucket` files are refused, without `send` nobody is told.

`store.fromAnswer(env, answer)` takes a website form answer (the template joins forms to it): by
email it adds or finds the contact and company, notes the answer, adds a "Reply to" task due now
and, in `deal` mode, a deal, in `case` mode a case (channel form, medium) instead of the task; each
only when none is open, owned by the lead owner if they read the CRM; with `team`, whoever reads it
with the fewest open leads, skipping anyone off today (`away`, from time off). The audit actor is the system.

Ten capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record,
pipeline and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (move to the bin, put
back), `crm.manage` (pipelines, stages, custom fields, products), and
`crm.money.read` (see deal amounts and totals), `crm.money.edit` (change them), `crm.owner.edit`
(reassign), `crm.bin.delete` (remove from the
bin for good; Owner floor) and `crm.export` (download a list, fresh sign-in, once the Owner sets its
window). The first three `joins` `crm.read` or `crm.edit`, so roles holding those got them.
`crm.others.read` (`joins` read) is deals owned by others: without it lists, board, search, a
record's links, Today, Team, the bin and files show only deals they own, another's is not found, and
the deal tiles, reports and feed are refused. Contacts, companies, cases and projects are not narrowed, and deal names linked on cases, projects and activities stay visible. Without
`crm.money.read` every amount the CRM answers is null (the timeline's, the CSV's, custom money
fields') and no list sorts or filters by one.

## The objects

Standard objects are typed tables. Limits: `LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned), industry, phone, city, country, owner |
| Contact | Name, email (one a contact), phone, job title, lifecycle stage (`LIFECYCLES`), company, owner; a company whose domain matches the address is linked (never free mail) |
| Email (H1) | With Mail, each kept message (never spam) and inbox reply links to its contacts and their companies (`store.mailKept`) and writes their last contacted day. Their Email panel lists the newest 20: subject and a Mail link for `mail.read` holders, else In or Out and when. Erase forgets them |
| Deal | Name, amount (smallest unit), currency, close date, stage, company, owner; likely amount, days in stage, stalled |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when, due, done; on up to 20 records |
| Case | A client's request or problem: subject, status (`CASE_STATUSES`), priority, channel, company, contact, deal, owner; first-answer and solve targets (`CASE_TARGETS`) in business hours (`CASE_HOURS`, the portal zone; set on create and on a priority change), `dueAt` the next one; a call, meeting or email logged on it is its first answer; views Open, Late (most overdue first), Solved; a client sees theirs on their account page (subject, date, state in `CASE_CUSTOMER_WORDS`, never the notes); Team counts open cases |
| Project | Work for a client or ourselves: name, status (`PROJECT_STATUSES`; Done or Cancelled set `doneAt`), client company (none is Internal), deal (linked both ways), owner, start and due days; late past its due day while open; its tasks are task activities logged on it, 50 on its Tasks panel (open first), ticked or added there; views Open, Mine, Late, Internal, Unassigned, Done; a board by status. |
| Pipeline | Up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days before a deal is stalled (`STALL_DAYS`, 14) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. A contact on a deal has a buying role (`crm.buying_roles`) as the label.
Removing moves a record to the bin (`crm_bin`: a copy with its links and timeline lines). After
`BIN_DAYS` (30) the daily `crm.purge` job erases it (50 a run; none while writes are low; an
empty bin sleeps a week); its files are not served meanwhile. A company with over 500 records on it is refused (`4308`). Put back, links
return where the other end remains; a taken address is refused (`4305`). Removed for good, its
timeline, files, followers and notes logged only on it go too. The privacy answer finds the bin.

The standard details (`DETAILS` in `src/types.ts`, migration 0119) add status (`STATUSES`),
source, address, LinkedIn, language and more; size, type, revenue, tax ID and payment terms on
companies; birthday on contacts; a contact's address is hidden; priority, billing and competitor on deals.
Last contacted and next activity are kept from activities in each write's batch. A won deal makes
its company and the deal's contacts clients. Renewal date: view Renewing soon (60 days or
missed). Views: `VIEWS_OF`.

Custom fields (100 an object, `CRM_FIELD_KINDS`) keep values as JSON on the record; 8 an object
are filterable, through an index row a value. A field has help text and may be asked in the add
form; removed, it waits 30 days (**Put back**), then `crm.purge` drops its values.

## Timeline, files, followers and mentions

Each company, contact and deal keeps a timeline, newest first, 20 a page: made, changed, stage
moves, links, activities, files.

Files (`FILE_TYPES`, 10 MB each, 50 a record) sit under `crm/<company>/<id>`; only a picture
opens in place (`?inline=1`).

Following: the maker follows; any reader may. A change, stage move, activity
or file reaches each follower but the actor through `send` (notification or email, by choice). A
note may mention up to 10 readers (`GET /people`).

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | Deal tiles above every layout (`/deal-figures`: open pipeline, won this quarter, win rate, average size and days, 90 days; amounts need the money right, kept 5 minutes). One press makes the first pipeline. **Table**, **Board** (`?layout=board`: 20 a lane, closed 90 days; drag or Move; pencil: Quick edit; phone: stage chips, one lane, `?lane=`), **Calendar** (`?month=`: 3 a day, **+N more**, **No close date (N)**; phone agenda) |
| `/crm/contacts`, `/companies` | **Table** (name fixed) or **Board** by status; views, search, **Add** |
| `/crm/:object/:id` | Three columns (About: groups as coloured blocks, each field with its icon, a country its flag, LinkedIn its mark, a website its initial; phone, email and links with call or open and copy; a pencil a field, empties folded; a note box, **Upcoming** over history; Related), phone `?tab=`; **Call**, **Email**, **Add a deal**, **More** (Remove) |
| `/crm/today` | **List**: due work, late deals, **Log call**; **Board**: work by day |
| `/crm/team` | Each person: leads, clients, open deals, open and late activities, off today; a number opens their list |
| `/crm/reports` | Deal tiles, pipeline by stage, won/lost by owner and win rate by owner and pipeline (90 days), won by month (12 months), activities per person (7 days); CSV each but the months |
| `/crm/contacts/import` | **Continue with Google** (read once) or a CSV (template to download); known emails skipped |
| `/crm/:object/new` | The page a related panel's **+ Add** opens: company filled in, linked back (`?link=`) |
| `/crm/fields` | Custom fields (**Change**, **Remove**), built-in ones, removed ones (**Put back**); buttons only for `crm.manage` |

`/crm/bin` lists the bin (name, kind, the day it goes for good) with **Put back** and, for the
Owner, **Remove for good**. **Download CSV** (`crm.export`): all of the narrowed list, in pages of 1,000.
Counts stop at 1,001 (`COUNT_CAP`).

Every list has **Filter**: up to 12 rules as chips above the table, All or Any, `?filter=`; each
field kind has its conditions (`OPS_FOR`), dates in the portal's zone. Common fields first; a quick pick is one press. **Columns** (`?cols=`) and ticks:
the bar sets stage (lost asks why), owner, close date, status or lifecycle, up to `BULK` (50);
**Undo** lasts 15 minutes. Bulk, Undo, restore and remove wait (`4307`) under 10,000 free writes
left, other saves under 2,000. Search and "contains" fit D1's 50-byte `LIKE`.

**Add** asks a few fields; **Show all fields** has the rest; records to link are typed to find
(`RecordPicker`). A record opened from a list opens in a panel (`data-peek`).
The sidebar has two rows under Customers: **Clients** (an overview, Contacts, Companies, Portal
access, Privacy requests) and **Sales** (Deals, Today, Reports, Quotes, Invoices). A contact or
company shows what the other parts hold for its people (`related`), and a deal by its own id too (`?deal=`), with no email at all; each Add opens a new quote or invoice with the deal, company and contact it is for.
`store.docEvent` writes a quote's or invoice's step (sent, resent, accepted, declined, withdrawn, paid, void) as one done activity on the deal, else the contact, else the company, else the contact by address: **email** for sent and resent, **note** for the rest, created by the portal, the page in its body. `store.dealWon` moves a deal to its pipeline's won stage when a customer accepts a quote (the quotes setting is off by default), with the quote's total as its amount when the currencies match and the usual stage line; it leaves a deal alone whose won stage asks for what it lacks. Both skip below the write floor and never throw.
Home's Get started lists CRM steps (`onboarding`, `crm.manage`); the leads one needs `formsOn`.

## The routes

All under `/api/crm`; the manifest lists each with its summary (`/schema` tells AI apps the
fields and conditions). Each object has its list, `export`, `bulk` and `/undo/:id` (`crm.bulk.edit`), `/:id` and links; `POST /contacts/import` needs `crm.import.edit`.
`GET /feed/:object` (`crm.export`) is the Power BI and Excel feed: deals, companies, contacts or activities as flat rows, 1,000 a page in id order, CSV or `?format=json`, `?after=` to continue; the next page's address is in the `Link` header and the JSON `next`, none on the last page. A key reads it through `/hooks/api/crm/feed/deals` while the portal's fresh sign-in window is off (the default); with it on, a key is refused.
`GET /pipelines` also gives the buying `roles`, so a deal's or contact's page needs no call of its own.
AI apps ask first for bulk, Undo, restore, import and any change to fields, pipelines or stages;
the AI guide offers `find_contacts`, `add_contact`, `find_deals` and `log_crm_activity`.

Products (0152), what quote and invoice lines are taken from: the Products page (`/crm/products`,
Sales tabs; add, open, archive, restore) and `GET /products` (`crm.read`; `after`,
`limit`, `archived=1`, `q` starts a name or code), `GET /products/:id`; `POST /products`, `PATCH /products/:id`, `POST /products/:id/archive` and
`/restore` need `crm.manage`. Name, code (SKU, unique when not empty), description, unit, price, 20
details. The price and the quantity `breaks` (0168: up to 10 of `{from >= 2, price}`, `from` rising;
the editor applies them on a line's quantity) are `null` without `crm.money.read`, set only with `crm.money.edit`. Archived,
never removed. Client prices (0169), instead of price and breaks on that company's quotes and invoices, same money
rights: `GET /products/:id/prices`, `PUT`/`DELETE /products/:id/prices/:companyId`, `GET /products/prices?company=` for the editor. `store.exists` says which deal, company and contact ids are in the company.

Module parts: search, and the privacy answer (contacts by email). Every change is audited with
ids and field keys only, never values (`crm.<object>-create`, `crm.link`, `crm.erase` and so on). A stage move keeps the stages by id and
the days in the old one (`stage` on its line). Undo reads a bulk change's timeline lines (its batch).

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |
| `0115` | `crm_timeline`, `crm_files`, `crm_follows` |
| `0118` | `crm_bin`; foreign-key-first indexes; `crm_stages.required`, `crm_deals.lost_reason`; a partial index of activity lines |
| `0121`, `0122`, `0126`, `0128` | Indexes (linked lines, bin, board lanes, closed deals, calls, due activities); drops `crm_deals_board`; `renews_on`, indexed |
| `0137` | Fields: `help`, `in_add`, `removed_at` |
| `0138` | Ten ready-made details |
| `0139` | Owner indexes (Team, Unassigned, shared leads) |
| `0140` | `crm_search` (full-text, no content) and `crm_owner_counts`, kept by triggers, so search, Team, board totals and the pipeline report read a few rows at 100,000 contacts. From 3 letters search matches word starts, each word needed; else it reads the rows |
| `0144` | Activities join `crm_search`; Clients overview indexes. |
| `0145` | `crm_cases`; triggers keep `due_at`, `crm_search` (kind 5) and the counts; Open/Solved indexes lead with a nulled column. |
| `0146` | `crm_projects`; triggers keep `crm_search` (kind 6) and the counts; open, late (partial), client and deal indexes |
| `0147` | Mine, Unassigned: one (owner, updated) range per object; Overdue: one partial next-activity range. One or two letters search the newest 2,000 (`SHORT_SCAN`) |
| `0148` | `crm_emails`, the Email panel's rows (H1): no message copy, one index for the newest 20 |
| `0152` | `crm_products`: unique code when not empty |
| `0168`, `0169` | `crm_products.breaks`; name and code search indexes; `crm_product_prices` |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key), `4306` a stage needs
more first, `4307` too few database writes left today, `4308` too much linked to remove.

Not built yet: products in search; email sync, pages for a stage's required fields and a lost reason on one move
(the API takes them), record access, duplicates, full-text search.

## Tests

| File | Covers |
|---|---|
| `test/crm.test.ts` | Manifest, records, links, fields, lists, rights, details |
| `test/views.test.ts`, `team.test.ts` | Views, filters, the board, bulk changes; Team counts, shared leads |
| `test/emails.test.ts` | Mail's messages linked to contacts and companies, last contacted, erase |
| `test/scale.test.ts` | 100,000 contacts: rows read per route (feed pages too) and written per save, refill after a restore; 30,000 deals: /reports reads ~55k cold (no stored totals until a real list passes ~10k rows) |
| `test/reporting.test.ts` | Deal tiles, win rate, months, the feed's pages and rights |
| `test/safety.test.ts` | Money and owner rights, CSV, the bin, caps |
| `test/products.test.ts` | Products: rights, codes, prices, archive, link ids |
| `test/timeline.test.ts` | Timeline, follow, who is told, mentions, files |
| `test/pages.test.ts`, `lists`, `layouts`, `forms`, `phase8.test.ts` | Every page on the real API; pills, board, month, quick add |

The template's screens test holds each list, a record and the fields page to 10 queries.

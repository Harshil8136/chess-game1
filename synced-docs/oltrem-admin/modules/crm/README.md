# @oltrem/crm

The CRM: companies, contacts and deals, and the activities logged on them (notes, calls, meetings,
emails, tasks), linked to each other. Deals move through the stages of a pipeline, each stage with
its chance of winning, so a deal's amount is also shown weighted; a deal that sits in an open stage
longer than its stage allows is stalled. Any object takes custom fields. Built in the CRM
plan's phases 1 to 3 and the safety pass (2026-12-05).

## Using it

```ts
const crm = createCrm<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // crm.currency
  bucket: (env) => env.FILES, // a record's files, under crm/
  send: tell('crm', CRM_MESSAGE.id), // followers and mentions, by notification and email
  writesLeft: async (env) => rowsLeftToday(env), // System health's reading; null = no limit
  report: (error) => report(error, 'crm'),
});
const modules = [iam.module, /* ... */ withPages(crm.module, crmPages)];
```

It returns `store` and the manifest, stands on IAM and the audit log, and adds one setting
(`crm.currency`, empty: the portal's currency) and a second, `crm.form_answers`, and one job, `crm.purge`; no secret or variable. Without
`bucket` files are refused, without `send` nobody is told.

Website form answers: `store.fromAnswer(env, answer)` takes an answer from `@oltrem/forms` (the
template joins them; the CRM reads no forms table). With an email address it adds the contact and
its company (source `website`) or finds the one there, notes the answer on its timeline and, when
`crm.form_answers` is `deal`, starts a deal; `off` does nothing. The audit actor is the system.

Nine capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record,
pipeline and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (move to the bin,
put back), `crm.manage` (pipelines, stages and custom fields), and since the safety pass
`crm.money.read` (see deal amounts and totals), `crm.money.edit` (change them),
`crm.owner.edit` (give a record to someone else; the maker may own what they add),
`crm.bin.delete` (remove from the bin for good; Owner floor) and `crm.export` (download a list,
fresh sign-in, once the Owner sets its window). The first three `joins` `crm.read` or `crm.edit`, so roles holding those got them.
Without `crm.money.read` every amount the CRM answers is null (the timeline's and the CSV's too)
(custom money fields too) and no list sorts or filters by one; the pages leave out what `GET /rights` says one may not use.

## The objects

Standard objects are typed tables. Limits: `LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned), industry, phone, city, country, owner |
| Contact | Name, email (one a contact), phone, job title, lifecycle stage (`LIFECYCLES`), company, owner; a company whose domain matches the address is linked (never free mail) |
| Deal | Name, amount (smallest unit), currency, close date, stage, company, owner; likely amount, days in stage, stalled |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when, due, done; on up to 20 records |
| Pipeline | Up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days before a deal is stalled (`STALL_DAYS`, 14) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. 
Removing moves a record to the bin (`crm_bin`: a copy with its links and timeline lines). After
`BIN_DAYS` (30) the daily `crm.purge` job erases it (50 a run; none while writes are low; an
empty bin sleeps a week); its
files are not served meanwhile. A company with over 500 records on it is refused (`4308`). Put back, links
return where the other end remains; a taken address is refused (`4305`). Removed for good, its
timeline, files, followers and notes logged only on it go too. The privacy answer finds the bin.

The standard details (`DETAILS` in `src/types.ts`, migration 0119) add status (`STATUSES`),
source, address, LinkedIn and more; size, type and revenue on companies; next step on deals.
Last contacted and next activity are kept from activities in each write's batch. A won deal makes
its company and the deal's contacts clients. Views Leads, Clients, Follow-up overdue: `VIEWS_OF`.

Custom fields (100 an object, `CRM_FIELD_KINDS`) keep values as JSON on the record; 8 an object
are filterable, through an index row a value.

## Timeline, files, followers and mentions

Each company, contact and deal keeps a timeline, newest first, 20 a page: made, changed, stage
moves, links, activities, files.

Files (`FILE_TYPES`, 10 MB each, 50 a record) sit under `crm/<company>/<id>`; only a picture
opens in place (`?inline=1`).

Following: the maker follows a record; any reader may follow or stop. A change, stage move,
activity or file reaches each follower but the actor through `send` (notification or email, by
their choice). A note may mention up to 10 readers (`GET /people`). The message names and links
the record, never the note's words.

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | One press makes the first pipeline. **Table**, **Board** (`?layout=board`: 20 a lane, closed 90 days; drag or the move button; a phone shows stage chips and one lane, `?lane=`), **Calendar** (`?month=`: 3 a day, then **+N more**, **No close date (N)**; an agenda on a phone) |
| `/crm/contacts`, `/companies` | Views, search, **Add**, the table with the name column fixed |
| `/crm/:object/:id` | Three columns (About: a pencil per field, empty ones folded; a one-line note box, **Upcoming** above history; Related), `?tab=` on a phone; **Call**, **Email**, **Add a deal**, **More** (Remove) |
| `/crm/today` | Overdue, due today and stalled deals, each with **Done** or **Open** |
| `/crm/reports` | Open pipeline by stage, won and lost by owner (90 days), activities per person (7 days); **Download CSV** each |
| `/crm/contacts/import` | **Continue with Google** (read once) or a CSV (template to download); known emails skipped |
| `/crm/:object/new` | The page a related panel's **+ Add** opens: company filled in, linked back (`?link=`) |
| `/crm/fields` | Each object's custom fields; **Add a field** (also on a record, an add form, a table's +), **Remove** |

`/crm/bin` lists the bin (name, kind, the day it goes for good) with **Put back** and, for the
Owner, **Remove for good** (confirmed); every list links to it. **Download CSV** (with
`crm.export`) gives the narrowed list, 1,000 rows. Counts stop at 1,001 (`COUNT_CAP`); search
waits for three letters and counts nothing.

Every list has **Filter**: up to 12 rules as chips above the table, All or Any, `?filter=`; each
field kind offers its own conditions (is, contains, between, any of, me, overdue, last or next N
days, this week, empty...), dates by the portal's time zone. **Columns** (`?cols=`) and ticks:
the bar sets stage (lost asks why), owner, close date, status or lifecycle, up to `BULK` (50);
**Undo** lasts 15 minutes. Bulk, Undo, restore and remove wait (`4307`) under 10,000 free writes
left, other saves under 2,000. Search and "contains" fit D1's 50-byte `LIKE`.

**Add** asks a few fields; **Show all fields** has the rest.

A record opened from a list opens in a panel beside it (`data-peek`), with previous and next.
The sidebar shows two rows under Customers: **Clients** (an overview, Contacts, Companies, and the customers module's Portal access and
Privacy requests) and **Sales** (Deals, Today, Reports, Quotes, Invoices). A contact or company
shows what the other parts hold for its people (`related`); the CRM answers the same for them.

## The routes

All under `/api/crm`; the manifest lists each with its summary. Each object has its list
(`q`, `owner`, `view`, `filter`, `sort` and more), `export`, `bulk`, `/:id` and links; then
`/pipelines`, `/fields`, `/files/:id`, `/people`, `/board`, `/undo/:batch`, `/rights`, `/bin`,
`/schema` (fields and conditions, for AI apps), `/start`, `/today`, `/reports` (`/reports/:kind/export`), `/contacts/known`, `/contacts/import`.
AI apps ask first for bulk, Undo, restore and import.

Module parts: search, and the privacy answer (contacts by email). Every change is audited with
ids and field keys only, never values (`crm.<object>-create`, `crm.link`, `crm.erase` and so on). A stage move keeps the stages by id and
the days in the old one (`stage` on its line). A bulk change writes one timeline line per record
(its batch), which is what Undo reads.

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |
| `0115` | `crm_timeline` (filled with the activities already linked), `crm_files`, `crm_follows` |
| `0118` | `crm_bin`; foreign-key-first indexes; `crm_stages.required`, `crm_deals.lost_reason`; a partial index of activity lines |
| `0121` | Indexes: linked lines by the other record, bin by age, board lanes, closed deals |
| `0122` | Drops `crm_deals_board`, a prefix of the lane index |
| `0126` | Partial indexes for calls and open due activities (Today, reports) |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key), `4306` a stage needs
more first, `4307` too few database writes left today, `4308` too much linked to remove.

Not built yet: email sync, pages for a stage's required fields and a lost reason on one move
(phase 4; the API takes them), record access, duplicates, Stalled by the pipeline's average, full-text search.

## Tests

| File | Covers |
|---|---|
| `test/crm.test.ts` | Manifest, records, deals, links, custom fields, lists, rights, details, dates |
| `test/views.test.ts` | Views, filters, the board, bulk changes |
| `test/safety.test.ts` | Money and owner rights, CSV, the bin and its job, caps, write reserve |
| `test/timeline.test.ts` | Timeline, follow, who is told, mentions, files |
| `test/pages.test.ts` | Every page on the real API |
| `test/lists`, `layouts`, `forms.test.ts` | Pills, board, month, quick add |

The template's screens test holds each list, a record and the fields page to 10 queries.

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
(`crm.currency`, default `USD`), no secret, variable or job. Without
`bucket` files are refused, without `send` nobody is told.

Nine capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record,
pipeline and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (move to the bin,
put back), `crm.manage` (pipelines, stages and custom fields), and since the safety pass
`crm.money.read` (see deal amounts and totals), `crm.money.edit` (change them),
`crm.owner.edit` (give a record to someone else; the maker may own what they add),
`crm.bin.delete` (remove from the bin for good; Owner floor) and `crm.export` (download a list,
fresh sign-in). The first three `joins` `crm.read` or `crm.edit`, so roles holding those got them.
Without `crm.money.read` every amount the CRM answers is null (the timeline's and the CSV's too)
and no list sorts or filters by one; the pages leave out what `GET /rights` says one may not use.

## The objects

Standard objects are typed tables (indexed SQL). Limits are `LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned), industry, phone, city, country, owner |
| Contact | Name, email (one a contact), phone, job title, lifecycle stage (`LIFECYCLES`), company, owner; a company whose domain matches the address is linked (never free mail) |
| Deal | Name, amount (smallest unit) and currency, close date, pipeline and stage, company, owner; read with the stage's chance, likely amount, days in stage, stalled |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when it happened, due, done; logged on up to 20 records at once |
| Pipeline | Name and up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days a deal may stay before it is stalled (default `STALL_DAYS`, 14; the Owner's choice of 2026-12-04) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. 
Removing moves a record to the bin (`crm_bin`: a copy with its links and timeline lines). After
`BIN_DAYS` (30) it goes for good at the next removal or bin visit (10 at a time). Put back, links
return where the other end remains; a taken address is refused (`4305`). Removed for good, its
timeline, files, followers and notes logged only on it go too. The privacy answer finds the bin.

The standard details (`DETAILS` in `src/types.ts`, migration 0119) add status (`STATUSES`),
source, address, LinkedIn and more; size, type and revenue on companies; next step on deals.
Last contacted and next activity are kept from activities in each write's batch. A won deal makes
its company and the deal's contacts clients. Views Leads, Clients, Follow-up overdue: `VIEWS_OF`.

Custom fields (100 an object, `CRM_FIELD_KINDS`) keep values as JSON on the record; 8 an object
are filterable, through an index row a value.

## Timeline, files, followers and mentions

Each company, contact and deal keeps a timeline, newest first, 20 a page: made, fields changed
(standard ones with old and new words, custom ones by name), stage moves, links, activities,
files. Removing an activity or a file takes its line.

Files (`FILE_TYPES`, 10 MB each, 50 a record) sit under `crm/<company>/<id>`; a download is an
attachment with no sniffing, only a picture opens in place (`?inline=1`).

Following: the maker follows a record; any reader may follow or stop. A change, stage move,
activity or file reaches each follower but the actor through `send` (notification or email, by
their choice). A note may mention up to 10 people who read the CRM (`GET /people`), told the same
way. The message names and links the record, never the note's words.

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | One press makes the first pipeline. **Table**, **Board** (`?layout=board`: 20 a lane, closed 90 days; **Move to** or drag), **Calendar** (`?month=`) |
| `/crm/contacts`, `/companies` | Views, search, **Add**, the table with status, owner, last contacted, next activity |
| `/crm/:object/:id` | Head facts in colour; **Activity** beside **Related** and **About** on a computer, by `?tab=` on a phone; **Log an activity**, **Call**, **Email**, **Add a deal**, **Change**, **Remove** |
| `/crm/:object/new` | The page a related panel's **+ Add** opens: company filled in, linked back (`?link=`) |
| `/crm/fields` | Each object's custom fields; **Add a field**, **Remove** |

`/crm/bin` lists the bin (name, kind, the day it goes for good) with **Put back** and, for the
Owner, **Remove for good** (confirmed); every list links to it. **Download CSV** (with
`crm.export`) gives the narrowed list, 1,000 rows. Counts stop at 1,001 (`COUNT_CAP`); search
waits for three letters and counts nothing.

Every list has **Filter** (5 rules, All or Any, `?filter=`), **Columns** (`?cols=`) and ticks:
the bar sets stage (lost asks why), owner, close date, status or lifecycle, up to `BULK` (50);
**Undo** lasts 15 minutes. Bulk, Undo and restore wait (`4307`) under 10,000 free writes left.

A record opened from a list opens in a panel beside it (`data-peek`), with previous and next;
**Open as a page** leads to the full page (to attach a file).

The sidebar shows them under Customers, as tabs of one Sales row.

## The routes

All under `/api/crm` (the manifest lists each with its summary). Each object has `GET` and `POST
/<object>` (list with `q`, `owner`, `company`, `lifecycle`, `pipeline`, `stage`, `view`, `filter`,
`month`, `sort`, `dir`, `limit`, `offset`), `/<object>/export`, `/<object>/bulk`, `/<object>/:id`
and its links; companies, contacts and deals their `timeline`, `follow` and `files`. Then
`/pipelines`, `/stages/:id`, `/fields`, `/files/:id`, `/people`, `/board`, `/undo/:batch` (one's
own bulk change, 15 minutes; `{ undone, of }`), `/rights` and `/bin`.

Module parts: search (companies, contacts and deals), and the privacy answer (contacts by email).
Every change is audited with ids and field keys only, never values (`crm.<object>-create`,
`-update`, `-remove`, `-bulk`, and `crm.link`, `crm.follow`, `crm.file-add`, `crm.bulk-undo`,
`crm.restore`, `crm.erase`, `crm.export` and the like). A stage move keeps the stages by id and
the days in the old one (`stage` on its line). A bulk change writes one timeline line per record
(its batch), which is what Undo reads.

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |
| `0115` | `crm_timeline` (filled with the activities already linked), `crm_files`, `crm_follows` |
| `0118` | `crm_bin`; foreign-key-first indexes; `crm_stages.required`, `crm_deals.lost_reason`; a partial index of activity lines |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key), `4306` a stage needs
more first, `4307` too few database writes left today.

Not built yet: email sync, pages for a stage's required fields and a lost reason on one move
(phase 4; the API takes them), record access (custom money fields stay shown to every reader
until then), import and duplicates, Stalled by the pipeline's average, full-text search.

## Tests

| File | Covers |
|---|---|
| `test/crm.test.ts` | The manifest; records checked; deals placed, timed, won; links; custom fields; lists; rights; details, won follow-up, contact dates |
| `test/views.test.ts` | Preset views; filters, All and Any, refusals; the board; bulk changes |
| `test/safety.test.ts` | Money and owner rights; CSV; the bin; capped counts; write reserve, bulk cap |
| `test/timeline.test.ts` | Timeline lines, paging, follow, who is told, mentions, files |
| `test/pages.test.ts` | Every page on the real API: lists, forms, a record's parts, add from a panel, the board, bulk and Undo, the bin |

The template's screens test holds each list, a record and the fields page to 10 queries.

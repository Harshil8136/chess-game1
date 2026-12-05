# @oltrem/crm

The CRM: companies, contacts and deals, and the activities logged on them (notes, calls, meetings,
emails, tasks), linked to each other. Deals move through the stages of a pipeline, each stage with
its chance of winning, so a deal's amount is also shown weighted; a deal that sits in an open stage
longer than its stage allows is stalled. Any object takes custom fields. Phases 1 and 2 of the
CRM plan (2026-12-04): the data core, the lists, and each record's page with its timeline, files,
followers and mentions; the board and the saved views come in the next phases.

## Using it

```ts
const crm = createCrm<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // crm.currency
  bucket: (env) => env.FILES, // a record's files, under crm/
  send: tell('crm', CRM_MESSAGE.id), // followers and mentions, by notification and email
  report: (error) => report(error, 'crm'),
});
const modules = [iam.module, /* ... */ withPages(crm.module, crmPages)];
```

It returns `store` and the manifest, stands on IAM and the audit log, and adds one setting
(`crm.currency`, default `USD`, set by the Owner; a deal keeps the currency it was made in), no
secret, variable or job. Files use the portal's one bucket (`FILES`); without `bucket` they are
refused, without `send` nobody is told.

Four capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record,
pipeline and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (remove) and
`crm.manage` (pipelines, stages and custom fields).

## The objects

Standard objects are typed tables, so lists, joins and sorts are plain indexed SQL. Limits are
`LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned from a link or an address), industry, phone, city, country, owner |
| Contact | First and last name, email (one contact an address in the company), phone, job title, lifecycle stage (`LIFECYCLES`: subscriber to customer, HubSpot's eight), company, owner. Left without a company, one whose domain matches the address is linked (free mail like gmail.com never is) |
| Deal | Name, amount in the smallest unit and its currency, close date, pipeline and stage, company, owner; read with its stage's chance, the weighted amount, days in stage and stalled. Won and lost stages set the close time |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when it happened, due, done; logged on up to 20 records at once |
| Pipeline | Name and up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days a deal may stay before it is stalled (default `STALL_DAYS`, 14; the Owner's choice of 2026-12-04) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. Removing a company leaves its contacts and deals without one.

Custom fields (up to 100 an object) take any kind of the shared field kinds in
`@oltrem/core-module` (`CRM_FIELD_KINDS`, money, date and time, tags, person and record link among
them). Values sit on the record as JSON; up to 8 fields an object are filterable, with an index
row a value, filled from the existing records when a field becomes filterable.

## Timeline, files, followers and mentions

Each company, contact and deal keeps a timeline, newest first, 20 a page: made, fields changed
(the standard ones with their old and new words, custom ones by name only), moved to a stage,
linked and unlinked, an activity logged on it, a file attached. Removing an activity or a file
takes its line; removing the record takes its timeline, files and followers.

Files: pictures (PNG, JPEG, WebP, GIF), PDF, plain text and CSV (`FILE_TYPES`), 10 MB each and 50
a record, kept in the bucket under `crm/<company>/<id>`. A download is always an attachment with
a sandboxing policy and no type sniffing; only a picture may open in place (`?inline=1`).

Following: whoever makes a record follows it; anyone who can read it may follow or stop. A
change, a stage move, an activity or a file reaches each follower (never the person who did it)
through `send`, so the portal's Notifications page and their own choice decide between a
notification and an email. A note may mention up to 10 people of the company who can read the
CRM (`GET /people`); they are told the same way. The message names the record and links to it,
never the note's words.

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | With no pipeline, one press makes the common one. Then a row of layouts: **Table** (stage chips, the table: stage with stalled said, amount, company, close date, days in stage), **Board** (`?layout=board`: a lane per stage with its count, total and weighted total, 50 cards a lane then **Show all**; each card's **Move to**, or drag it to a lane on a computer; **Edit the cards** picks what a card shows, `?card=`), **Calendar** (`?layout=calendar&month=`: deals by close date, a month grid on a computer, a list of days on a phone). Views, folded under Filters: Open, My deals, Stalled, Recent activity, No activity scheduled, Close date passed, Won, Lost (`?view=`) |
| `/crm/contacts` | Lifecycle chips, views (My contacts), search, **Add a contact**, the table: email, company, lifecycle stage |
| `/crm/companies` | Views (My companies), search, **Add a company**, the table: domain, city |
| `/crm/:object/:id` | Three parts, side by side on a computer and one at a time by a row of chips on a phone (`?tab=`): **About** (the facts, a deal's **Move to**, custom fields, **Follow**), **Activity** (log a note, call, meeting, email or task with mentions; the timeline with **Show older**), **Related** (linked records as cards with what tells them apart, a deal's amount, **Unlink**; the files). **Change** (custom fields included), **Link a record**, **Attach a file**, **Remove** (confirmed) |
| `/crm/fields` | Each object's custom fields by a row of chips; **Add a field** (name, kind, choices, the record it links to, needed, filterable); **Remove** (confirmed: it takes the values) |

Every list has **Filter** (up to 5 rules joined by All or Any; a field of the record, of its
company or a custom field, a test and a value; `?filter=` holds the rules as JSON, a stage by its
id, an owner by id, money in its smallest unit, which the dialog shows as names and amounts),
**Columns** (the owner and custom fields can be added, `?cols=`) and ticks on each row: the bar
over the table changes the ticked records' stage, owner, close date or lifecycle stage at once,
and **Undo** puts them back for 15 minutes. These addresses are what a saved view keeps.

A record opened from a list opens in a panel beside it (the frame's `data-peek`), with previous
and next; its forms post from the panel, and **Open as a page** leads to the full page (to attach
a file). The add and change dialogs ask for the object's custom fields.

The sidebar shows Deals, Contacts and Companies under Customers, as tabs of one Sales row.

## The routes

All under `/api/crm`. Each object (`companies`, `contacts`, `deals`, `activities`) has `GET` and
`POST /<object>` (list with `q`, `owner`, `company`, `lifecycle`, `pipeline`, `stage`, `field` and
`value`, `view`, `filter`, `month` (deals closing that month), `sort`, `dir`, `limit`,
`offset`), `POST /<object>/bulk` (`{ ids, set }`, up to 100, one of `stageId`, `ownerId`,
`closeDate`, `lifecycle`; answers the batch to undo), `GET`, `PATCH` and `DELETE /<object>/:id`, `POST
/<object>/:id/links` and `DELETE /<object>/:id/links/:object/:to`. Pipelines: `GET` and `POST
/pipelines`, `PATCH` and `DELETE /pipelines/:id`, `POST /pipelines/:id/stages`, `PATCH` and
`DELETE /stages/:id`. Fields: `GET`, `POST`, `PATCH` and `DELETE /fields`. Companies, contacts and
deals also have `GET /<object>/:id/timeline?offset=`, `PUT` and `DELETE /<object>/:id/follow`
(body `{}`), and `PUT /<object>/:id/files?name=` (the bytes, their type as the content type);
`GET /files/:id` (`?inline=1`), `DELETE /files/:id` and `GET /people` (who may be mentioned).
`GET /board` (the list's narrowing, one pipeline's lanes and totals) and `POST /undo/:batch` (one's
own bulk change, for 15 minutes, on the records nobody changed since).

Module parts: search (companies, contacts and deals), and the privacy answer (contacts by email).
Every change is audited with ids and field keys only, never values: `crm.<object>-create`,
`-update`, `-remove`, `crm.pipeline-*`, `crm.stage-*`, `crm.field-*`, `crm.link`, `crm.unlink`,
`crm.follow`, `crm.unfollow`, `crm.file-add`, `crm.file-remove`, `crm.<object>-bulk`,
`crm.bulk-undo`. A bulk change writes one timeline line per record (its batch), which is what
Undo reads; no table of its own.

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |
| `0115` | `crm_timeline` (filled with the activities already linked), `crm_files`, `crm_follows` |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key).

Not built yet: email sync (an email on the timeline is one logged by hand), required fields and
a lost reason on stage moves (phase 4), record access by owner and team (phase 5), import and
duplicates (phase 6), Stalled by the pipeline's average (the Owner's days per stage only, as
chosen), a bin, full-text search, links to the Records module's own lists.

## Tests

| File | Covers |
|---|---|
| `test/crm.test.ts` | The manifest; pipelines and stages; companies and contacts checked, the domain link; deals placed, weighted, timed, stalled, won; links both ways and the primary; every custom field kind, the filterable index; lists searched, narrowed, sorted, paged; who may do what, the audit without values, the privacy answer |
| `test/views.test.ts` | Each preset view; filters on own, company and custom fields, All and Any, the refusals; the board's lanes, totals and cards; bulk changes, their undo, its window and its maker |
| `test/timeline.test.ts` | The timeline's lines and words, paged; follow and unfollow; who is told of what, never the actor; mentions checked and told; files checked by type, size and right, downloaded safely, removed with their record |
| `test/pages.test.ts` | The pages against the real API: the pipeline made in one press, a deal added, moved and logged on, a contact linked and unlinked, refused forms; a record's three parts and chips, the panel, follow, a mention, a file attached and removed, older events; custom fields added, filled, shown, changed, removed; views, the filter dialog, columns, the board with Move to and the card editor, bulk changes and Undo, the calendar |

The client template's screens test opens each list, a record and the fields page within a page's
10 queries.

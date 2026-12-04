# @oltrem/crm

The CRM: companies, contacts and deals, and the activities logged on them (notes, calls, meetings,
emails, tasks), linked to each other. Deals move through the stages of a pipeline, each stage with
its chance of winning, so a deal's amount is also shown weighted; a deal that sits in an open stage
longer than its stage allows is stalled. Any object takes custom fields. This is phase 1 of the
CRM plan (2026-12-04): the data core and the first pages; the record page's timeline, the board
and the views come in the next phases.

## Using it

```ts
const crm = createCrm<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // crm.currency
  report: (error) => report(error, 'crm'),
});
const modules = [iam.module, /* ... */ withPages(crm.module, crmPages)];
```

It returns `store` and the manifest, stands on IAM and the audit log, and adds one setting
(`crm.currency`, default `USD`, set by the Owner; a deal keeps the currency it was made in), no
binding, secret, variable or job.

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

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | With no pipeline, one press makes the common one. Then stage chips (and pipeline chips when there are more), search, **Add a deal**, the table: stage (stalled said), amount, company, close date, days in stage |
| `/crm/contacts` | Lifecycle chips, search, **Add a contact**, the table: email, company, lifecycle stage |
| `/crm/companies` | Search, **Add a company**, the table: domain, city |
| `/crm/:object/:id` | The facts at the head; a deal's **Move to** a stage; the linked records by kind with **Unlink**; the activities; custom fields read only; **Change**, **Link a record**, **Log an activity**, **Remove** (confirmed) |

The sidebar shows Deals, Contacts and Companies under Customers, as tabs of one Sales row.

## The routes

All under `/api/crm`. Each object (`companies`, `contacts`, `deals`, `activities`) has `GET` and
`POST /<object>` (list with `q`, `owner`, `company`, `lifecycle`, `pipeline`, `stage`, `field` and
`value`, `sort`, `dir`, `limit`, `offset`), `GET`, `PATCH` and `DELETE /<object>/:id`, `POST
/<object>/:id/links` and `DELETE /<object>/:id/links/:object/:to`. Pipelines: `GET` and `POST
/pipelines`, `PATCH` and `DELETE /pipelines/:id`, `POST /pipelines/:id/stages`, `PATCH` and
`DELETE /stages/:id`. Fields: `GET`, `POST`, `PATCH` and `DELETE /fields`.

Module parts: search (companies, contacts and deals), and the privacy answer (contacts by email).
Every change is audited with ids and field keys only, never values: `crm.<object>-create`,
`-update`, `-remove`, `crm.pipeline-*`, `crm.stage-*`, `crm.field-*`, `crm.link`, `crm.unlink`.

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key).

Not built yet: the custom field designer on a page (fields are made through the API in phase 1),
the timeline and the board (phases 2 and 3), record access by owner and team (phase 5), import and
duplicates (phase 6), undo and a bin, full-text search, links to the Records module's own lists.

## Tests

| File | Covers |
|---|---|
| `test/crm.test.ts` | The manifest; pipelines and stages; companies and contacts checked, the domain link; deals placed, weighted, timed, stalled, won; links both ways and the primary; every custom field kind, the filterable index; lists searched, narrowed, sorted, paged; who may do what, the audit without values, the privacy answer |
| `test/pages.test.ts` | The pages against the real API: the pipeline made in one press, a deal added, moved and logged on, a contact linked and unlinked, refused forms |

The client template's screens test opens each list and a record within a page's 10 queries.

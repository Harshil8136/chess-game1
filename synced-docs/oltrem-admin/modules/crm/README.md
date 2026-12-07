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
  send: tell('crm', CRM_MESSAGE.id), // followers and mentions, by notification and email
  writesLeft: async (env) => rowsLeftToday(env), // System health's reading; null = no limit
  report: (error) => report(error, 'crm'),
});
const modules = [iam.module, /* ... */ withPages(crm.module, crmPages)];
```

It returns `store` and the manifest, stands on IAM and the audit log, and adds settings
`crm.currency`, `crm.form_answers`, `crm.lead_owner` (picked on `/crm/leads`: a person, or `team`), `crm.case_hours` (`CASE_HOURS`) and `crm.case_targets` (`CASE_PACE`: standard, half, double) and job `crm.purge`; no secret or variable. Without
`bucket` files are refused, without `send` nobody is told.

`store.fromAnswer(env, answer)` takes a website form answer (the template joins forms to it): by
email it adds or finds the contact and company, notes the answer, adds a "Reply to" task due now
and, in `deal` mode, a deal; in `case` mode a case (channel form, medium, its targets) in place of the task; each only when none is open, owned by the lead owner if they read the CRM; with `team`, whoever reads it with the fewest open leads, skipping anyone off today (`away`, given by the template from time off). The audit actor is the system.

Nine capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record,
pipeline and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (move to the bin,
put back), `crm.manage` (pipelines, stages and custom fields), and since the safety pass
`crm.money.read` (see deal amounts and totals), `crm.money.edit` (change them),
`crm.owner.edit` (give a record to someone else; the maker may own what they add),
`crm.bin.delete` (remove from the bin for good; Owner floor) and `crm.export` (download a list,
fresh sign-in, once the Owner sets its window). The first three `joins` `crm.read` or `crm.edit`, so roles holding those got them.
Without `crm.money.read` every amount the CRM answers is null (the timeline's, the CSV's, custom
money fields') and no list sorts or filters by one; the pages leave out what `GET /rights` says one may not use.

## The objects

Standard objects are typed tables. Limits: `LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned), industry, phone, city, country, owner |
| Contact | Name, email (one a contact), phone, job title, lifecycle stage (`LIFECYCLES`), company, owner; a company whose domain matches the address is linked (never free mail) |
| Email (H1) | With Mail, each kept message (never spam) and inbox reply links to its contacts and their companies (`store.mailKept`, Mail's `kept` hook in the client glue; our own domain never matches; a message told twice counts once) and writes their last contacted day. Their Email panel lists the newest 20: subject and a Mail link for `mail.read` holders, else In or Out and when. Erase forgets them |
| Deal | Name, amount (smallest unit), currency, close date, stage, company, owner; likely amount, days in stage, stalled |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when, due, done; on up to 20 records |
| Case | A client's request or problem (phase 4, the Service entry): subject, status (`CASE_STATUSES`), priority, how it came in, company, contact, deal, owner; first answer and solve targets (`CASE_TARGETS`) in business hours (`CASE_HOURS` by setting, the portal zone; set on create and on a priority change), `dueAt` the next one; a call, meeting or email logged on it is its first answer; views Open, Late (most overdue first), Solved; a client sees theirs on their account page (`customer` part, "Your requests": subject, date and state in their words, `CASE_CUSTOMER_WORDS`, never the notes); Team counts each person's open cases |
| Project | Work for a client or ourselves (phase 5, the Projects entry): name, status (`PROJECT_STATUSES`; Done or Cancelled set `doneAt`), client company (none is Internal), deal (linked both ways, its own), owner, start and due days; late past its due day while open; its tasks are task activities logged on it: its page's Tasks panel lists 50, open first by due day, ticks one done and adds one with a due day, its title counting "N of M done"; its maker owns it unless `ownerId` says otherwise; views Open, Mine, Late, Internal, Unassigned, Done; a board by status. Client and deal carry no key: one in the bin reads as none until put back, and is cleared when erased |
| Pipeline | Up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days before a deal is stalled (`STALL_DAYS`, 14) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. 
Removing moves a record to the bin (`crm_bin`: a copy with its links and timeline lines). After
`BIN_DAYS` (30) the daily `crm.purge` job erases it (50 a run; none while writes are low; an
empty bin sleeps a week); its files are not served meanwhile. A company with over 500 records on it is refused (`4308`). Put back, links
return where the other end remains; a taken address is refused (`4305`). Removed for good, its
timeline, files, followers and notes logged only on it go too. The privacy answer finds the bin.

The standard details (`DETAILS` in `src/types.ts`, migration 0119) add status (`STATUSES`),
source, address, LinkedIn, language and more; size, type, revenue, tax ID and payment terms on
companies; birthday on contacts; priority, billing and competitor on deals.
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

Following: the maker follows a record; any reader may follow or stop. A change, stage move,
activity or file reaches each follower but the actor through `send` (notification or email, by
their choice). A note may mention up to 10 readers (`GET /people`). The message names and links
the record, never the note's words.

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | One press makes the first pipeline. **Table**, **Board** (`?layout=board`: 20 a lane, closed 90 days; drag or Move; phone: stage chips, one lane, `?lane=`), **Calendar** (`?month=`: 3 a day, **+N more**, **No close date (N)**; phone agenda) |
| `/crm/contacts`, `/companies` | **Table** (name fixed) or **Board** by status; views, search, **Add** |
| `/crm/:object/:id` | Three columns (About: a pencil a field, empties folded; a note box, **Upcoming** over history; Related), phone `?tab=`; **Call**, **Email**, **Add a deal**, **More** (Remove) |
| `/crm/today` | **List**: due work, late deals, **Log call**; **Board**: work by day |
| `/crm/team` | Each person: leads, clients, open deals, open and late activities, off today; a number opens their list |
| `/crm/reports` | Pipeline by stage, won/lost by owner (90 days), activities per person (7 days); CSV each |
| `/crm/contacts/import` | **Continue with Google** (read once) or a CSV (template to download); known emails skipped |
| `/crm/:object/new` | The page a related panel's **+ Add** opens: company filled in, linked back (`?link=`) |
| `/crm/fields` | Custom fields (**Change**, **Remove**), built-in ones, removed ones (**Put back**); buttons only for `crm.manage` |

`/crm/bin` lists the bin (name, kind, the day it goes for good) with **Put back** and, for the
Owner, **Remove for good** (confirmed); every list links to it. **Download CSV** (with
`crm.export`) gives the narrowed list, 1,000 rows. Counts stop at 1,001 (`COUNT_CAP`); search
waits for three letters and counts nothing.

Every list has **Filter**: up to 12 rules as chips above the table, All or Any, `?filter=`; each
field kind has its conditions (`OPS_FOR`), dates in the portal's zone. **Columns** (`?cols=`) and ticks:
the bar sets stage (lost asks why), owner, close date, status or lifecycle, up to `BULK` (50);
**Undo** lasts 15 minutes. Bulk, Undo, restore and remove wait (`4307`) under 10,000 free writes
left, other saves under 2,000. Search and "contains" fit D1's 50-byte `LIKE`.

**Add** asks a few fields; **Show all fields** has the rest. Records to link are typed to find
(`RecordPicker`).

A record opened from a list opens in a panel (`data-peek`), previous and next.
The sidebar shows two rows under Customers: **Clients** (an overview, Contacts, Companies, and the customers module's Portal access and
Privacy requests) and **Sales** (Deals, Today, Reports, Quotes, Invoices). A contact or company
shows what the other parts hold for its people (`related`); the CRM answers the same for them.
Home's Get started lists CRM steps (`onboarding`, `crm.manage`); the leads one needs `formsOn`.

## The routes

All under `/api/crm`; the manifest lists each with its summary (`/schema` tells AI apps the
fields and conditions). Each object has its list, `export`, `bulk`, `/:id` and links.
AI apps ask first for bulk, Undo, restore, import and any change to fields, pipelines or stages;
the AI guide offers `find_contacts`, `add_contact`, `find_deals` and `log_crm_activity`.

Module parts: search, and the privacy answer (contacts by email). Every change is audited with
ids and field keys only, never values (`crm.<object>-create`, `crm.link`, `crm.erase` and so on). A stage move keeps the stages by id and
the days in the old one (`stage` on its line). Undo reads a bulk change's timeline lines (its batch).

## Tables and errors

| Migration | Adds |
|---|---|
| `0114` | `crm_pipelines`, `crm_stages`, `crm_companies`, `crm_contacts`, `crm_deals`, `crm_activities`, `crm_links`, `crm_fields`, `crm_field_values` |
| `0115` | `crm_timeline`, `crm_files`, `crm_follows` |
| `0118` | `crm_bin`; foreign-key-first indexes; `crm_stages.required`, `crm_deals.lost_reason`; a partial index of activity lines |
| `0121` | Indexes: linked lines by the other record, bin by age, board lanes, closed deals |
| `0122` | Drops `crm_deals_board` |
| `0126` | Partial indexes for calls and open due activities (Today, reports) |
| `0128` | `renews_on` on companies and contacts, indexed |
| `0137` | Fields: `help`, `in_add`, `removed_at` |
| `0138` | Ten ready-made details |
| `0139` | Owner indexes (Team, Unassigned, shared leads) |
| `0140` | `crm_search` (full-text, no content) and `crm_owner_counts`, both kept by triggers: search, Team, board totals and the pipeline report read a few rows at 100,000 contacts; a restore's empty index is refilled by `crm.purge`. Search from 3 letters matches word starts ("mar" finds Maria, not Omar), each word needed; shorter, or a portal with two companies, reads the rows. Kept totals because the owner expects "100k+ contact or profiles, and 20k+ companies for starters" (7 Dec), past the 10,000-row line of his "later, when a client gets big" |
| `0144` | Activities (subject and notes) join `crm_search`; Clients overview indexes. A match whose row lacks the words (rowids renumbered) is dropped and the index refilled |
| `0145` | `crm_cases`; triggers keep `due_at`, `crm_search` (kind 5) and the counts. Open/Solved indexes lead with a nulled column, so their counts take them. The bin clears and restores a removed record on its cases |
| `0146` | `crm_projects`; triggers keep `crm_search` (kind 6) and the counts; open, late (partial), client and deal indexes |
| `0147` | Mine, Unassigned: one (owner, updated) range per object; Overdue: one partial next-activity range, oldest first (VPS round 16). One or two letters search the newest 2,000 (`SHORT_SCAN`) once |
| `0148` | `crm_emails`, the Email panel's rows (H1): no message copy, one index for the newest 20 |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key), `4306` a stage needs
more first, `4307` too few database writes left today, `4308` too much linked to remove.

Not built yet: email sync, pages for a stage's required fields and a lost reason on one move
(the API takes them), record access, duplicates, full-text search.

## Tests

| File | Covers |
|---|---|
| `test/crm.test.ts` | Manifest, records, links, fields, lists, rights, details |
| `test/views.test.ts` | Views, filters, the board, bulk changes, the new owner told |
| `test/team.test.ts` | Team counts, shared leads, owner indexes |
| `test/emails.test.ts` | Mail's messages linked to contacts and companies, last contacted, subjects for inbox readers only, erase |
| `test/scale.test.ts` | 100,000 contacts: rows read per route, rows written per save, refill after a restore or renumbering |
| `test/safety.test.ts` | Money and owner rights, CSV, the bin, caps |
| `test/timeline.test.ts` | Timeline, follow, who is told, mentions, files |
| `test/pages.test.ts` | Every page on the real API |
| `test/lists`, `layouts`, `forms.test.ts` | Pills, board, month, quick add |

The template's screens test holds each list, a record and the fields page to 10 queries.

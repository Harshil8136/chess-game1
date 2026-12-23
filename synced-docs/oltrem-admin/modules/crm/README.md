# @oltrem/crm

The CRM: companies, contacts, deals, cases and projects, and the activities logged on them (notes,
calls with their result and minutes, meetings, emails, tasks). A deal's stage gives its chance of
winning; longer in it than the stage allows is stalled. Any object takes custom fields.

## Using it

```ts
const crm = createCrm<Env>({
  index: iam.index,
  bindings: (env) => ({ db: env.DB }),
  config: settingsFor, // crm.currency
  bucket: (env) => env.FILES, // under crm/
  send: tell('crm', CRM_MESSAGE.id), // followers and mentions
  writesLeft: async (env) => rowsLeftToday(env), // null = no limit
  report,
});
const modules = [iam.module, withPages(crm.module, crmPages)];
```

It stands on IAM and the audit log and adds settings
`crm.currency`, `crm.form_answers`, `crm.lead_owner` (a person or `team`, on `/crm/leads`),
`crm.case_hours` (`CASE_HOURS`), `crm.case_targets` (`CASE_PACE`: standard, half, double),
`crm.case_mailboxes` (none), `crm.buying_roles`, `crm.follow_up_days` (off, 2 to 14) and `crm.follow_up_text`, and jobs
`crm.purge`, `crm.follow_ups`, `crm.arrivals`, `crm.calls` and `crm.texts`; no secret or variable. No `bucket`: files refused; no
`send`: nobody told; `mailOn` makes Email actions Write links.

`store.fromAnswer(env, answer)` takes a website form answer (the template joins forms to it): by
email it adds or finds the contact and company, a new one with its source and **Source detail**
(`came_from`: the ad, search engine or site), notes the answer, adds a "Reply to" task due now
and, in `deal` mode, a deal, in `case` mode a case instead of the task; each only when none is open,
owned by the lead owner if they read the CRM; with `team`, whoever has the fewest open leads.

Every 15 minutes `crm.arrivals` does so for who booked, answered or bought at a service (`incoming`),
whatever `crm.form_answers` says: a booking's task follows, a buyer is a client.
`crm.calls` logs phone calls (`calls`) on whose number it is, a task for one missed until
you spoke; `crm.texts` the texts they send (`replies`), a task to answer. `crm_arrivals` keeps each
id: none twice.

Ten capabilities on bit plane 34, held anywhere in the company: `crm.read` (every list, record
and field), `crm.edit` (add, change, link, unlink, log), `crm.delete` (move to the bin, put
back), `crm.manage` (pipelines, stages, custom fields, products), `crm.money.read` (see deal amounts
and totals), `crm.money.edit` (change them), `crm.owner.edit` (reassign), `crm.bin.delete` (remove
from the bin for good; Owner floor) and `crm.export` (download a list, fresh sign-in, once the Owner
sets its window).
`crm.others.read` (`joins` read) is deals owned by others: without it lists, board, search, a
record's links, Today, Team, the bin and files show only deals they own, another's is not found, and
the deal tiles, reports and feed are refused. Activities on those deals alone, and their names on
cases and projects, are hidden. Without `crm.money.read` every amount is null (timeline, CSV, custom
money fields), and no list sorts or filters by one. A key without money: the same, but writes.

## The objects

Standard objects are typed tables. Limits: `LIMITS` in `src/crm.ts`.

| Object | What it holds |
|---|---|
| Company | Name, domain (cleaned), industry, phone, city, country, owner |
| Contact | Name, email (one a contact), phone, job title, lifecycle stage (`LIFECYCLES`), company, owner; a company whose domain matches the address is linked (never free mail) |
| Email (H1) | With Mail, each kept message (not spam) and inbox reply links to its contacts and their companies (`store.mailKept`) and sets their last contacted day. The Email panel lists the newest 20 (a deal's: its contacts' and company's). Erase forgets them. Email actions open Write when Mail is on |
| Deal | Name, amount (smallest unit), currency, close date, stage, company, owner; likely amount, stalled; where its job stands |
| Activity | Kind (`ACTIVITY_KINDS`), subject, notes, when, due, done; on up to 20 records; a task may repeat (`repeat.ts`: done, the next is made) |
| Case | A client's request: subject, status (`CASE_STATUSES`), priority, channel, company, contact, deal, owner; first-answer and solve targets (`CASE_TARGETS`) in business hours (`CASE_HOURS`; set on create and priority change), `dueAt` the next; a call, meeting or email on it answers it; mail to a `crm.case_mailboxes` address opens one per thread (sender made a contact; no robots, 5 a day each); the client's next mail opens it again, and an answer to a case with no thread joins it (`case-open.ts`); its emails show in it whole, read from Mail, and a reply stays in their conversation (`case-mail.tsx`); snoozed until a day (`wake_on`) it is under Waiting, not Open; quick replies are Email's; the client's other cases beside it, one merged in as a duplicate (`client-cases.ts`); views and counts: `/overview?of=cases`; a client sees theirs on their account page (subject, date, `CASE_CUSTOMER_WORDS`) |
| Project | Work for a client or ourselves: name, status (`PROJECT_STATUSES`; Done or Cancelled set `doneAt`), client (none: Internal), deal (linked both ways), owner, start and due days; late past due while open; tasks are task activities; stages, milestones, quoted hours (`plan`); hours logged; `/copy` starts another, its plan and tasks moved; a board |
| Pipeline | Up to 20 stages in order, each with a chance (0 to 100), won, lost or open, and the days before a deal is stalled (`STALL_DAYS`, 14) |

Links join any two records, kept once a pair (the lower object first) and read from both ends,
with an optional label; `Primary` is the company a contact or deal belongs to, kept equal to its
`companyId`. A contact on a deal has a buying role (`crm.buying_roles`) as the label.
Removing moves a record to the bin (`crm_bin`: a copy with its links and timeline lines). After
`BIN_DAYS` (30) the daily `crm.purge` erases it; its files are not served meanwhile. Over 500
linked records are refused (`4308`). Put back, links return where the other end remains; a taken
address is refused (`4305`). Erased, its timeline, files, followers and notes only on it
go too. The privacy answer finds the bin. Merging (`merge.ts`: contacts, companies, cases) moves
what points at a duplicate (`twins.ts` finds) and bins it; Put back undoes it.

The standard details are `DETAILS` in `src/types.ts` (0119), the statuses `STATUSES`.
Last contacted and next activity are kept from activities. A won deal makes
its company and contacts clients. Views: `VIEWS_OF`; Renewing soon is 60 days or missed.

Custom fields (100 an object, `CRM_FIELD_KINDS`) keep values as JSON on the record; 8 an object
are filterable, through an index row a value. A field may be asked in the add
form; removed, it waits 30 days (**Put back**), then `crm.purge` drops its values.

## Timeline, files, followers and mentions

Each record keeps a timeline, newest first, 20 a page. `GET .../timeline?only=` narrows it (`activity`, `notes`,
`activities`, `deals`, `system`), `&find=` searches it; an API key's line has its name as `byName`.
One activity a record may be pinned to its top (`PUT /timeline/:id/pin`, `pin.ts`). What a page
reads beside its row, a likely duplicate among it: `extras.ts`.

Files (`FILE_TYPES`, 10 MB, 50 a record) sit under `crm/<company>/<id>`; only a picture opens in place.

Following: the maker follows; any reader may. A change, activity or file reaches each follower
but the actor through `send`. A note may mention up to
10 who may open it (`GET /people`): "@" lists them (`data-mention`), or boxes with no script; Reply names its writer.

## The pages

| Path | Shows |
|---|---|
| `/crm/deals` | Deal tiles (`/deal-figures`: open pipeline, won this quarter, win rate, average size and days; money right; 5 minutes). **Table**, **Board** (`?layout=board`: 20 a lane, closed 90 days; drag or Move; phone: stage chips, one lane, `?lane=`), **Calendar** (`?month=`: 3 a day, **+N more**, **No close date (N)**; phone agenda) |
| `/crm/clients` | Overview tab: tiles, all jobs, What needs you (`/overview`) |
| `/crm/contacts`, `/companies` | **Table** (name fixed; a head sorts, `&sort=&dir=`; late rows tinted; status, owner, day, next activity change in the row) or **Board** by status; views, search, **Add** (an empty list: its form on the page, `first-form.tsx`) |
| `/crm/:object/:id` | A mark before the name; the facts strip; three columns: About (coloured groups, empties folded), the middle's **Overview** (pinned entry, composer with **Follow up**, Brief, **Upcoming**, Email) / **Activity** (logged) / **History** (`&only=`), Related (count pills, unlink under "…", Portal access **Invite**); phone and panel `?tab=` with counts; **Follow**, **Call**, **Email**, **Add a deal**, **More** (a follow-up plan) |
| `/crm/today` | **List** (`/due?list=1`): late band, figures, day by hour on the portal's clock (0188), **Done**, **Log a call**; **Board**: work by day |
| `/crm/team` | A bar a person: open work by kind, late, off today; `?who=` names it; nobody's leads, deals, cases shared among `crm.edit` |
| `/crm/reports` | Deal tiles, pipeline by stage, won/lost and win rate by owner (90 days, `?days=30\|365`), won by month (12 months), activities per person (7 days); CSV each but the months |
| `/crm/contacts/import` | Rights first; one page for a file or pasted rows: columns (`import-sheet.ts`), who is new, here (filled in) or out (**Mend**), then **Import**; or **Google**; **Undo** for a day |
| `/crm/:object/new` | What a related panel's **+ Add** opens: company filled in, linked back |
| `/crm/fields` | Your fields on the record changed last: rename on the spot, drag or arrow keys (`PUT /fields/order`), a type pressed or dropped in, "…" (look 0187, **Remove**), Undo; built-in, removed ones; buttons for `crm.manage` |

`/crm/bin` (`?q=` a name): what comes back, days left, **Put back** and, for the
Owner, **Remove for good** and Empty. **Download CSV** (`crm.export`): that list, 1,000 a page.
Counts stop at 1,001 (`COUNT_CAP`).

Every list has **Filter**: up to 12 rules as chips above the table, All or Any, `?filter=`; each
field kind has its conditions (`OPS_FOR`), dates in the portal's zone. **Columns** (`?cols=`) and ticks:
the bar sets stage (lost: why), owner, close date, status or lifecycle, up to `BULK` (50);
**Undo** lasts 15 minutes. Bulk, Undo, restore and remove wait (`4307`) under 10,000 free writes
left, other saves under 2,000. Search and "contains" fit D1's 50-byte `LIKE`.

**Add** asks few fields; **More details** the rest; text about them fills the rows (`/ui/crm-new.js`), a deal's line too (`crm-deal.js`, `GET /pace`), a known name is named (`GET /same`), a known email filled in (`into`); type to find records
(`RecordPicker`). `count=0` skips a list's total; past 2,000 rows, `after=` takes the last page's `next`. A list opens records in a panel (`data-peek`).
A record shows what the other parts hold for its people (`related`), a deal and its project by the deal's id too; each Add opens a new quote or invoice for them.
`store.docEvent` writes a quote's or invoice's step as one done activity (deal, else contact, company or address): **email** when one went, else **note**. `store.dealWon` (off by default) wins a deal when a customer accepts its quote, the total as its amount in the same currency, unless the won stage asks for more. Both skip below the write floor and never throw.

## The routes

All under `/api/crm`; the manifest lists each with its summary (`/schema` tells AI apps the
fields and conditions). Each object has its list, `export`, `bulk` and `/undo/:id` (`crm.bulk.edit`), `/:id` and links; `POST /contacts/import`, `GET /last-import`: `crm.import.edit`.
`GET /feed/:object` (`crm.export`), for Power BI and Excel: deals, companies, contacts or activities, 1,000 a page by id, CSV or `?format=json`, `?after=` (`Link` header, JSON `next`). A key reads it at `/hooks/api/crm/feed/deals` unless the fresh sign-in window is on.
AI apps ask first for bulk, Undo, restore, import and any change to fields, pipelines or stages;
`createCrm({ ai })` adds Summarise and Suggest a next step to contact and deal pages (`POST /contacts|deals/:id/ai/summarise|next-step`, `GET /ai/state`) for `crm.read` with `ai.assistant.run`, from the timeline that person sees, only proposed; Plan the follow-up (`/ai/follow-up`, `call-plan.ts`, for `crm.edit`) reads the newest call, meeting or note into tasks to tick, added through `/follow-ups`, and an email that opens in Write; a case's reply box, Draft with AI (`/cases/:id/ai/draft`, never sent).
The AI guide offers `find_contacts`, `add_contact`, `find_deals` and `log_crm_activity`.

**Draft follow-ups** (`crm.follow_up_days`, off): daily, `crm.follow_ups` (50 a run) gives a contact whose newest thread is ours, N to N+14 days old, a task "Follow up: <subject>" with `crm.follow_up_text` and `data.follow_up`; **Send follow-up** opens Write.

Products (0152), what quote and invoice lines are taken from: `/crm/products`, one opened in the side
panel, with what it sold this year (accepted quotes and invoices no quote led to: `GET /products/sold` of each). `GET /products` (`crm.read`; `after`, `limit`, `archived=1`, `q` starts a name or
code, or a word of them), `GET /products/:id`; `POST /products`, `PATCH /products/:id`, `/archive`,
`/restore` and `POST /products/list` (pasted; `check` only says) need `crm.manage`. Name, code (unique), description, unit, price, 20
details. The price and `breaks` (0168: 10 of `{from >= 2, price}`, up in quantity, down in price) are `null` without `crm.money.read`, set only with `crm.money.edit`. Archived,
never removed. Client prices (0169) replace both for that company:
`GET /products/:id/prices`, `PUT`/`DELETE /products/:id/prices/:companyId`, `GET /products/prices?company=`; `GET /price-list`: lines priced by name.

Module parts: search, and the privacy answer (contacts by email). Every change is audited with
ids and field keys only, never values (`crm.<object>-create`, `crm.link`, `crm.erase`...). A stage move keeps the stages by id and
the days in the old one. Undo reads a bulk change's timeline lines.

## Tables and errors

| Migration | Adds |
|---|---|
| `0114`, `0115` | The first twelve tables, from `crm_pipelines` to `crm_follows` |
| `0118` | `crm_bin`; `crm_stages.required`, `crm_deals.lost_reason`; a partial index of activity lines |
| `0121`, `0122`, `0126`, `0128` | Indexes (lines, bin, board, closed deals, calls, due); `renews_on` |
| `0137`, `0138`, `0139` | Fields: `help`, `in_add`, `removed_at`; ten ready-made details; owner indexes (Team, Unassigned, shared leads) |
| `0140`, `0144` | `crm_search` (full-text, no content; from 3 letters, by word starts) and `crm_owner_counts`, kept by triggers: few rows read at 100,000 contacts; Clients indexes |
| `0145`, `0146` | `crm_cases` (triggers keep `due_at`) and `crm_projects`, both in `crm_search` (kinds 5, 6) and the counts |
| `0147` | Mine, Unassigned: one (owner, updated) range; Overdue: one partial next-activity range. One or two letters search the newest 2,000 (`SHORT_SCAN`) |
| `0148` | `crm_emails`, the Email panel's rows (H1): no message copy, one index |
| `0152` | `crm_products`: unique code when not empty |
| `0168`, `0169` | `crm_products.breaks`; name and code search indexes; `crm_product_prices` |
| `0177` | `crm_emails_stale`: sent threads by day, for the follow-up job |
| `0179` | `crm_cases.thread_id` (support mail) |
| `0187`-`0189`, `0204`, `0210` | `crm_fields.look`; activities by due day; products in `crm_search`; `crm_projects.plan`; phone tails |
| `0247`-`0249`, `0264`, `0274` | The pinned line; `crm_cases.wake_on`; `other_email`; `crm_projects.health`; suppliers by name |

Block `43xx`: `KIT-E-4301` a value that does not fit, `4302` no such pipeline or stage, `4303`
still in use, `4304` a limit reached, `4305` taken (an email or a key), `4306` a stage needs
more first, `4307` too few database writes left today, `4308` too much linked to remove.

Not built: a page for a stage's required fields and lost reason on one move; record access.

## Tests

`test/crm.test.ts` (manifest, records, rights), `scale` (rows at 100,000 contacts), one a subject, and the pages on the real API; the template's screens test holds each list, a record and the fields page to 10 queries.

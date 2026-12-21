---
title: "Phone tests owed: Connected data, owed before 2026-11-23"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [docs/phone-tests-data.md, which held these lines until 2026-12-10]
---

# Phone tests owed: Connected data, owed before 2026-11-23

> **In plain words.** Older phone tests moved here from
> [the living list](../../docs/phone-tests-data.md) on 2026-12-10 to give the documents room. They
> still run the same way; a line that passes or fails is noted in the living list.

From [record](../records/2026-11-22-supabase-one-click.md):

| # | Open | You should see |
|---|---|---|
| P394 | Vendor: sign-in service set to the relay; Owner: Data, Connect a database, Supabase | "Sign in with Supabase" above the key form |
| P395 | Sign in with Supabase; on Supabase's page, Cancel | Back on Connect Supabase with "Nothing was connected" and "You cancelled on Supabase's page" |
| P396 | Sign in with Supabase with an account that has two or more projects; Authorize | "Pick a Supabase project", a row each; Connect goes to Supabase and back to the next step |
| P397 | Sign in with Supabase, Authorize; Cancel; sign in again, Connect | "Connect <project>?", no key shown; Cancel saves nothing; Connect opens the database with "Connected" and its tables |
| P398 | As a person with View access only: open Connect Supabase | No "Sign in with Supabase", only the steps and "Ask an Owner" |

From [the data README](../../modules/data/README.md):

| # | Open | You should see |
|---|---|---|
| P423 | Integrations, Apps, Data chip | Each database card has its logo and how it connects; with the sign-in service set, Supabase says "Sign in with Supabase" |
| P424 | Work, Data, Connect a database | The same logos on the service cards, each with its line; a database under Data shows its service's logo |
| P425 | Home, At a glance, with one database connected | A Databases line: "1 of 1" and OK; with nothing connected it says "None" and Off, at the bottom of the list |
| P426 | Features, Data: Database checks on; an hour later Status | Off until switched on; Status lists "Shop cache: answers" (your connection's name), or the service's words when it stopped |
| P427 | Work, Data, a database, Rename: type a new name, Save name | "Renamed.", the new name at the top and on the Data list; its tables open as before |
| P428 | Sign in with Supabase and Connect a project already on the Data page (or press Connect twice) | Its page opens: "This database was already connected, so nothing new was added."; Data lists it once |
| P429 | A database with more than 500 tables (or an Airtable account with more than 10 bases): its page | Under "Only part of the list is shown", Open a table by its name; a name not in the list opens its rows |

From [record](../records/2026-11-22-airtable-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P430 | Airtable registered on the relay (README step 6): Data, Connect a database, Airtable | Card: "Sign in with Airtable, then pick the bases to read."; Sign in with Airtable above the token form |
| P431 | Sign in with Airtable, pick a base, allow it | "Connect Airtable?"; Connect opens it with the base's tables; Back shows "already connected", not a second one |
| P432 | Sign in with Airtable again and press Cancel on Airtable's page | Back on Connect Airtable: "You cancelled on Airtable’s page, so nothing was connected." |
| P433 | Two hours after P431, open that Airtable connection and a table | The tables and rows load as before: the portal renewed the sign-in by itself |
| P434 | Sign in with Airtable again, allow it, then press Cancel on "Connect Airtable?" | Back on Connect Airtable: "You pressed Cancel, so nothing was connected."; no new connection on the Data page |

Moved from the living list on 2026-12-21:

From [record](../records/2026-11-23-connected-data-edits.md):

| # | Open | You should see |
|---|---|---|
| P435 | Work, Data, a Supabase, Neon or Turso database, as its manager: Editing (above the tables), Turn on editing | "Editing is on." at the top; Editing says On; before, Change key with a writing key |
| P436 | Open a table with a primary key and tap a row's first value | The row's page, a box per value; key, binary and JSON columns show their value and why they can't change; No value ticked when empty |
| P437 | Change one value and press Save changes; open the table again | "Saved. You can undo it under Recent changes…"; the table shows the new value |
| P438 | One row in two tabs; save a change in each | Second: "The row changed after you opened it", nothing saved; value now, your text under it |
| P439 | The database's page, Recent changes: open the change, press Undo change | Before and after for each column, whole; then "Undone." and the row holds its old value; the change cannot be undone twice |
| P440 | As the Owner, a row: Delete row, confirm; then open it under Recent changes and press Undo delete | "The row was deleted…"; after Undo the row is back with every value it had |
| P441 | Change key back to a key that may only read, then Save changes on a row; then Turn off editing | "The key may only read this database", nothing changed; editing off: "Editing is off", no boxes |
| P442 | An Airtable or Upstash database's page | No Editing switch; it says its rows can only be read here |

From [record](../records/2026-11-23-connected-data-questions.md):

| # | Open | You should see |
|---|---|---|
| P443 | As an Owner, a Neon or Turso database's page, Ask a question in SQL, `SELECT * FROM <a table>` | Its rows |
| P444 | Ask `DELETE FROM <a table>` | Refused in plain words; the table unchanged |
| P445 | Ask a question with more than 100 rows | 100 rows and a line saying there are more |
| P446 | Edit a task or invoice that has notes | The notes show in the box |

From [record](../records/2026-11-23-connected-data-hidden-columns.md):

| # | Open | You should see |
|---|---|---|
| P460 | As an Owner, a table's Hide or mask columns: mask one, hide one, Save columns | Saved; the key column not offered |
| P461 | As someone without hidden columns, open that table | The hidden one gone with a line saying so; the masked one shows its last 4 characters |
| P462 | As that person, search for a value of the masked column | No row found by it |

From [README](../../modules/data/docs/a-supabase-project-beyond-its-tables.md#questions-in-sql):

| # | Open | You should see |
|---|---|---|
| P520 | A Neon or Turso database's Ask page, type a question; Download CSV, or add a name and Save question | `answer.csv` downloads with the same rows Ask shows; saved as that name, a chip with the name above the box |
| P521 | Open that file in a spreadsheet where a value starts with `=` | The value shows as typed with an apostrophe before it, nothing runs |
| P571 | Press the chip | The box filled with that question, and Remove saved question |
| P572 | Remove saved question | Removed; the chip gone |
| P704 | On the database's page, Ask: SELECT count(*) FROM public.<a table> | One row with the count |

From [README](../../modules/data/docs/timed-check-and-home.md#editing):

| # | Open | You should see |
|---|---|---|
| P522 | A database with more than 10 changes, its page, Older changes, then Newest changes | The next 10 older changes, then the newest again |

From [README](../../modules/data/docs/a-supabase-project-beyond-its-tables.md#a-supabase-project-beyond-its-tables):

| # | Open | You should see |
|---|---|---|
| P681 | Press Users | The project's sign-ups, one line each with email, how they sign in, joined, last sign-in, Confirmed and Blocked; Next page when there are more than 25 |
| P682 | Press Storage, then a bucket, then a folder | Buckets marked Public or Private; inside, the path as links at the top, folders first, each file's size and type |
| P683 | Press Health | Memory, disk and connections as percentages with a coloured dot, database size and load; any figure Supabase does not give is a dash, or the page says why the metrics could not be read; Under the figures, a Requests chart (Data API, Auth, Storage, Realtime) with Last hour, Last day, Last 7 days, and Backups; without a token, one note saying how to add one |
| P700 | As an Owner, a Supabase database, Change key: paste an access token made at supabase.com/dashboard/account/tokens, leave the key empty, Save and check | Checked; the Access token field was not required |
| P702 | Press Logs, then Database, then Last day, and search a word | The newest lines with their level, the chips kept while searching |
| P703 | Press Functions, then Advisors | Each Edge Function with its state; the advisors' findings counted by Fix now, Look at, Note, each with a link to Supabase's guide |
| P755 | Remove a Supabase database, then Data, Connect Supabase, Sign in with Supabase | Connects with no token pasted; Logs, Functions, Advisors, Requests and Backups open without asking for one |
| P756 | Come back to that database's Logs more than an hour later | The lines load (the token was renewed on the way); a sign-in Supabase ended instead says to paste a token or sign in again |

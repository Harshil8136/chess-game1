---
title: "Phone tests owed: Connected data"
status: living
owner: vendor
last_verified: 2026-11-23
sources: [archive/records/2026-11-23-connected-data-edits.md; archive/records/2026-11-22-supabase-one-click.md; archive/records/2026-11-22-database-checks-and-rename.md; archive/records/2026-11-22-airtable-sign-in.md; modules/data/README.md; the records each line links]
---

# Phone tests owed: Connected data

> **In plain words.** The phone tests still owed on the Data pages from 22 November on, split
> from [the flows' phone tests](phone-tests-flows.md), which was full, so each list stays small
> enough to read whole (P386 to P393 stay there). They run the same way, and a passed or failed
> line moves to [Phone tests owed](phone-tests.md)'s "Passed" or "Failed, to fix" with the date.

## Owed

From [record](../archive/records/2026-11-22-supabase-one-click.md):

| # | Open | You should see |
|---|---|---|
| P394 | As the Vendor: Settings, System, "Sign-in service for Slack, Discord, Google and Supabase" (now "…, Supabase and Airtable") set to the relay; then as an Owner: Work, Data, Connect a database, the Supabase card | "Sign in with Supabase" above the steps and the key form |
| P395 | Sign in with Supabase; on Supabase's page, Cancel | Back on Connect Supabase with "Nothing was connected" and "You cancelled on Supabase's page" |
| P396 | Sign in with Supabase with an account that has two or more projects; Authorize | "Pick a Supabase project", one row a project with its address; Connect on one goes to Supabase again and comes back to the next step |
| P397 | Sign in with Supabase and Authorize (one project, or after picking); then Cancel; then sign in again and press Connect | "Connect <project>?" with its address and no key shown; Cancel saves nothing (Data lists nothing new); Connect opens the database's page with "Connected" and its tables |
| P398 | As a person with View access only: open Connect Supabase | No "Sign in with Supabase", only the steps and "Ask an Owner" |

From [the data README](../modules/data/README.md):

| # | Open | You should see |
|---|---|---|
| P423 | Integrations, Apps, Data chip | Each database card has its logo and how it connects; with the sign-in service set, Supabase says "Sign in with Supabase" |
| P424 | Work, Data, Connect a database | The same logos on the service cards, each with its line; a database under Data shows its service's logo |
| P425 | Home, At a glance, with one database connected | A Databases line: "1 of 1" and OK; with nothing connected it says "None" and Off, at the bottom of the list |
| P426 | Admin, Features, Data: switch Database checks on; an hour later open Status | Database checks is off until switched on; Status lists the database check with "Shop cache: answers" (your connection's name), or the service's words when it stopped answering |
| P427 | Work, Data, a database, Rename: type a new name, Save name | "Renamed.", the new name at the top and on the Data list; its tables open as before |
| P428 | Sign in with Supabase and Connect a project already on the Data page (or press Connect twice) | That database's page opens with "This database was already connected, so nothing new was added."; the Data list still shows it once |
| P429 | A database with more than 500 tables (or an Airtable account with more than 10 bases): its page | Under "Only part of the list is shown", Open a table by its name; a name not in the list opens its rows |

From [record](../archive/records/2026-11-22-airtable-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P430 | After the Airtable integration is registered on the relay (its README, step 6): Work, Data, Connect a database, the Airtable card | The card says "Sign in with Airtable, then pick the bases to read."; its page has "Sign in with Airtable" above the steps and the token form |
| P431 | Press Sign in with Airtable, pick a base on Airtable's page and allow it | "Connect Airtable?" with Connect and Cancel; Connect opens the new connection with the picked base's tables; the phone's Back then shows that connection again, "already connected", not a second one |
| P432 | Sign in with Airtable again and press Cancel on Airtable's page | Back on Connect Airtable: "You cancelled on Airtable’s page, so nothing was connected." |
| P433 | Two hours after P431, open that Airtable connection and a table | The tables and rows load as before: the portal renewed the sign-in by itself |
| P434 | Sign in with Airtable again, allow it, then press Cancel on "Connect Airtable?" | Back on Connect Airtable: "You pressed Cancel, so nothing was connected."; no new connection on the Data page |

From [record](../archive/records/2026-11-23-connected-data-edits.md):

| # | Open | You should see |
|---|---|---|
| P435 | Work, Data, a Supabase, Neon or Turso database, as its manager: Editing (above the tables), Turn on editing | "Editing is on." at the top; the Editing section says On. Before that, Change key with a key that may write |
| P436 | Open a table with a primary key and tap a row's first value | The row's own page with a box for each value; the key and any binary or JSON column show their value and why they cannot be changed; No value is ticked for an empty one |
| P437 | Change one value and press Save changes; open the table again | "Saved. You can undo it under Recent changes…"; the table shows the new value |
| P438 | Open the same row in two tabs; save a change in one, then another change in the other | The second says "The row changed after you opened it" and saves nothing; its box shows the value now, with what you typed under it |
| P439 | The database's page, Recent changes: open the change, press Undo change | Before and after for each column, whole; then "Undone." and the row holds its old value; the change cannot be undone twice |
| P440 | As the Owner, a row: Delete row, confirm; then open it under Recent changes and press Undo delete | "The row was deleted…"; after Undo the row is back with every value it had |
| P441 | Change key back to a key that may only read, then Save changes on a row; then Turn off editing | "The key may only read this database", nothing changed; with editing off the row's page says Editing is off and shows no boxes |
| P442 | An Airtable or Upstash database's page | No Editing switch; it says its rows can only be read here |

From [record](../archive/records/2026-11-23-connected-data-questions.md):

| # | Open | You should see |
|---|---|---|
| P443 | As an Owner, a Neon or Turso database's page, Ask a question in SQL, `SELECT * FROM <a table>` | Its rows |
| P444 | Ask `DELETE FROM <a table>` | Refused in plain words; the table unchanged |
| P445 | Ask a question with more than 100 rows | 100 rows and a line saying there are more |
| P446 | Edit a task or invoice that has notes | The notes show in the box |

From [record](../archive/records/2026-11-23-connected-data-hidden-columns.md):

| # | Open | You should see |
|---|---|---|
| P460 | As an Owner, a table's Hide or mask columns: mask one, hide one, Save columns | Saved; the key column not offered |
| P461 | As someone without hidden columns, open that table | The hidden one gone with a line saying so; the masked one shows its last 4 characters |
| P462 | As that person, search for a value of the masked column | No row found by it |

From [README](../modules/data/docs/a-supabase-project-beyond-its-tables.md#questions-in-sql):

| # | Open | You should see |
|---|---|---|
| P520 | A Neon or Turso database's Ask page, type a question, Download CSV | `answer.csv` downloads with the same rows Ask shows |
| P521 | Open that file in a spreadsheet where a value starts with `=` | The value shows as typed with an apostrophe before it, nothing runs |
| P570 | A Neon or Turso database's Ask page, type a question and a name, Save question | Saved as that name; a chip with the name above the box |
| P571 | Press the chip | The box filled with that question, and Remove saved question |
| P572 | Remove saved question | Removed; the chip gone |
| P704 | On the database's page, Ask: SELECT count(*) FROM public.<a table> | One row with the count |

From [README](../modules/data/docs/timed-check-and-home.md#editing):

| # | Open | You should see |
|---|---|---|
| P522 | A database with more than 10 changes, its page, Older changes, then Newest changes | The next 10 older changes, then the newest again |

From [README](../modules/data/docs/pages.md#connecting-and-the-tables):

| # | Open | You should see |
|---|---|---|
| P573 | Home and a signed-in Airtable database whose sign-in ended | Home says signed out, sign in again; the database says Signed out, with Sign in with Airtable again |
| P670 | On a computer, open a Supabase table with IDs, emails and times | Every row on one line; IDs as 8 characters with a copy button, times as 29 Apr 2026 16:49, Yes and No as dots; the first column stays put when scrolling sideways |
| P671 | Press an ID's copy button and paste it somewhere | The whole ID |
| P672 | As an Owner, open Hide or mask columns under a table's rows | A compact grid, each column's name and a Shown, Masked, Hidden switch on one line |
| P761 | Open a database on the phone | Under the tabs one row of buttons (Ask in SQL, Rename, Change key, Remove database), one line of figures, then the tables at once, each with a coloured tile (blue table, violet view); Editing and Recent changes below them |
| P762 | Open a Supabase database's Health on the phone and swipe sideways | The page does not move sideways; the request chart fits the screen |
| P817 | A Supabase database (with its token), computer then phone | Table cards grouped by schema with rows, size, columns, RLS dot; figures: Healthy, size, row security, Postgres version; 9+ tables get Find a table |
| P818 | Open a Supabase database without an access token | The cards still show with their column counts, and one line says to add an access token with Change key |
| P830 | Open a table of a connected database | Its commands first (All tables in the database, and Hide or mask columns if you manage it), a search, then one line with the rows shown, the columns and the order before the rows; Next page carries an arrow |
| P831 | As a manager, press Hide or mask columns | A pop-up with each column and its Shown, Masked, Hidden choice; Save columns closes it and says it saved |
| P832 | A row with editing on, phone, light and dark | Back and Delete row on top; a card per column; yes-or-no as two chips; locked shows a lock and why; Save and Discard stay at the bottom |
| P833 | Open a Supabase database (with its access token) and press Storage | One line with the buckets, how many are public, the files and the space they take; a card per bucket, amber when public and green when private, with its files, size and limits in quiet words |
| P834 | As a manager, press Use in Files on a bucket's card | Files opens its storage form with Supabase Storage picked and the project, region and bucket already filled in; only the keys are left to paste |
| P835 | Press Functions, then Advisors | Functions: a card per function with Running, its version and Sign-in needed or Open to anyone; a tap opens it on Supabase in a new tab. Advisors: Security cards first, then Speed, each tile coloured by how serious it is, with How to fix |
| P836 | Press Logs on the phone, light and dark | Under the search, the errors, warnings and information among the lines shown; errors are red only when there are some |
| P837 | A Supabase database, Settings tab | Services Healthy (green) or not (red); Sign-in settings, other ways in as tags; Security (SSL, who may connect); extensions with versions |
| P838 | The same Settings tab with a sign-in made before Auth Read was given to the Supabase app | The parts it can read still show, and one line names the part it may not read |
| P891 | Open an Airtable database | Each base's heading ends with your access there (such as Editor); each table's card shows its description, its fields and its views as tags |
| P892 | Open an Airtable table, then press one of its views in the row of chips | The records that view shows, in its order ("As in the view"); search and Next page keep the view; All records goes back |

From [README](../modules/data/docs/a-supabase-project-beyond-its-tables.md#a-supabase-project-beyond-its-tables):

| # | Open | You should see |
|---|---|---|
| P681 | Press Users | The project's sign-ups, one line each with email, how they sign in, joined, last sign-in, Confirmed and Blocked; Next page when there are more than 25 |
| P682 | Press Storage, then a bucket, then a folder | Buckets marked Public or Private; inside, the path as links at the top, folders first, each file's size and type |
| P683 | Press Health | Memory, disk and connections as percentages with a coloured dot, database size and load; any figure Supabase does not give is a dash, or the page says why the metrics could not be read |
| P700 | As an Owner, a Supabase database, Change key: paste an access token made at supabase.com/dashboard/account/tokens, leave the key empty, Save and check | Checked; the Access token field was not required |
| P701 | Press Health | Under the figures, a Requests chart (Data API, Auth, Storage, Realtime) with Last hour, Last day, Last 7 days, and Backups; without a token, one note saying how to add one |
| P702 | Press Logs, then Database, then Last day, and search a word | The newest lines with their level, the chips kept while searching |
| P703 | Press Functions, then Advisors | Each Edge Function with its state; the advisors' findings counted by Fix now, Look at, Note, each with a link to Supabase's guide |
| P755 | Remove a Supabase database, then Data, Connect Supabase, Sign in with Supabase | Connects with no token pasted; Logs, Functions, Advisors, Requests and Backups open without asking for one |
| P756 | Come back to that database's Logs more than an hour later | The lines load (the token was renewed on the way); a sign-in Supabase ended instead says to paste a token or sign in again |

From [README](../modules/data/docs/a-supabase-project-beyond-its-tables.md#a-databases-usage):

| # | Open | You should see |
|---|---|---|
| P757 | On a Neon database's page, Change key: paste the connection string again and a project-scoped Neon API key, Save, then press Usage | Compute time, storage and data written for this period, the compute's state and size, and each branch with its size |
| P758 | On a Turso database's page, Change key: paste a Turso API token (turso auth api-tokens mint) and leave the token empty, Save, then press Usage | Rows read and written this month, storage, the group and region |
| P759 | Press Usage on a Neon or Turso database without an API key | One notice saying to add the key with Change key, nothing else broken |
| P819 | A Supabase database (with a token), Usage tab | Plan and compute in one line; a meter card each for Database, Disk, File storage, Monthly active users, Edge Functions; limits below; a link for egress |
| P820 | The same Usage tab on the phone, light and dark | The cards stack one under another, nothing runs off the screen sideways, the meters fill each card |
| P839 | Open a Neon database with its API key and press Usage | The branches are cards, the main one green with Main, its size and its state as a dot and a word |
| P840 | Open a Turso database with its API token and press Usage | Under this month's figures, The account's allowance: a card each for rows read, rows written, storage and databases, with a meter and what is left where the plan gives a limit |
| P886 | On an Upstash Redis database's page, Change key: fill in your Upstash account email and a read-only API key (Upstash Console, Account, Management API), leave the token empty, Save | Saved; the page shows a Usage tab beside Tables |
| P887 | Press Usage on that Upstash database | Today's commands, reads, writes, keys, connections and hit rate; requests this month and storage as cards with a meter against the plan; the plan's limits; the plan, region and a link to the Upstash Console |
| P888 | Press Usage on an Upstash database without the email or the key, on the phone, light and dark | One notice saying to add the account email and a read-only API key with Change key |

From [README](../modules/data/README.md):

| # | Open | You should see |
|---|---|---|
| P889 | With Database checks on and an Upstash, Turso or Supabase database given its API key or access token, open Status an hour later | Under Data, a line for the services check: the database's name and "nothing needs a look" |
| P890 | The same, for a database past 80% of its plan (or a Supabase disk 90% full) | Status shows the check as to look at, naming the database and the figure, such as "requests this month at 85% of the plan"; Home's Status line counts it |

From [screens README](../packages/screens/README.md):

| # | Open | You should see |
|---|---|---|
| P893 | A Supabase database with its token (or Neon with its key), Backups | Under Runs, its own backups: copies kept, newest, point-in-time recovery (Neon: how far back); the card opens it |
| P894 | The same page as someone who may not see a database's insights, on the phone, light and dark | No such section; the rest of Backups as before |

From [Data](../modules/data/README.md):

| # | Open | You should see |
|---|---|---|
| P897 | A Supabase database, Overview tab | Five tabs; a verdict on top; Needs you with each problem, why and a link to fix it; figures; Look closer cards |
| P898 | From the Overview open Health, then Settings, on the phone, light and dark | Overview stays marked in the tabs; the page opens as before; no tab row scrolls off the screen |
| P899 | On a Supabase database's Storage tab with no bucket, press New bucket, make a private one, then Upload files and pick two files | The bucket opens saying Bucket made; after the upload it says Uploaded and lists both files; New folder makes a folder you can open |
| P906 | One of those files: Open, Download, Share link, Rename or move, Delete; then Empty and Delete bucket, phone | Images preview; Open and Download use a signed link; each change says done; deleting the bucket goes back to the list |
| P907 | On a Supabase database's Functions tab, open a function, then pick Last hour and 7 days | Its page shows Running, Calls, Failed, Typical time and Slowest, a chart of its calls (or No calls), and its details with the secrets' names only |
| P908 | On that page press Run, leave the body empty and press Run, on the phone | It comes back with Answered and the status and time at the top, and what the function said under it; a reader sees no Run |
| P909 | On a Supabase database's Overview open Advisors; on a card with Fix it, open The fix, in SQL, then press Fix it | The SQL shows on the card; the confirm says what the fix changes; after Fix it the page says Fixed, and the finding is gone within a few minutes |
| P917 | Open the same Advisors page as someone who only reads Data, on the phone | The SQL shows on each card that has a fix, but no Fix it |
| P918 | On a Supabase database's Users tab press Invite someone and send one to an address of yours | It says Invited; the invite email arrives from Supabase; the new user is in the list |
| P919 | Open that user, then Send password reset, Block, Let back in and Delete user, on the phone | Each asks first and comes back saying it was done; after Delete user the list opens without them |
| P922 | A Supabase database's Settings, phone and full width, light and dark | Panes with an icon and a count; each setting a row with value, dot and word; the page shows tables first, then At a glance, Editing, Look closer |
| P1145 | As a manager of Data, open a Supabase database's Storage tab and press Use for Files | Files opens on Join a bucket of your own, with Supabase Storage and this project already picked |
| P1086 | Data, Connect a database, Supabase, light and dark | One button in Supabase's green with its logo, "Continue with Supabase"; no key box until "Use a key instead" |

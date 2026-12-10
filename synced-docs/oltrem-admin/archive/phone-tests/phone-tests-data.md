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

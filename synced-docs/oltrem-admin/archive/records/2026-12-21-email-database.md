---
title: "Email's own database: MAIL_DB on every portal, Mail on a switch (sharding phases 2b, 3)"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [email sharding design of 2026-12-21, phases 1 and 2a]
---

# Email's own database: MAIL_DB on every portal, Mail on a switch (sharding phases 2b, 3)

**Changed.** Every portal gets a third D1 database, `<id>-mail-db` bound `MAIL_DB`, made and
migrated by the deploy like `AI_DB` (a full account skips it with a warning, phase 1). Its own
series lives in `migrations-mail/`: core-config's `0001_mail_home.sql` (the one-row `mail_store`
marker and a mirror of company ids, which Mail's tables name) and every file of the email
packages, which stay in the main folder too. The email, Mail and Campaigns modules now get
`db: mailDb(env)` and `core: env.DB` (templates/client/src/mail-store.ts): one handle that picks
MAIL_DB only when its marker says `own`, read at most once a minute per isolate, and the main
database otherwise; a failed read keeps what it knew or refuses, never guesses.
**Why.** The owner's overnight ask: email must not share the one database with everything else.
**Before → after.** Email's tables only in the main database → a home of their own on every
portal; existing portals keep email in the main database until a move.
**Phase 3, safe parts (same night).** The nightly backup copies MAIL_DB under `backups/d1-mail/`
(the deploy fills `backup.mail_database_id`). A new portal (main database made by that deploy)
starts `own` once its email package has the second handle (`dist/core.js`). A write MAIL_DB
refuses for a company made since the last look copies the companies and runs once more.
templates/client/src/mail-move.ts: `planMove` (dry run, reads only: tables parents first, rows on
each side, what stops a move; search indexes are rebuilt, not copied), `copyPage` (resumable,
idempotent pages by primary key) and `checkMove` (row counts).
**The move (owner's yes, 21 Dec 21:29Z).** A portal marked `moving` (the test portal first, by
hand; clients after it checks out) moves at night. The flow
`email.move` (3 AM Toronto) sets `switching`: reads stay on the main database, writes are refused
for a few minutes (incoming mail is retried by the sender). After 90 s it empties MAIL_DB's email
tables, copies each in steps, checks the rows and switches to `own`; a copy that does not check
out goes back to `moving` and runs again the next night. The search index cannot be copied (D1
refuses writes to FTS tables' own tables), so Mail's `rebuildSearch` remakes it after the switch.
A table a trigger fills (`email_daily`) copies last and is replaced, so it ends as main has it. Each state change is compare-and-set and MAIL_DB is emptied only while paused, so a late run never puts a moved portal back.
The main database keeps its rows until phase 5. **Restores:** the drill also loads the run's
AI_DB and MAIL_DB copies; `restore the database` takes `AI_DB:` or `MAIL_DB:` before its point.
**Archives (phase 4):** no extra D1 shards. The portal's room guard (`health.archive`) already
moves old rows to the bucket from 70% of a database; Status's size meter is now the fullest of DB,
AI_DB and MAIL_DB, so email nearing it shows first. No email table declares `archive` yet: that,
and the guard reading MAIL_DB, are built when a MAIL_DB passes 200 MB (the largest whole database, email included, is 15 MB).
**Left.** The deploy marking existing portals `moving` (after the test portal), phase 5 drops the
old copies; a mailbox too big to copy inside the pause would retry
nightly (none is near it).
**Checked.** Tests: mail-store (switch, companies, late company, failure), mail-move (dry run,
pages, check, the whole move, daily figures, write pause), drill and restore of the extra
databases, CLI sync and new-portal mark, backup setup and copy; not
checked: a live move.

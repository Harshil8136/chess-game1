---
title: "Audit log: its code trimmed and made harder to break"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/screens/src/audit-log.tsx, packages/screens/src/screens.tsx, packages/core-audit/src/share.ts]
---

# Audit log: its code trimmed and made harder to break

**Why.** The owner asked for code compression, cut-off of what is not needed and sturdier code.
The kit-wide pass belongs to another thread; this one covers the Audit log's own code.

**Changed.** An open row's three lists of facts were built from twenty repeated "if there is a
value, add a line" blocks; one `facts()` helper now drops the empty ones, and `dots()` joins the
parts of a line. The row and a record's History read a row's changes through one `changeRows()`
instead of two copies. The page's twelve filters were checked, sent and kept in three hand-written
lists inside `screens.tsx`; `readView()` and `entriesQuery()` in `audit-log.tsx` now do it from one
table of shapes (51 fewer lines there). The automatic rows and the hook rows each kept their own
per-minute limiter; both now use `core-audit/src/share.ts`, which also caps how many callers it
keeps. The month names and country names now come from the kit's shared `@oltrem/core-ui/words`.

**Harder to break.** A link with a filter the API refuses (a mistyped section, a cut address)
showed an error; the filter is now dropped and the log shows. A time zone cookie with a stray `%`
threw while decoding and failed the page; it now reads as UTC. A row time that is not a date no
longer throws.

**Checked.** New tests for the view reader, the query, the clock and the limiter; the existing
audit, change and hook tests unchanged and passing; `pnpm verify`. Phone test P1330.

---
title: "The reads a page starts together go to the database as one batch"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [the owner's ask of 2026-12-01 19:50 UTC to begin the next phases; this commit]
---

# The reads a page starts together go to the database as one batch

**Changed.** A page's screens ask the API for each card side by side, and each answer read the
database on its own: Home made 35 queries, one trip each, of the 40 its test allows and the 50 a
Free plan request may make. Now the Worker's `fetch` hands the app an env whose D1 databases hold
each SELECT's `first()` or `all()` for one turn of the event loop, then send the reads held by
then as one `batch` (`groupReads`, `packages/core-http/src/reads.ts`). A lone read, every write,
`raw()` and `first(column)` go straight through; a write first sends the reads already held, so
a read never sees a write asked for after it. When a batch fails, each of its reads runs again on
its own, so a bad query fails only the card that asked for it. The tick, the queue and
Workflows are unchanged.
**Why.** The owner asked for the next phase of lighter, faster, sturdier work; Home was the
page closest to its limit, and each module added to a portal adds to it.

**Before → after.** Home 35 queries → 6; every sidebar page together 180 → 76; the Apps page,
at 10 of its 10, → 3. Each batch is one trip, so pages also wait less.

**Checked.** `pnpm verify` (summary in the commit). New tests on the real database: reads started
together are one query and each caller gets its own answer (a row, none, a list, a column);
reads awaited in turn still run alone; a batch of the code's own that only reads leaves the held
reads together; a write asked for after a read reaches the database after
it (it failed before the review's fix); a bad read fails only its caller; a batch the code makes
itself still runs. The whole client screens suite passes through it; the pins are updated. The
role tab test now counts statements, since its reads are batched too. Nothing visible changes, so
no phone test. Not checked: a live portal's timings.

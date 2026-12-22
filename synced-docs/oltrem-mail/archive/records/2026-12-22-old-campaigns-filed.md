---
title: "Old campaigns' people move to file storage"
status: record
owner: vendor
last_verified: 2026-12-22
sources: [modules/campaigns/src/filed.ts, modules/campaigns/src/campaigns.ts]
---

# Old campaigns' people move to file storage

**Changed.** Past 70% of the email database's size limit, an hourly job moves the people and
messages of the oldest campaign that ended over a year ago into files in the client's one bucket.
Nothing is deleted before the file is read back and matches. The campaign, its figures, consent and
the do-not-mail list stay in the database.
**Why.** The owner asked for old records to be archived, not deleted. File storage needs no further
database, and an account has ten of those at most.

```mermaid
flowchart LR
  A[Ended over a year ago] --> B{Database over 70% full?}
  B -- no --> C[Stays in the database]
  B -- yes --> D[Up to 500 people to a file]
  D --> E{Read back, the same?}
  E -- yes --> F[Those rows leave the database]
  E -- no --> C
```

| Part | Before | After |
|---|---|---|
| A finished campaign's people | in the database for ever | in files after a year, only when room is short |
| Its people list, filters, download | read from the database | read from the files, the same page |
| A privacy search | the database | the database and the files |
| Its unsubscribe links | found by the person's row | found in the files, by the campaign whose secret signed them |
| Send again to non-clickers | any finished campaign | not once its people are filed |

**Off until wired.** Without a `bucket` in the campaigns module's bindings nothing moves.
**Checked.** `pnpm verify`; five tests on two databases and a bucket. Not run on a live portal. A
second review of the first version found the unsubscribe links would have stopped; fixed the same day.
A provider's report that comes a year late finds no message and changes nothing.

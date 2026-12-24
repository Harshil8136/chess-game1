---
title: "@oltrem/files: using it, who may do what, storage locations"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/files/src/module.ts, drive.ts, stores.ts]
---

# @oltrem/files: using it, who may do what, storage locations

> Part of [the @oltrem/files README](../README.md).

## Using it

`templates/client/src/index.ts` mounts it: `withPages(createFiles<Env>({ bindings, config, send }).module, pages)`.
Its pages come from
`@oltrem/files/pages`, checked against the DOM by `tsconfig.pages.json`; `src/pages.public.d.ts` is
what a Worker-typed client sees.

## Who may do what: the place of a file

Six capabilities on plane `12`, joining every Owner role at start:

| Capability | Lets a person |
|---|---|
| `files.read` | See and open the place's files |
| `files.write` | Upload, make folders, rename, move within the place, trash, restore |
| `files.share` | Make and end links |
| `files.access` (alias `files.access.manage`) | Change who has access, and see everything at the place |
| `files.purge` | Delete from the trash for good (fresh sign-in) |
| `files.limits.manage` | Set room on Files, Limits, for the company (fresh sign-in) |

An item sits at one place (an IAM scope). A role there or above decides; a role elsewhere gives
nothing. The route checks the capability somewhere; the drive checks it at the item's place. An
item the person may not see answers as missing (`KIT-E-0404`). An item whose place was removed
belongs to the company.

**Manage access.** An entry on a folder or file adds to the roles, for a person, group or role, on
the item and all inside it: **None** hides, **View** opens, **Edit** adds upload, folders, rename,
move, trash and links, **Manage** adds Activity, delete for good and access. An entry may be **View
only** (no download through the portal; a screenshot still can) and may end on a day. A
**restricted** folder hides from everyone not listed. A person's level: `files.access` at the place
sees all; else None on the item or above hides; else a restricted folder above not listing them
hides; else the highest of their roles and the entries on the way. Entries widen only within the
route gates (View from another place still needs `files.read` somewhere). Who may not see all of a folder neither trashes nor deletes it, and
nothing is restored out of a restricted folder still in the trash. Ended entries go after a month.

**Access review** (`files.access`): every entry at the person's locations, soonest to end first,
then no end (500); **End access** ends the ticked in one write, each audited `files.access-remove`.

## Storage locations

Each location keeps new files in the portal's bucket (`FILES`, 10 GB free, shared with backups) or
the company's own S3-compatible bucket: Amazon S3, R2 in another account, Supabase Storage
(projects joined under Data offered by name), or any endpoint. **Files, Storage**
(`/files?show=storage`; changes are an Owner's) shows each service's steps. The key is a storage connection of
[`@oltrem/providers`](../../providers/README.md), sealed and sent only to its saved address.
`@oltrem/files/stores` exports the S3 helpers alone, for a portal built without Files.

- **Check.** On Join and each **Check**: list, write a test file, read it back, ask for it without
  the key (must be refused), delete it, read versioning. Only passing connections are offered.
- **Where a file is.** Its row names its store (`files_items.store_id`), so changing a location's
  choice moves nothing. A copy goes where the location sends files now.
- **Move.** Each press takes up to 10 of a location's files and versions to its current store (an
  undeletable old copy is reported).
- **Bring in.** Up to 100 objects under a prefix become files of a location, read in place: each
  key once, names numbered, empty or folder keys skipped, a program held, room checked first.
  Deleting one for good deletes it from the bucket.
- **Through the Worker** (`src/stores.ts`): every byte both ways, signed with AWS Signature V4
  (`signV4` from providers), uploads held to their length, `Range` passed on, deletes in thousands.
  A refusal is `KIT-E-2410` with what the service said; a connection in use is `KIT-E-2411`.

---
title: "@oltrem/files: routes, tables, settings, errors"
status: living
owner: vendor
last_verified: 2026-12-31
sources: [modules/files/src/module.ts, errors.ts, modules/files/migrations]
---

# @oltrem/files: routes, tables, settings, errors

> Part of [the @oltrem/files README](../README.md). "Manage on the item" means `files.purge` or
> `files.access` at its place, or a Manage entry. "Owner" means an Owner or the Vendor.

## The routes

| Routes | Capability | What they do |
|---|---|---|
| `GET /places` | `files.read` | The places the person may see, with files and bytes |
| `GET /home`, `/columns/:id` (a folder, a place, `starred`, `recent`, `fix`), `/find?q=` | `files.read` | The Files page: places, room, what needs a look; a column, each item with what stands on it and what the person may do; names found, 100 at most |
| `GET /todo` | `files.read` | Needs you: a room past the warning share |
| `GET /report?days=&to=` | `files.limits.manage` at the company | Reports' Services section: added, own storage against room |
| `GET /items` (`scope`, `folder`, `trash=1`) | `files.read` | A folder or the trash, with what the person may do and the trash's days |
| `GET /items/:id`, `GET /items/:id/content` (`inline=1`) | `files.read` | One item (path, links, move targets); the file, `Range` answered 206. In place: pictures, PDF, sound, video and text, sandboxed |
| `GET /items/:id/inside` (`at`, `find`, `table=1`), `…/inside/file` (`path`) | `files.read` | What a ZIP holds, or a CSV's first rows; one file out of a ZIP, 25 MB at most, always a download. Locked or packed another way: `KIT-E-2417` |
| `GET /items/:id/activity` (`format=csv`) | `files.read`, Manage on the item | Last 30 audit rows of the item or a folder's contents, with `who` and `level`; CSV up to 1,000 |
| `PUT /items/:id/keep` (`keepDays`, `hold`) | `files.access`, Manage on the item | A folder's keep days; a legal hold |
| `GET /access`, `POST /bulk/end-access` (100) | `files.access` | The access review; end many, each refused alone when out of reach |
| `GET /held`, `POST /items/:id/release` | `files.access` | Held files at the person's locations; release one |
| `GET /shared` | `files.read` | What Manage access gives the person |
| `GET /starred`, `GET /recent`, `PUT /items/:id/star` (`on`) | `files.read` | Starred, recent, star |
| `GET /items/:id/details`, `PUT`/`GET …/thumb` | `files.read`, `files.write` | Side panel in one batch (ETag, 304, moves with links and access); a small copy (WebP) |
| `POST /items/:id/versions`, `POST /items/:id/versions/:version/restore` | `files.write`, Change on the file | A new version; an old one back |
| `GET`/`POST …/remarks` (`page`, `x`, `y`, `said`, `line`), `POST /remarks/:id/answers`, `PUT /remarks/:id` (`done`), `DELETE /remarks/:id` | `files.read`; `files.write`, Change on the file | Remarks; the author takes back one nobody answered |
| `GET`/`POST …/asks` (`name`, `email`, `words`, `send`), `POST /asks/:id/remind`, `GET /asks/:id/page` | `files.read`; `files.share`, Edit on the file | A client's yes; the link is shown once; the page as they see it |
| `PUT /items/:id/pages` (`version`, `of`, `sizes`), `GET /items/:id/pages/:n` | `files.write`, Change on the file; `files.read` | A PDF's drawn pages, once a version; one page |
| `PUT /items/:id/changes` (`version`, `said`) | `files.write`, Change on the file | What changed in a kept version, 1,000 characters |
| `GET /jobs`, `GET /items/:id/job`; `PUT /jobs` (`ids`, `job` as `deals:id`) | `files.read`; `files.write` | Files by job; put up to 30 on a job, empty takes them off |
| `GET /links` | `files.share` | Open links and customer shares the person made or may end (200) |
| `GET /stores` | `files.access` | Storage connections (bucket, check, files, bytes), S3 services, each location's choice |
| `POST /stores`, `/stores/:id/check`, `/stores/:id/key`, `DELETE /stores/:id` | `files.access` at the company, Owner | Join, check, new key, remove an unused one |
| `POST /stores/move` (`scope`), `/stores/:id/bring-in` (`prefix`, `scope`, `parent`) | `files.access` at the company, Owner | Move 10 files to its storage; bring in 100 under a prefix |
| `GET /limits`, `PUT /limits` | `files.access`; `files.limits.manage` | The limits page's data; set `totalMb`, `everyoneMb`, `personMaxMb`, `warnPercent`, `rules` (audited `files.room-set`, 204) |
| `GET /items/:id/access`, `POST /items/:id/access`, `DELETE /access/:id`, `POST /items/:id/restrict` | `files.read` / `files.access`, Manage on the item | Entries; give one (`whoKind`, `whoId`, `level` no higher than held, `viewOnly`, `endsAt`); end one; restrict a folder |
| `POST /items/:id/copy`, `POST /bulk/trash` (100) | `files.write` | Copy (numbered, counted to room); trash many |
| `/uploads/start`, `/part` (PUT), `/finish`, `/abort`; `POST /trash/empty` | `files.write`; `files.purge` | Upload in parts (`repeats`, starter only, within a day); empty a trash now |
| `GET /storage/check`, `POST /storage/orphans/delete` | Owner | Bucket against rows |
| `POST /folders`, `POST /uploads` (`path` makes folders), `PATCH /items/:id`, `POST /items/:id/trash`, `/restore` | `files.write` | Folder, upload (answers a row: id, name, size, held, type, at, by), rename or move, trash, restore (`root`: its folder is gone) |
| `POST /items/:id/shares`, `DELETE /shares/:id` | `files.share` | A link (`days` ≤ 30, `maxDownloads`, `passcode`, `to`, `note`); `email`: a customer share (≤ 365, `tell`); `request`: a file request; end one |
| `DELETE /items/:id`, `POST /bulk/purge` (100) | `files.purge` | Delete from the trash for good; many at once |

Hooks: `GET /hooks/files/s/:token` is a link's page, `POST` sends the file (`passcode`, `look=1`); on a link asking for a yes, `answer=yes` (`name`) or `change` (`said`, `x`, `y`), its picture at `/picture`. `/hooks/files/r/:token` takes a file request's files.

**Audit.** Every change, with names and sizes, never content: `files.folder-create`, `-upload`,
`-copy`, `-update`, `-access-grant`, `-access-remove`, `-restrict`, `-trash`, `-restore`,
`-purge`, `-share`, `-share-revoke`, `-release`, `-version`, `-version-restore`, `-job`; the system's
`files.share-download`, `-share-look`, `-share-locked`, `-request-upload`, `-trash-empty`, `-room-reconciled`.
Staff downloads and previews too, as `GET`, except picture previews and later video parts.

The check `files.storage` warns
every 6 hours past 8 GB of the bucket's free 10 GB, which backups share.
`files.room-check` recounts weekly.

**AI (with the AI add-on).** `GET /items/:id/ai/state` (`offer` false for a
folder, a held file or a kind it cannot read); `POST /items/:id/ai/summarise` (`files.read` and
`ai.assistant.run` at the company) reads a text file or a PDF (Workers AI `toMarkdown`, 10 MB at
most) through the drive's own `open`; at most 60,000 characters go to the writer slot, contact
details masked unless personal access is on and held. Nothing is saved.

## Tables

| Migration | Adds |
|---|---|
| `0019` | `files_items` (files and folders), `files_shares` (links: token hash, end, download limit and count) |
| `0040` | `files_shares.email` for a customer share, indexed in lower case |
| `0068` | A link's passcode hash and wrong-passcode count; an index by uploader with sizes |
| `0079` | `files_access` (Manage entries: who, level, view only, end), `files_items.restricted` |
| `0080` | `files_items.store_id` (empty for the portal's bucket) |
| `0081` | `files_items.held` (the reason) |
| `0082` | `files_items.content_key` (empty is `files/<id>`), `files_versions`, `files_stars` |
| `0083` | `files_shares.request` |
| `0084` | `files_items.keep_days`, `files_items.hold`, indexed |
| `0185`, `0194` | `files_room` (room counter), `thumb`; `files_uploads` |
| `0206` | indexes for Recent and a place's folders |
| `0299` | `files_shares.note` |
| `0329`, `0341` | `files_remarks`; `version`, then `changes`, on `files_items` and `files_versions` |
| `0330` | `files_asks`; `files_remarks.ask_id` |
| `0331`, `0339` | `files_items.job`; `files_versions.pages` |
| `0387` | indexes for a search by name, held files and restricted ones |

## Settings

All an Owner's to change; the limits and storage ones on Files, Limits or Storage.

| Key | Default |
|---|---|
| `files.max_upload_mb` | 25 (1 to 5120; over 100 only in parts, own bucket) |
| `files.trash_days` | 30 (1 to 365) |
| `files.allowed_types` | `any` (or `documents and pictures`, `documents`) |
| `files.person_room_mb`, `files.person_room_max_mb` | 0, none (0 to 10240) |
| `files.total_room_mb` | 10240 (0 for none, up to 1048576) |
| `files.room_warn_percent` | 80 (50 to 100) |
| `files.location_stores` | every location in the portal's bucket |
| `files.room_rules` | none (`people`, `roles`, `places`: id to MB) |

## Errors

The module owns `KIT-E-2400` to `2499`; a missing or hidden item is the core's `KIT-E-0404`, a
change not allowed at the place `KIT-E-0403`.

| Code | When | Code | When |
|---|---|---|---|
| `KIT-E-2401` | Name taken in that folder | `KIT-E-2408` | The person's room is used |
| `KIT-E-2402` | Larger than allowed | `KIT-E-2409` | The location's room is used |
| `KIT-E-2403` | That folder cannot hold it | `KIT-E-2410` | The storage refused or failed |
| `KIT-E-2404` | Only the trash is emptied | `KIT-E-2411` | A storage connection still in use |
| `KIT-E-2405` | Only a file gets a link | `KIT-E-2412` | Held for review |
| `KIT-E-2406` | A program dressed as another kind | `KIT-E-2413` | Kept by a hold or keep days (409) |
| `KIT-E-2407` | A kind the setting does not allow | `KIT-E-2414` | Room for all files used (413) |
| | | `KIT-E-2415` | Parts only into the portal's own storage (409) |

---
title: "@oltrem/files: the trash, the pages, search"
status: living
owner: vendor
last_verified: 2026-12-09
sources: [modules/files/src/drive.ts, pages.tsx, module.ts]
---

# @oltrem/files: the trash, the pages, search

> Part of [the @oltrem/files README](../README.md).

## The trash

The trash hides an item and ends its links; each row says its days left. Restore puts it back in its
folder (or the top of its place when that is gone), numbered on a clash. Only a trashed item
is deleted for good (`KIT-E-2404`), with its contents, content and links. The daily job
`files.empty-trash` deletes what has stayed past `files.trash_days` (30), 100 a run, then removes
link rows ended a month ago. The Trash shows its size, the next deletion and **Empty trash now**. An Owner's **Check storage** lists bucket objects no row names, and rows without content.

## The pages

Every page of Files has one title, "Files"; the marked chip says where you are. Each list or part
is a card headed by a coloured tile, its name and a count.

| Path | Shows |
|---|---|
| `/files` | The page's menu row under the head: the places, Starred, Recent, Shared with me, Shared links, Trash; under More, Access review, Held for review, Limits and Storage; the meter. The folder: locations, four Quick access cards, one bar (filter as you type, Enter searches all Files, kind chips, Table, Grid or By day, density) and **New**. A name opens its details beside the list (a sheet below 1024 px): one read of `/details`; keys and swipe step files. Drop or paste to upload, drag into folders, F2 opens. **Undo** after a trash; the trash rows say the days left |
| `/files?show=held` | Held files at the person's locations, with why, Release and Move to the trash |
| `/files?show=shared`, `starred`, `recent` | Shared with me; Starred; Recent |
| `/files?show=access` (`ends=soon`, `ends=ended`) | The access review (below), with ticks and **End access** |
| `/files?show=links` | Open links and customer shares the person made or may end, with **End it** |
| `/files/:id` | One item, in three columns from 1280 px (facts and access; preview and activity; versions and next steps): Star, a More menu (rename, move, copy, new version, trash, restore, delete for good behind a confirm) and one filled button (Download; Open when View only; none when held). **Who has access** (Restrict, a row per person, group or role with its level, Add people in a dialog) and Activity; cards for links, customers, requests, versions and Keep |

In the trash, rows can be ticked and deleted for good, and **Empty the trash** deletes up to 100 a
press after a confirm. **Move** names every folder of the place by its path (`Accounts / 2026`).
Ending a link, request or customer share asks first. A folder's search offers **Search all of
Files**. A kept file is not offered Move or the trash. A missing file offers Back to Files.

## Search

The portal's search (`GET /api/files/search?q=`, `files.read`) finds files and folders by name,
folders first, in the places the person's roles reach, never in the trash or inside a file.

## Round 13: the page in colour

One head: tabs Files, Shared, Trash (More for a manager), search and New. Kinds have colour tokens (`--fk-*`, 3:1 in every palette). The row menu lists each action with its key. A ZIP's panel lists the first 200 names from one range read of its tail, then the Cache API (`src/zip.ts`, no D1). Links, Customers and Keep show only once used.

## Round 24: the details panel (2026-12-21)

The panel's head is a band in the file's kind colour: the kind and Previous, Next and Close on a
line above, the name the band's whole width (two lines at most), then size and when it changed.
One row of actions (Download in the kind's colour), then a grid of facts: Where, Changed,
Versions, Access, Links; a list shows only when it has lines. A ZIP's names drop their shared top
folder. Before a pick, the column shows what the folder holds by kind (a bar, a line each). Kind
tints mix in oklab to keep their hue. The search fills the head; Quick access is one line.

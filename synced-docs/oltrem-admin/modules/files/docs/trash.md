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
| `/files` | Tabs in the head: All files, Shared, Starred, Trash, and Settings for who manages a location; **New** in the head. One row of tools: the search (filters as you type, Enter searches all Files), a menu of orders and kinds, list or pictures. The list, and beside it the panel (a sheet below 952 px): what the folder says of itself, or the item picked (one read of `/details`; keys and swipe step files). A second press, Enter or **Open** opens the item's page. An empty folder shows its ways to begin. Drop or paste to upload, drag into folders. **Undo** after a trash; the trash rows say the days left |
| `/files?show=held` | Held files at the person's locations, with why, Release and Move to the trash |
| `/files?show=shared`, `starred`, `recent` | Shared with me; Starred; Recent |
| `/files?show=access` (`ends=soon`, `ends=ended`) | The access review (below), with ticks and **End access** |
| `/files?show=links` | Open links and customer shares the person made or may end, with **End it** |
| `/files/:id` | One item. On top the way back, its kind, name and who changed it last, then Download, Share, Star and a More menu (rename, move, copy, new version, trash, restore, delete for good behind a confirm). Below, the first tab shows the file: a picture, a PDF, sound, video or text; **Inside** a ZIP, its folders with their sizes, a search and any one file taken out; a CSV as a table, its first 200 rows and 20 columns. **Activity** and **Versions** are tabs beside it, each read only when opened. At the side: who can open it, links, customers, requests, keep, details |

In the trash, rows can be ticked and deleted for good, and **Empty the trash** deletes up to 100 a
press after a confirm. **Move** names every folder of the place by its path (`Accounts / 2026`).
Ending a link, request or customer share asks first. A folder's search offers **Search all of
Files**. A kept file is not offered Move or the trash. A missing file offers Back to Files.

## Search

The portal's search (`GET /api/files/search?q=`, `files.read`) finds files and folders by name,
folders first, in the places the person's roles reach, never in the trash (nor in a trashed folder, as in Recent and Starred) or inside a file.

## The list and its panel (round 35, 2026-12-22)

The panel is the page's own markup, kept in two `<template>`s (`Pane` in `src/pages-parts.tsx`):
`files.js` fills the item's from the row, then from the read. It holds the kind's tile, name, kind
and size, one row of actions, a small picture or what a ZIP holds, then Where, Can open, Links,
Versions and Changed. A ZIP's names come from one range read of its tail, then the Cache API
(`src/zip.ts`, no D1). With nothing picked it says what the folder holds, the room used, and offers
**Ask someone for files** and who can open these. Kinds have colour tokens (`--fk-*`, 3:1 in every
palette).

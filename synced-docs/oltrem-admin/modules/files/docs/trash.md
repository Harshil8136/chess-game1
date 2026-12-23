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

| Path | Shows |
|---|---|
| `/files` | The list, and beside it the panel (a sheet below 952 px): the folder, or the item picked (one read of `/details`; keys and swipe step files). A second press or Enter opens the item's page. The search filters as you type, Enter searches all Files. Drop or paste to upload, drag into folders. **Undo** after a trash |
| `/files?show=held` | Held files at the person's locations, with why, Release and Move to the trash |
| `/files?show=shared`, `starred`, `recent` | Shared with me; Starred; Recent |
| `/files?show=access` (`ends=soon`, `ends=ended`) | The access review (below), with ticks and **End access** |
| `/files?show=links` | Open links and customer shares the person made or may end, with **End it** |
| `/files?show=jobs` (`only=yes`, `remarks`) | **By job**: a card a CRM job, each file with who is asked for a yes or its open remarks; its own job wins over its folder's. The newest 60 files and those on a job or waiting, 200 at most. A yes is told on the job's story line |
| `/files/:id` | One item. The first tab shows the file: a picture, a PDF, sound, video or text; **Inside** a ZIP, a search and any one file taken out; a CSV as a table, its first 200 rows and 20 columns. **Activity** and **Versions** are read only when opened |

**Empty the trash** deletes up to 100 a press. A kept file is not offered Move or the trash.

## Search

The portal's search (`GET /api/files/search?q=`, `files.read`) finds files and folders by name,
folders first, in the places the person's roles reach, never in the trash (nor in a trashed folder, as in Recent and Starred) or inside a file.

## The list and its panel

`files.js` fills the panel's two `<template>`s (`Pane`) from the row, then from the read. A ZIP's
names come from one range read of its tail, then the Cache API (`src/zip.ts`, no D1). With nothing
picked it says what the folder holds and the room used.

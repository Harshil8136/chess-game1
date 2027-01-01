---
title: "@oltrem/files: the trash, the pages, search"
status: living
owner: vendor
last_verified: 2026-12-31
sources: [modules/files/src/drive.ts, page-model.ts, pages.tsx, module.ts]
---

# @oltrem/files: the trash, the pages, search

> Part of [the @oltrem/files README](../README.md).

## The trash

The trash hides an item and ends its links; each row says its days left. Restore puts it back in its
folder (or the top of its place when that is gone), numbered on a clash. Only a trashed item
is deleted for good (`KIT-E-2404`), with its contents, content and links. The daily job
`files.empty-trash` deletes what has stayed past `files.trash_days` (30), 100 a run, then removes
link rows ended a month ago. An Owner's **Check storage** lists bucket objects no row names, and rows without content.

## The pages

| Path | Shows |
|---|---|
| `/files` (`place`, `folder`, `item`, `q`; `show=starred`, `recent`, `fix`) | The columns (below). `fix`: held files and links that stopped, for who manages the place |
| `/files?show=held`, `shared` | Held files at the person's locations, with why; Shared with me |
| `/files?show=access` (`ends=soon`, `ends=ended`) | The access review |
| `/files?show=links` | Open links and customer shares the person made or may end |
| `/files?show=jobs` (`only=yes`, `remarks`) | **By job**: a card a CRM job, each file with who is asked for a yes or its open remarks; its own job wins over its folder's. The newest 60 files and those on a job or waiting, 200 at most. A yes is told on the job's story line |
| `/files/:id` | One item. The first tab shows the file: a picture, a PDF, sound, video or text; **Inside** a ZIP; a CSV as a table, its first 200 rows and 20 columns. **Activity** and **Versions** are read only when opened |

**Empty the trash** deletes up to 100 a press. A kept file is not offered Move or the trash.

## Search

The portal's search (`GET /api/files/search?q=`, `files.read`) finds files and folders by name,
folders first, in the places the person's roles reach, never in the trash (nor in a trashed folder, as in Recent and Starred) or inside a file.

## The columns and the side panel

Each folder opens beside the one it is in and the open file stands large next to them: a picture, a
PDF's pages, a CSV, a ZIP, words. Drop, paste, drag into a folder; a move, name or trash has **Undo**.

The browser keeps one sealed answer a column (`/files/in/:id/model`, from `src/page-model.ts`: six D1
reads at most) and asks only whether it holds. A picture is never in it: each is
asked for with today's rights. `client/files-*.js` draw it; `files.js` uploads.

**Details** opens the one side panel (`PeekPanel`): `/files/:id` asked with `x-oltrem-peek`,
one read of `/details`, which is not an opening. `?all=1` puts the page's own cards in it: links,
access, versions, activity. `?item=` with no place goes to the file's page.

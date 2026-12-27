---
title: "@oltrem/files: uploads, safety, limits, links, file requests, customer shares"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [modules/files/src/drive.ts, kinds.ts, safety.ts, module.ts, pages.tsx]
---

# @oltrem/files: uploads, safety, limits, links, file requests, customer shares

> Part of [the @oltrem/files README](../README.md).

## Folders, names and uploads

- **Names.** One line, at most 120 characters, no slashes or control characters, unique in a
  folder whatever the case (trash aside). A name with direction marks, or ending with a dot, is
  refused (it can hide its real ending). Folders go 8 deep; nothing moves into itself. A taken
  upload name is numbered (`report (2).pdf`); a taken folder name is refused.
- **Upload.** `POST /uploads` takes the file as the body, its type from the content type and its
  name, place and folder from the query. A known length streams to the bucket; otherwise it is
  read up to the limit `files.max_upload_mb` (25, at most 5120). Content is stored at `files/<id>`
  before the row, and deleted if the row fails.
  Under any Allowed types setting the name fits the first bytes: a picture under another picture's
  ending gets its own; a `.pdf`, ZIP or Office name whose bytes are something else is refused
  (`KIT-E-2407`), and so is a file declared as text with a zero byte in its first 512.
- **In parts**. Past 20 MB, 10 MiB parts go into the own bucket (R2 multipart,
  past the 100 MB request limit); `/uploads/finish` checks the real size, kind and rooms, then
  writes the row. Storage connections refuse parts (`KIT-E-2415`).
- **The upload tray** (frame.js) shows on every page; parts are retried and closing the tab asks.
- **Serving.** A download under its own name, an image in place with `inline=1`, always `nosniff`
  and a sandboxing policy: no file runs as a portal page; scripts and
  HTML go out as `octet-stream`.

## What a file is, and room

**Kinds** (`src/kinds.ts`): the first 16 bytes and the name. A program dressed as something else
(`photo.jpg`) is always refused (`KIT-E-2406`). `files.allowed_types` is `any` by default; set to
`documents and pictures` or `documents`, both bytes and name must fit (`KIT-E-2407`). Plain text
and CSV are judged by name.

**Held for review** (`src/safety.ts`): a program; a zip or Office file with a program, macros
(`vbaProject.bin`) or a password; a PDF naming JavaScript, a launch action, an embedded file or
rich media. Only small parts are read (a zip's directory up to 512 KB, a PDF's first and last 64
KB); an unreadable part holds too. A held file cannot be downloaded, previewed, copied or shared
(`KIT-E-2412`) until someone with Manage access releases it (audited `files.release`) or it is
trashed; `/files?show=held` lists them. This is no virus scan: nested zips, macros in old `.doc`
files and JavaScript in a PDF's compressed parts pass unseen.

**Keep and legal hold.** A folder's **Keep** section sets how long each file is kept (30 days to 7
years; up to 3,650 days by API), and a folder or file can carry a legal hold with a reason (audited
`files.keep`). What either covers cannot be trashed, deleted or moved (`KIT-E-2413`, saying why and
until when), and no version is pruned meanwhile.

**Versions, Starred, Recent.** **Upload a new version** keeps the name, place and links; the new
content is judged as an upload under its own key (`files_items.content_key`), the old one becoming a
version (`files_versions`; the newest 10 kept). **Restore** brings one back as a new number: from 3
back to 2 is version 4. Both need Change, are audited and count toward room. **Star** is per person
(`files_stars`); **Recent** lists the 50 latest-changed files the person may see.

**Remarks** (`src/remarks.ts`, `src/pages-draw.tsx`, `/ui/draw.js`). On a picture's or PDF's page, **Remark** pins
words on a place and **Draw** a line round it: `files_remarks`, numbered per file inside the insert, the
place in hundredths of a percent, the line at most 200 points, 500 a file. Whoever may open the file
reads them; Change leaves, answers and closes them. One stays on its version and shows on newer ones
with "From version 2". Whoever put the version up hears of a remark, its author and those who answered
of an answer, its author of Done, never the one who acts: active people who may open the file now
(`src/hears.ts`), 12 at most, 4 by email. Audited without the words.

**A PDF's pages** (`src/drive-pictures.ts`, `/ui/pdf.js`). A Worker cannot draw a PDF, so the first
Remark, Ask for a yes or Compare draws it in that person's browser: 20 pages at most, 2,000 px, 20 MB
together, kept as one object beside the version (`files_versions.pages` holds the sizes), once, counted
as room and gone with it. The server checks that each page is a WebP or JPEG. Remarks and the client's
page then name the page.

**Two versions side by side** (`src/pages-two.tsx`, `/ui/two.js`; `?with=2`), page by page: **Slide**, **On
top**, **Blink** (once a second, every three with reduced motion). What changed is what a person wrote
with the new version or after; the portal looks for no differences itself. A held version is left out.

**A client's yes** (`src/asks.ts`, `src/ask-answers.ts`). **Ask for a yes** (`files.share`) makes a link
of 14 days to one version of a picture or PDF (`files_shares`, with a row in `files_asks` that stays when the
link is cleared) and emails it, or gives it to copy; with no email service it is always given to copy.
The page needs no sign-in and shows that picture, the words and two ways. **Yes** keeps the name typed,
the version and the time, once and for good, and emails the client a copy; it is no signed contract, and
the page says so. **Something should change** leaves remarks in the client's name, 20 at most, on the
place pressed or, unplaced, at the top. A newer version, the trash, a hold, **End the link** or a maker
switched off closes it. A reminder is a new key to the same question (`again_hash`). Opened is noted
when the picture is fetched, as mail scanners open links. The asker is told; a client never is.

**Limits** (`/files?show=limits`, for whoever holds `files.access`; set by an Owner), kept in
`files.room_rules` in MB, 0 for none:

| Limit | Rule |
|---|---|
| A person | Their own limit, else the largest of their roles' (a role without one lifts it), else `files.person_room_mb` (0). Counts what they uploaded, trash included (`KIT-E-2408`). |
| A location | Every file kept there by anyone (`KIT-E-2409`) |
| All files | `files.total_room_mb` (10 GB, the free R2 allowance), the portal's own bucket only (`KIT-E-2414`) |
| One person at most | `files.person_room_max_mb` caps every person's and role's limit |
| Warning | `files.room_warn_percent` (80) turns a bar amber, and Home's Needs you names a room past it: the person's own (to the trash), all files' for `files.limits.manage` (to Limits) |

Uploads past a limit are refused before storing when the length is known, removed after when not. Changes are
audited `files.room-set` (`files.limits.manage`).

## Links that end

A link hands one file to anyone holding it for 1 to 30 days, optionally for a number of downloads;
shown once, kept only as a SHA-256. Opening `/hooks/files/s/<token>` shows a page (who shared it,
their `note`, the file, until when) and counts nothing, so a mail scanner uses nothing up; its
**Download** button posts, sends the file and counts one (audited `files.share-download`). **Look at
it first** opens a PDF or picture in place, uncounted, on a link with no limit and no passcode
(`files.share-look`). It ends at its day, at its downloads, by hand, or when the file is trashed or
held: `410`, a page saying why, with an email to its maker ready to send, never the file's name. An
unknown token is `404`. While its maker is switched off or blocked, a link, a request or a
customer's share opens nothing (**Stopped**).

- **Passcode** (8 to 64 characters; a new one may not hold the company's, portal's or file's name (4
  letters or more), "oltrem", "password" or "passcode", or be one repeated character or a plain run): kept as a SHA-256 with the link's id, compared in constant
  time, on a never-cached, never-indexed page that does not name the file. A wrong one shows the page again (`403`); the 10th
  over the link's life locks it (`410`, audited `files.share-locked`).
- **Emailed** (`to`) as it is made, from the company's sending address, saying a passcode is needed
  but never what. The address is in the audit row.

## File requests

A link on a folder through which people outside send files in, without signing in. Made on the
folder's page by someone who may share and add there: 1 to 30 days, how many files (20, at most
100), an optional passcode and address; shown once (`files_shares` with `request`). It opens at
`/hooks/files/r/<token>`, up to ten files at once. Each holds its place first, is judged as an
upload, counts toward the location's room and is audited `files.request-upload`. It ends at its day, when full, by hand, after ten wrong passcodes, or when
the folder is trashed (`410`). The maker is
emailed once per sending.

A website form's file field (`@oltrem/forms`) sends its files the same way (`drive.takeFormFiles`), to
Website forms / the form's name, shown as "address (website form)", audited `files.form-upload`. A form
adds at most 100 MB a day (`FORM_DAY_BYTES`, `KIT-E-2416`, audited `files.form-full`).

## Shared with a customer

With `@oltrem/customers`, whoever may share can share a file with a customer's address for 30 days,
90 days or a year. No link: they download it signed in, under "Files shared with you" (the newest
20), audited `files.share-download` by `customers.door` without the address. It ends by hand, at its
day, or while the file is in the trash. The page refuses an address not among the customers; the
share route itself does not check it.

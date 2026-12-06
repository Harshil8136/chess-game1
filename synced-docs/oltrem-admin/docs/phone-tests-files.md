---
title: "Phone tests owed: Files"
status: living
owner: vendor
last_verified: 2026-11-24
sources: [archive/records/2026-11-23-files-explorer.md; modules/files/README.md; the records each line links]
---

# Phone tests owed: Files

> **In plain words.** The phone tests still owed on the Files page from its rebuild on 23 November
> on, kept in their own list so each list stays small enough to read whole. They run the same way,
> and a passed or failed line moves to [Phone tests owed](phone-tests.md)'s "Passed" or "Failed,
> to fix" with the date.

## Owed

From [record](../archive/records/2026-11-23-files-explorer.md):

| # | Open | You should see |
|---|---|---|
| P448 | Files on the phone: Upload, pick three files | A panel at the bottom, a bar per file filling; when all are done the folder shows them |
| P449 | On a computer: drag two files from the desktop onto the list, then a folder onto it | Both upload with their bars; the folder comes with its subfolders, made once |
| P450 | Tick two files and drag them onto a folder in the left tree | "Moved", and both are inside that folder |
| P451 | A file's three dots, Make a copy | "Copied", and a copy named "name (2)" beside it |
| P453 | Tick three files, Move to the trash | "Moved to the trash" for all three; Trash lists them |
| P454 | As a clerk without Delete for good: open a file's details | No Activity list; as the Owner, it lists who downloaded or previewed the file |

From [record](../archive/records/2026-11-23-files-access.md):

| # | Open | You should see |
|---|---|---|
| P463 | As the Owner: a folder's three dots, Manage access, Restrict this folder | "The folder is restricted…"; as someone with only a role at that location, it is gone from the list, tree and search |
| P464 | As the Owner on that folder: Who, pick that person, Level View, Give access | "Access was given"; as them, the folder is back |
| P465 | On one file: Who, a person, Level None (hide it), Give access | As them, the file is gone; Remove the entry and it is back |
| P466 | On a folder: a person from another location, View, tick View only, Ends on tomorrow, Give access | As them, Shared with me lists the folder; its files show Open and no Download |
| P467 | As someone without Change who has access: open a file's details page | No Manage access section |

From [README](../modules/files/README.md#limits-per-person-role-and-location-2026-11-23):

| # | Open | You should see |
|---|---|---|
| P476 | For: a person, Room 1, Set the limit; as them upload a file over 1 MB | "The limit was set"; their upload is refused with "Your room for files is full" |
| P477 | For: a location, Room 1; upload a file over 1 MB there | Refused with "This location's room for files is full"; another location still takes it |

From [record](../archive/records/2026-11-23-files-storage.md):

| # | Open | You should see |
|---|---|---|
| P479 | As the Owner: Files, Storage | Where files are kept, Storage connections (none), and a row of services |
| P480 | Pick Cloudflare R2 (or another), follow the steps, paste the fields, Join and check | "The storage was joined and checked", six lines starting OK (or a Note for versioning) |
| P481 | Set one location to that bucket, Save; upload a file there, open it | "Saved"; it uploads and opens; in the service's dashboard it sits in the bucket under files/ |
| P482 | Set the location back to This portal's storage; open that file again | It still opens: a file stays where it was stored |
| P483 | Remove the connection while a file is kept there | Refused: "This storage still keeps files"; delete it for good from the trash, then Remove works |

From [record](../archive/records/2026-11-23-files-safety.md):

| # | Open | You should see |
|---|---|---|
| P484 | As a clerk: upload a zip holding a program (.exe) | It uploads; the list shows "· Held for review"; its page says why, with no Download and no links |
| P485 | As the Owner: open that file's page | The same notice, and Release in the buttons; Release says "The file was released" and Download works |
| P486 | Upload a PDF made with a form button or JavaScript (or a zip with a password) | Held for review, with the reason in words |
| P487 | Files, Shared links (chip row on the phone) | Every open link: its file, location, maker, downloads, end date; End removes it from the list |

From [record](../archive/records/2026-11-23-files-versions.md):

| # | Open | You should see |
|---|---|---|
| P488 | A file's page: Upload a new version, pick another file | "The new version was uploaded"; Download gives the new content under the same name; Versions lists the one before with who and when |
| P489 | Restore on that earlier version | "That version is back"; Download gives the old content; Versions now lists the one it replaced |
| P490 | Star a file, then Files, Starred (chip row on the phone) | The file is listed with its location; as someone else, their Starred does not show it |
| P491 | Files, Recent | Files changed lately at your locations, newest first; the one you just changed near the top |

From [record](../archive/records/2026-11-23-files-requests.md):

| # | Open | You should see |
|---|---|---|
| P492 | A folder's page: File requests, 7 days, Files it takes 3, a passcode, Make a file request | "The file request was made" with the link and Copy; 0 of 3 files received |
| P493 | Open that link in a private window on the phone | A plain page "Send files to" the folder, with Your name, Passcode and Files; no sign-in |
| P494 | Fill in your name and the passcode, pick two files, Send | "Received, thank you" with both names; in the folder they show "your name (file request)"; the request shows 2 of 3 |
| P495 | End the request (on the folder's page or Files, Shared links), then open the link again | "This link has ended" |

From [record](../archive/records/2026-11-24-files-tidy.md):

| # | Open | You should see |
|---|---|---|
| P496 | A file with an earlier version: Download on that version | The earlier content downloads; the file itself still gives the newest |
| P497 | Files, Limits: a location's room just above its files; upload a new version of a big file, then another | The new version is taken; the next is refused with "This location's room for files is full" |

From [record](../archive/records/2026-11-24-files-access-review.md):

| # | Open | You should see |
|---|---|---|
| P498 | As the Owner: give two people access to a folder, one ending in 3 days; Files, Access review | Both listed with folder, location, level and "given by" you, soonest ending first; Ends within 14 days shows only that one |
| P499 | Tick both, End access, confirm | "End access" done for 2; the list is empty of them; signed in as them, the folder is gone again |
| P500 | Make a file request on a folder; send a file through it from a private window | An email "Files were sent to" the folder, with the sender's name and the file's name |
| P501 | A folder's details pane, Activity, Export (CSV) | activity.csv downloads and opens in a spreadsheet: When, Who, What, Outcome, Name |

From [record](../archive/records/2026-11-24-files-keep.md):

| # | Open | You should see |
|---|---|---|
| P502 | As the Owner: a folder's page, Keep each file for 30 days, Save; trash a file in it | "Saved"; the file's page says "Kept until" a date; trash is refused: "This is kept and cannot be deleted yet" |
| P503 | On another folder: Legal hold reason "Audit", Save; try to trash it, or move a file out | "On legal hold" on its page and its files' pages; both refused |
| P504 | Empty the reason and set No rule on both, Save; trash them again | Both go to the trash |

From [record](../archive/records/2026-11-24-files-makeover.md):

| # | Open | You should see |
|---|---|---|
| P524 | Files on the phone, inside a folder with files | Each file one short row: coloured icon, name, size and date under it; the chips at the top scroll sideways |
| P525 | Press New, then New folder; then New, Upload files | A menu: Upload files, Upload a folder (computer), New folder; the folder is made; files upload, a bar each |
| P526 | Tick one file (on a computer, hover a row for its tick) | The bar with Move to the trash appears only then; untick it and it goes |
| P528 | Files, Settings tab | Each setting's name and short line on the left, its box on the right (stacked on a phone); the last two say "Change it on its own page" (Limits, Storage) |

From [record](../archive/records/2026-11-24-files-item-page.md):

| # | Open | You should see |
|---|---|---|
| P531 | The three dots on a file's page | Rename, Move, Make a copy, Upload a new version and Move to the trash (red); Rename and Move open a small dialog |
| P532 | Who has access, Add people; pick a person, Edit, an end date, Give access | A dialog rising from the bottom on a phone; then their row: initial, "Person · Edit, ends" date, an X to remove |
| P533 | On a folder's page, Restrict, then Open to the location | First row "Only the people added here"; then "Everyone whose role reaches" the location again |
| P534 | Links, New link, Make a link; End on its row | The link shows once to copy; its row shows downloads and end date; End ends it |

From [record](../archive/records/2026-11-24-files-public-pages.md):

| # | Open | You should see |
|---|---|---|
| P536 | Open a link that has ended, on the phone | A card in the middle: "This link has ended" and what to do, in the phone's light or dark |
| P537 | Open a link with a passcode, in a private window | A card with a lock, the Passcode box and a wide Download button; a wrong one says so in red |
| P538 | Open a file request, in a private window | "Send files to" the folder, "1 Dec 2026", Your name, the passcode if asked, Files, a wide Send |

From [record](../archive/records/2026-11-24-files-storage-moves.md):

| # | Open | You should see |
|---|---|---|
| P539 | As the Owner: Files, More, Storage; set a location to your bucket, Save; Move 10 now, repeat | "10 files moved" and how many are left, then "Nothing is left to move"; files still open |
| P551 | On a working bucket: Bring in files already there, a folder, a location, Bring them in | "N files brought in", with their names; a second press brings none and says they were left out |
| P552 | Open a brought-in file, then delete one for good from the trash | It opens; the deleted one is gone from the bucket too |

From [record](../archive/records/2026-11-24-files-held-review.md):

| # | Open | You should see |
|---|---|---|
| P553 | As the Vendor or Owner: upload a `.exe` (or a zip holding one), press its name | The panel says Held for review, why, with Release and Move to the trash; Release opens it to everyone who may open it |
| P554 | Files, More, Held for review (phone: that chip) | Each held file with location and why; Release or Move to the trash returns to the list with a notice; a clerk does not see it |

From [module README](../modules/files/README.md):

| # | Open | You should see |
|---|---|---|
| P555 | Open Files on the phone | Folder name, search button, Sort, List/Grid and + on one row, the list under it; the search box stays open after a search |

From [record](../archive/records/2026-11-24-files-details-panel.md):

| # | Open | You should see |
|---|---|---|
| P556 | Press a file's name, as the Vendor or Owner | Type in words ("Program (EXE)", "PDF document"); Changed in your time, by your name; Who has access with its rows and open links |
| P557 | In the panel: Add people, pick A group (or A role), pick one, Edit, Give access | Only that list shows; back in the panel with "Access given" and a row with Edit by a green dot |
| P558 | Activity in the panel | Each line: coloured icon, your name, plain words ("gave Edit access", "uploaded") and local time; no files.access-grant |

From [record](../archive/records/2026-11-25-files-one-title.md):

| # | Open | You should see |
|---|---|---|
| P563 | Files: Starred, Recent, Shared with me, Shared links; under More: Held for review, Access review, Limits, Storage | "Files" keeps its size, no second heading; the marked chip shows where you are; each list a card with tile, name and count |
| P564 | Press a file's name, then Rename, move or share | Title still "Files"; a card with the file's coloured tile, name, type, size, date, star, menu and Download, and where it is; Details shows local time |

From [record](../archive/records/2026-11-25-files-file-page-makeover.md):

| # | Open | You should see |
|---|---|---|
| P567 | Open Files, press + New, on a phone and a computer | The menu opens under the button (on a phone, rising from the foot): Upload files, Upload a folder (computer only), New folder, on coloured tiles |
| P568 | Open a .md or .txt file's page, then a spreadsheet's | The .md shows its text where the blank box was; the spreadsheet has no box; the head is tinted in the file's colour with type, size, date and place on one line; cards have coloured icons |
| P569 | Press a file's name in the folder | The panel head is tinted in the file's colour with type, size and a Close button; no Links line; Who has access and Activity are coloured-icon cards |

From [record](../archive/records/2026-11-25-files-review.md):

| # | Open | You should see |
|---|---|---|
| P576 | On the phone, press + New, then New folder | All three rows show in full; the menu closes as the dialog opens |
| P577 | On the phone, open Sort | Every choice shows in full, none cut off |
| P578 | On the phone, press a file's name | The panel starts below the top bar: Star, Download, Rename, move or share; in the trash, Restore; a .md has no text box; Who has access and Activity show in full |
| P579 | On the phone, switch to the grid | Two columns, each name on up to two lines |
| P580 | Move a file to the trash, open Trash, press Restore | The heading reads Trash · and the place; Restore lands back in its folder with "Restored" |
| P581 | Upload into a place that holds new files | The upload line says it is held for review, not Done |
| P582 | Open the menu of a file kept by Keep for or held | No Move and no Move to the trash |
| P583 | Search for a name that is not there, then open a deleted file's link | "Clear the search" under the empty list; the gone file shows Back to Files |
| P584 | Press a file's name, then Close, then another file | The panel slides in from the right as the page dims, slides out on Close, and stays still between files |
| P585 | Upload two files | One blue box: the title and Stop on one line, each file with its percent and a thin bar, Done as each is sent |
| P586 | Move a file to the trash; on the phone, open a PDF's panel | Two lines: Moved to the trash, then Deleted for good in 30 days with Undo; the PDF panel shows Open in a new tab, no blank box |

From [record](../archive/records/2026-11-25-files-menu-trash-move.md):

| # | Open | You should see |
|---|---|---|
| P587 | Open Files on a computer, then on the phone | No Files rows in the sidebar; under the head one row: your locations, Starred, Recent, Shared with me, Shared links, Trash, More (manager: reviews, Limits, Storage, usage); current one marked |
| P588 | Trash: tick two rows, Delete for good, then Empty the trash | Each asks first; after yes the rows are gone and a notice says how many |
| P589 | In a folder tick two files, press Move, choose a folder by its path | Both land in that folder and the page says It was moved |
| P590 | Shared links (or a file's Links): press End it | A question names the link and says it cannot be undone; Keep it leaves it open |
| P591 | Search a folder for a word that is elsewhere | Search all of Files opens the portal search with that word |

From [record](../archive/records/2026-11-25-files-type-and-steps.md):

| # | Open | You should see |
|---|---|---|
| P592 | Open a folder with pictures and PDFs, press Pictures in the Type row | Only the pictures stay; All shows everything again; the counts match |
| P593 | Press a file's name, the right arrow beside Close, then swipe sideways | The panel shows the next file, then the one before; no arrow at either end |
| P594 | On a computer, drop a file from the desktop onto a folder's row | It uploads into that folder, and that folder opens |

From [record](../archive/records/2026-11-25-files-storage-management.md):

| # | Open | You should see |
|---|---|---|
| P595 | Open Files, Limits as an Owner | A Room for files card: a bar of what the portal keeps out of the room (10 GB at first), and fields for the room for all files, per person, the most for one person and the warning share |
| P596 | Set Most room for one person to 100, a person's own limit to 500, press Save | The page says it was saved; that row reads 100 MB, and Own limits says it counts as 100 |
| P597 | On People press Change beside a person | The Own limits form opens with that person chosen |
| P598 | Open Files, Storage | A Cloudflare use card: R2 storage, Class A and Class B bars, The other services; numbers show within 15 minutes of a token being set; before, not measured yet |
| P599 | Open Files, Limits without the permission to set it | The numbers show without fields; a line says an Owner gives that permission under Users and access |

From [record](../archive/records/2026-11-25-files-supabase-storage.md):

| # | Open | You should see |
|---|---|---|
| P600 | Files, Storage: press Supabase Storage in the services row | Your Supabase projects, joined under Data; pressing one fills in its project ref |
| P601 | Make an S3 key on Supabase (Storage, S3); paste it with bucket and region; Join and check | Every check passes (versioning as a note); the bucket is offered to a location; Bring in lists its files |

From [record](../archive/records/2026-12-01-files-room-in-needs-you.md):

| # | Open | You should see |
|---|---|---|
| P602 | As an Owner set Room per person small and Warning share to 50; upload past half; open Home | Needs you says Your room for files is N% used, with what is used of what; pressing it opens the trash |
| P603 | Set Room for all files small enough to pass the warning share; open Home | Needs you says The room for all files is N% used; it opens Limits. Without the permission to set the room, it is not shown |

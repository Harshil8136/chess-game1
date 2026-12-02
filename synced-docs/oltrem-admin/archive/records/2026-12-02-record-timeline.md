---
title: "Audit log: a record's History tells its changes first"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/audit-log.tsx, packages/screens/src/screens.tsx]
---

# Audit log: a record's History tells its changes first

**Changed.** Phase 7 of the Audit log. Narrowed to one record (`target=`, the History button), the
log opens with "History of <name>": how many changes and by whom, the last one's time, then each
change in a line, newest first, with up to three fields as "Field: before → after". Reads and
refusals stay in the rows below. The line above the rows names the record, not its id. Phone
test P1282 of phase 6 became P1290: another thread had taken P1282.

**Why.** The owner asked for the next parts on 2 December; a record's life should read without
opening each row.

**Before → after.** One tap per row to see what changed → every change on one screen.

**Checked.** A screens test (changes only, by whom, fields, more, nothing changed) and a client
test (a task's page links to History; the log opens with its story); `pnpm verify`. No new
route, query, write or table: the page reuses the rows it already reads.

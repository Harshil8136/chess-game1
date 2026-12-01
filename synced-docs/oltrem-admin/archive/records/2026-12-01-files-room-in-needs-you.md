---
title: "Files: a room filling up shows in Needs you"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [modules/files/src/drive.ts; modules/files/src/module.ts; modules/files/test/files.test.ts]
---

# Files: a room filling up shows in Needs you

**Changed.** Home's Needs you now names a room for files past the warning share
(`files.room_warn_percent`): the person's own room, linking to the trash, and the room for all
files for whoever holds `files.limits.manage`, linking to Limits. **Why.** The warning share only
coloured a bar on a page nobody opens until an upload is refused.
**Before → after.** A full room was found by a refused upload → it is named on Home from the
warning share on, with what is used of what.
**Checked.** Files tests on real D1: the person's item, all files' item only for the room setter,
nothing under the share or without a room; full `pnpm verify` (in the commit); phone tests
P602-P603; a real phone not checked.

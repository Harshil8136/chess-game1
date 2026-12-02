---
title: "Audit log: an opened entry in one order, runs of reads as one row, keys by name"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/audit-log.tsx, packages/core-ui/src/theme.css]
---

# Audit log: an opened entry in one order, runs of reads as one row, keys by name

**Changed.** An opened entry shows why it was refused and what changed first, then two lined-up
lists (who, when, sign-in, device; place, network, address, request), each "Show all" beside the
value it narrows to; the action, entry number, fingerprint and raw browser words fold under
Technical details. One caller's reads with no pause of 15 minutes are one row ("made 4 reads in
Email and Campaigns") listing each read. An API key reads as its name; "A browser that gave no
name" is no longer shown. **Why.** The owner's screenshot of 2 December: four headed columns of
facts read as "one blob, scattered information", and an AI assistant's reads took a row each.

**Before → after.** Four headed columns and a separate row of links, a key as `key-b7da…`, six
rows for six reads → one order of facts, links beside their values, the key's name, one row a run.

**Checked.** `pnpm verify`; phone tests P787 and P791 reworded, P1260-P1261 added; screenshots of
an opened entry at 390 and 1440 px, dark. Not checked: the live portal (after the push).

---
title: "A calmer CRM record page and side panel, and smaller edit fields everywhere"
status: record
owner: vendor
last_verified: 2026-12-12
sources: [this commit]
---

# A calmer CRM record page and side panel, and smaller edit fields everywhere

**Changed.** The record's middle is a workspace: Overview (composer first, a Brief of the long
texts, tasks, Upcoming, Email), Activity (what people logged) and History (chips All, Notes,
Activities, Deals, System). The facts are one quiet strip; About is plain (labels on one line,
long texts whole, City, Province / State, Country, the website said once, no letter badges or
flags); Related has count pills, stage and label tags, Unlink under "…", one list for every empty
kind (Portal access says Invite). The side panel gains Follow, Log and Deal, tab counts, "6 of 50"
by its arrows and a plain tab bar. Every input and form button is 36 px under a mouse with a soft
focus ring; a key's timeline line reads its name and an API tag; times say "4 hours ago".
**Why.** The owner's two specs and screenshots of 12 Dec ("buttons and type bars are big and
thick", the tinted fact cards "look terrible").
**Before → after.** History filled the middle, tinted cards and coloured groups, raw key ids →
work first, one neutral strip, plain groups, named keys.
**Checked.** `pnpm verify` (see the commit); phone tests P1930-P1933. Not checked: real phones.

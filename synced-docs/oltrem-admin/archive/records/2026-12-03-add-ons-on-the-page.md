---
title: 'The Vendor picks add-ons on the portal, not with a command'
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/core-config/src/module.ts, packages/screens/src/parts.tsx, packages/cli/src/addons.ts, packages/cli/src/release.ts, packages/cli/src/fleet.ts, the owner's message of 2026-12-03]
---

# The Vendor picks add-ons on the portal, not with a command

**Changed.** Follows [the add-ons record](2026-12-03-add-ons.md). The `oltrem addons` command is
gone. The Vendor ticks the add-ons on the portal's own Settings, Modules page (a section only the
Vendor sees) and presses **Save add-ons**; the list is kept in the portal's database
(`oltrem_meta` `build_addons`, no row is every add-on), with what each needs added (quotes and
invoices bring customers) and an audit row. Each release, a push's or the fleet's, and
`npm run deploy` read it and write `src/addons.ts` before they build; the fleet counts it among the
choices, so a change is built at the next update. Owners still see only **Not installed**.
**Why.** The owner's rule: no command-line work on a repository. A page and one Save is the least
work; an immediate rebuild from the portal would need the Vendor's deploy key inside every client's
portal, so the change waits for the next update instead.

**Before → after.**

| | Before | After |
|---|---|---|
| Who changes a portal's add-ons | the Vendor, `oltrem addons` in its folder | the Vendor, on the portal's page |
| Where the list lives | the repository's `src/addons.ts` | the portal's database, written into the build |

**Checked.** `pnpm verify` (summary in the commit). Tests: the route keeps the list with its needs,
refuses an Owner and an unknown name, removes the row for every add-on; the page shows each
add-on's state and posts it; the release writes the file from the stored list and keeps it when
the read fails; the fleet's choices take the stored row. Not checked: a fleet run on a real portal
with add-ons removed.

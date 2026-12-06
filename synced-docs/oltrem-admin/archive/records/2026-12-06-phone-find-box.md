---
title: "A list's find box keeps its own line on a phone"
status: record
owner: vendor
last_verified: 2026-12-06
sources: [this commit]
---

# A list's find box keeps its own line on a phone

**Why.** The owner's phone shot of the keys page (6 Dec): the search box had shrunk to nothing
under the "All" chip. A toolbar keeps one line and scrolls sideways on a phone, and the find box's
wrapper (`min-w-0 flex-1`) gave all its room to the chips.

**What changed.**

- Under 48rem a toolbar that holds a find box wraps: the find box takes a full line, the chips the
  next. No page grows wider than the screen.
- App tiles (`.ui-picks-apps`) are at least 12rem wide, so a phone shows one per line and names
  stop breaking mid-word.
- A page's buttons sit beside its tabs only when they fit: seven tabs, six tabs and three buttons,
  or five and four put them on their own line under the tabs. "Make a key" no longer lay over the
  keys page's Developer tab, and Contacts and Customers alike.

**Checked.** `pnpm verify` (see the commit). Keys page at 390 px dark: find box 348 px, chips under
it, no sideways page scroll. Tabs against buttons at 1100, 1440 and 1840 px on keys, contacts,
deals, people, quotes, invoices, audit, clients and customers: no overlap. Phone test P1552. Not
checked: a real phone.

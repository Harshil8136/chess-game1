---
title: "@oltrem/screens: the frame: toolbar, reads, views, panel, bell, sidebar, tabs, width"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src; split from packages/screens/README.md]
---

# @oltrem/screens: the frame (1 of 3)

> Part of [the @oltrem/screens README](../README.md). Every page sits in one frame, drawn on the
> server. Next: [the frame, 2 of 3](frame-2.md).

## The frame

| Part | What it does | Where |
|---|---|---|
| Toolbar | The search, one row of loose chips, then a Filters button for the rows marked `fold` (ChipRow) and saved views, open while one is `on`. A chip's `tone` is a dot, a thing's `hue` its colour. | `foldFilters` in `client/frame.js` |
| A module switched off | Gone for that request: no sidebar entry, tab, Home card, Needs you or search hit; its pages answer 404. The page names the part; Vendor and Owners get Switch on (`POST /do/switch`). | `partsOff` from `@oltrem/core-http`, `PartOff` |
| A section closed to a person | Held in nothing or off (`/me` `hidden`): no sidebar entry, search hit or pin; its pages say 403. | `closedTo` |
| Reads go together | After who is signed in, the bell's count, tabs, saved views and the page's reads start at once. | `probe`, `beside` in `src/screens.tsx` |

- **Saved views** (a page that sets `views`): the person's views as a sideways row of chips, All
  first; Save view (its dialog asks the name) or Remove view, posted to `/do/views` and
  `/do/views/remove` (`/api/users/me/views`). Twelve a page; one D1 read, none with users off.
- **A record beside its list** (frame script): a link inside `[data-peek="<dialog id>"]` whose
  path starts with that dialog's `data-peek-panel` opens in the dialog: the script shows the page's
  `[data-peek-body]` in `[data-peek-slot]`, its `[data-peek-title]` in `[data-peek-name]`,
  and points `[data-peek-full]` (Open as a page) at it. Links under that path and forms stay;
  others close it; after a change the list's live block is fetched again.
  The panel (core-ui `PeekPanel`) lies over the page; a marker glides to the open row
  (`data-peeked`). `scope="/audit"` takes `/audit?entry=7`, named in the address while open;
  `--h` in the body's `style` colours the top line. Its requests carry `x-oltrem-peek: 1`, so a
  page may answer with a small body of its own (the CRM's `peek.tsx`); `data-peek-out` leaves.
- **Back in that panel** (`client/trail.js`): a press closes or steps back the top layer. A link
  inside is a step: a history entry, a Back arrow, a trail; rows, arrows, J and K replace.
  Escape and Back step, then close; so do X and empty ground. Typed words ask first. A save keeps the
  other forms' words (`peek-keep.js`).
- **Drag to move** (frame script): an element `data-drag="<form id>"` dropped on a
  `[data-drop="<value>"]` puts that value in the form's `[data-drop-into]` input and sends it.
  Buttons do too.
- **A time that counts down** (frame script): `data-count-to="<ISO time>"` is rewritten each
  second; `data-count="tick"` each minute.
- **Notifications**: a bell at the right of the head and in the phone's bar, with the unread
  figure (to "99+"). One indexed read a page.
  The bell's panel (`notify-panel`) is filled from `/notifications`. What waits comes first, then by day.
  A kind in `ANSWERS` is answered on its row; in `WORDS`, with words under it.
  `/notifications/:id` marks it read and opens its page, so its links are `data-no-prefetch`.
- **Keep portal emails in your main inbox** (`#primary` on `/notifications`, while email names a
  domain): a Gmail filter, a vCard and a test send, with steps for a computer, phone and Outlook.
  `src/primary.ts`, from `GET /api/email/primary` ([pages](pages.md)). One more read.
- **Bulk actions** (a module that declares `bulk`): row ticks and `BulkBar`; a destructive action
  asks first. `/do/bulk` calls `POST /api/<module>/bulk/<action>` once and returns with
  `?bulk=<module>.<action>.<done>.<refused>`, which the list reports.
- **The menu**, from 768 px, is the sidebar (224 px), compact (196), the rail (72, panel 236) or
  focus (the portal's default, `settings.nav_layout`). Past 14 pages (`side-nav.tsx`) it is Home,
  Your pages and the groups, one open (`/ui/nav.js`). A person picks theirs on Appearance (`prefs.nav`); the Vendor
  may lock the portal's (`settings.nav_locked`, `navLayoutOf` in `src/layout.tsx`). The rail is the
  sidebar closed to icons (`data-nav` and `data-side` on `.ui-frame`): Search, Home, then one icon
  and name for each group, its pages and up to three of its actions in a panel that opens on a
  press (or a pause of the pointer), closes on Escape or a press outside, and moves by the arrow
  keys. A star fills Your pages (`prefs.stars`, 40; `settings.pinned`); until the first, the six opened most (a day's usual six on day one); `resolveMenu` lays `settings.menu` and `prefs.menu` over the pages; `/ui/side.js` holds the keys. The sidebar (tinted `--ui-side`): an arrow that
  closes it, the mark, Search, Home, the groups and who is signed in; rows 36 px (44 px on touch).
  Search (or `Ctrl K`, `⌘K`, "/") opens `dialog#go-palette`, filled by `/ui/find.js`. Rules, not
  AI, read the words (`src/find-read.ts`): "call Amelia Friday 2 pm" makes a task, with Undo. Then matches in `template[data-go]` (`GoList`: a page's `actions` and `theirs`), in
  `/search?as=json`, and Ask AI. `>` is orders only, `#` records only.
- **Undo after a save** (`just-saved.ts`): what an Undo puts back rides in the address, so the button
  is drawn only at the address this browser's own save led to (a hash in the `oltrem_saved` cookie,
  5 min). Drawn with `UndoToast`, or ask `savedHere(c)`.
- **Keys** (`KEYS`): `J`/`K` mark a row, `Enter` opens it, `X` ticks it, `?` opens `dialog#portal-keys`, not while typing.
- **Groups**: Customers (rose), Work (green), Team (amber), Email (cyan), Admin
  (violet). A module joins its group at its `before`; an unknown one sits before Admin
  (`groupRank` in `src/layout.tsx`). `hueOf` tints a group's heading, dot and icons.
- **Tabs.** Sections naming the same `tabs` (`PageNav.tabs`) fold into one sidebar entry, leading
  to the first tab (`tabSet`, `sideEntries` in `src/layout.tsx`). The tabs sit under the head
  (`PageHead`): on a set's pages the heading is the set's name and the marked tab names the page; a
  page inside a tab keeps the row and puts its title under it; a section without tabs shows one
  back link ("‹ Data"). Tabs are links on an underline, the marked one in the group's colour, with
  a count from the page's `counts`. On a phone the row scrolls sideways and reopens where it was;
  arrow keys, Home and End move between tabs; from 1024 px it sticks at the top. Five tabs a set
  at most: a page that belongs to a tab names it in `under` and shows as an "Also here" chip.
  `NavEntry.may` says who sees a tab.
- **Width.** A page is a `console` (default) or a `form` (`kind` in its answer). A console runs to
  96 rem with gutters of 16 px on a phone and 32, 40 and 48 px from 1024, 1280 and 1536 px; a form
  keeps its content to 56 rem; sign-in pages are a 40 rem column. A page with no entry of its own
  sits under the entry its path starts with (`/email/sent/7` under Sent). With every kit module
  on, the sidebar holds 19 entries besides Home, in the five groups; `NAV` in `src/layout.tsx`
  lists every entry and its tabs, and Settings leads with its home (Settings, Features, Set up for
  your business, All settings).

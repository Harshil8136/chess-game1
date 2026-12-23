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
| Toolbar | The search, one row of loose chips, then a Filters button for every row marked `fold` (ChipRow) and the saved views, counting those `on`; open from the start while one is. A state chip shows its `tone` as a dot, a thing chip its `hue`. | `foldFilters` in `client/frame.js` |
| A module switched off | Gone for that request: no sidebar entry, tab, Home card, Needs you or search hit; its pages answer 404. In the browser the page says which part is off; the Vendor and Owners get Switch on (`POST /do/switch`). | `partsOff` from `@oltrem/core-http`, `PartOff` |
| A section closed to a person | Held in nothing or switched off (`/me` `hidden`): no sidebar entry, search hit or pin; its pages say so (403). | `closedTo` |
| Reads go together | A page learns who is signed in, then starts the bell's count, the tabs the person may open, the saved views and its own reads at once. | `probe`, `beside` in `src/screens.tsx` |

- **Saved views** (a page that sets `views`): the person's views as a sideways row of chips, All
  first; Save view (its dialog asks the name) or Remove view, posted to `/do/views` and
  `/do/views/remove` (`/api/users/me/views`). Twelve a page. One D1 read; none when users is off.
- **A record beside its list** (frame script): a link inside `[data-peek="<dialog id>"]` whose
  path starts with that dialog's `data-peek-panel` opens in the dialog: the script shows the
  page's `[data-peek-body]` in `[data-peek-slot]`, its `[data-peek-title]` in `[data-peek-name]`,
  and points `[data-peek-full]` (Open as a page) at it. Links under the same path and forms stay
  in the panel; any other link closes it; after a change the list's live block is fetched again.
  The panel (core-ui `PeekPanel`, `ui-on-top`) lies on top of the page, never dimmed or narrowed;
  another row changes it in place. A marker glides to the open row (`data-peeked`); the arrow
  keys, K and J step. `scope="/audit"` takes `/audit?entry=7`, named in the address while open;
  `--h` in the body's `style` colours the top line. Its requests carry `x-oltrem-peek: 1`, so a
  page may answer with a small body of its own (the CRM's `peek.tsx`); `data-peek-out` leaves.
- **Drag to move** (frame script): an element `data-drag="<form id>"` dropped on a
  `[data-drop="<value>"]` puts that value in the form's `[data-drop-into]` input and sends it.
  Without a mouse or the script, the page's own buttons do the same. Used by the CRM's deal board.
- **A time that counts down** (frame script): `data-count-to="<ISO time>"` is rewritten each
  second ("in 4 min 12 s", "Due now"); `data-count="tick"` rolls on each minute. Used by Scheduled jobs.
- **Notifications**: a bell at the right of the head and in the phone's bar, with the unread
  figure (to "99+"). One indexed read a page; none without users.
  The bell opens a panel (`notify-panel`; X, Escape or a tap outside close it) filled from
  `/notifications`. What waits comes first, then by day.
  A kind in `ANSWERS` is answered on its row; one in `WORDS` (a no, a reply) takes words under it.
  `/notifications/:id` marks it read and opens its page, so its links are `data-no-prefetch`.
- **Keep portal emails in your main inbox** (`#primary` on `/notifications`, while email names a
  domain): a Gmail filter, Add to contacts (one vCard) and Send me a test, then steps for a
  computer, a phone and Outlook. Built in `src/primary.ts` from `GET /api/email/primary`; the
  routes are in [pages](pages.md). One more read; none without email.
- **Bulk actions** (a module that declares `bulk`): a tick on each row and one for the page, and
  `BulkBar` with the module's actions, held until a row is ticked; a destructive action asks in a
  dialog. Posts to `/do/bulk`, which calls `POST /api/<module>/bulk/<action>` once and returns with
  `?bulk=<module>.<action>.<done>.<refused>`; the list reports both counts.
- **The menu**, from 768 px, is the sidebar (224 px), compact (196), the rail (72, panel 236) or
  focus (the portal's default, `settings.nav_layout`). Past 14 pages (`side-nav.tsx`) it is Home,
  Your pages and the groups, one open (`/ui/nav.js`). A person picks theirs on Appearance (`prefs.nav`); the Vendor
  may lock the portal's (`settings.nav_locked`, `navLayoutOf` in `src/layout.tsx`). The rail is the
  sidebar closed to icons (`data-nav` and `data-side` on `.ui-frame`): Search, Home, then one icon
  and name for each group, its pages and up to three of its actions in a panel that opens on a
  press (or a pause of the pointer), closes on Escape or a press outside, and moves by the arrow
  keys. A star fills Your pages (`prefs.stars`, 40; `settings.pinned`); until the first, the six opened most (a day's usual six on day one); `resolveMenu` lays `settings.menu` and `prefs.menu` over the pages; `/ui/side.js` holds the keys. The sidebar, tinted with the portal's colour (`--ui-side`): an arrow that
  closes it, the mark, Search, Home, the groups and who is signed in; rows 36 px (44 px on touch).
  Search (or `Ctrl K`, `⌘K`, "/") opens `dialog#go-palette`, which `/ui/find.js` fills. Rules, not
  AI, read the words (`src/find-read.ts`): "new quote for Bluebird" opens it for them, "call Amelia
  Friday 2 pm" makes a task and "clock in" clocks in at once, with Undo; "Bluebird quotes" lists
  theirs. Then what matches in `template[data-go]` (`GoList`: a page's `actions` and `theirs`), in
  `/search?as=json`, and Ask AI. `>` is orders only, `#` records only.
- **Undo after a save** (`just-saved.ts`): what an Undo puts back rides in the address, so the button
  is drawn only at the address this browser's own save led to (a hash in the `oltrem_saved` cookie,
  five minutes). A page draws it with `UndoToast`; one that draws its own asks `savedHere(c)`.
- **Keys** (`KEYS`): `J`/`K` mark a list row, `Enter` opens it, `X` ticks it, `?` opens `dialog#portal-keys`; not while typing.
- **Groups**, in order: Customers (rose), Work (green), Team (amber), Email (cyan), Admin
  (violet). A module joins its group at its `before`; an unknown group sits before Admin
  (`groupRank` in `src/layout.tsx`). A group's colour (`hueOf`) tints its heading, dot and icons.
  Open, the sidebar and the phone's panel are 17 rem (less 56 px on a narrow screen).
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

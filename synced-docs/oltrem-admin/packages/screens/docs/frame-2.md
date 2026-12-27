---
title: "@oltrem/screens: the frame: account, phone bar, one sidebar, no reloads, live blocks"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src; split from packages/screens/README.md]
---

# @oltrem/screens: the frame (2 of 3)

> Part of [the @oltrem/screens README](../README.md). Before: [1 of 3](frame.md); then
> [3 of 3](frame-3.md).

## The frame, continued

- **Closed to icons.** The arrow closes the sidebar to the rail (1 of 3): `POST /do/side` posts
  `side` and `back` (`__Host-oltrem_side` cookie).
- **Your account**, at the foot: initials, name and role, and a menu (the ellipsis) with it,
  Appearance (`/look`), the theme as three icons, and Sign out. The theme posts `theme` (light,
  dark, system) and `back` to `POST /do/theme` (`__Host-oltrem_theme` cookie, `data-theme`).
- **Around the page.** `moves.js` puts the page's colour in the `theme-color` tags and the
  `__Host-oltrem_bar` cookie, which `/site.webmanifest` answers: Android paints an installed app's
  gesture strip so.
- **On a phone**, (`phone-nav.tsx`) a top bar: Menu, Back inside a section, the page's name, the
  buttons of a page with no tabs (`actOf`), Search, Ask AI, bell. Menu slides in the sidebar
  itself (`aside#portal-menu`), whole whatever `data-nav` says; Add beside its
  search (six `actions`); `prefs.drawer` is its width. No bar along the foot.
- **One sidebar, everywhere.** No second pane, no phone section menu. A page's own menu (Email's
  folders, `MailShell`) is drawn in the page: `Frame` renders the body inside core-ui's `SideMenu`
  context, where `MailShell` leaves its folders (`SideMenuData`), then the head, then `PageMenu`
  under it. Its colours: `--ui-side`, `--side-*`.
- **What waits** (`side-wait.tsx`): a count also sits on the row that opens its list (`page`).
  Where a browser lacks `commandfor` (Safari before 26.2, Samsung Internet, Firefox before 144) the
  script does what the button asks and closes a `closedby="any"` dialog on a press outside.
- **The first page of a fresh copy.** `createScreens` draws the frame once while the Worker loads
  (`warmFrame`), so the first request finds it compiled.

## No reloads

The frame's script (`src/client/frame.js`, served at `/ui/app.js` under its version) opens a
portal link, a search, a filter or a form's change in place: it fetches the next page and swaps
`main.ui-page` only.

| Behaviour | How |
|---|---|
| How a trip ended | A page shows `?trip=` once: on a load or a swap the script drops it from the address (`replaceState`), so a reload or Back never repeats it. |
| A refused form | Keeps the address it was sent from. On a refusal (`data-refused`) the script refills it by field name (not hidden, file or password), reopens its dialog and puts the reason at its top. |
| A sign-in that ended | `/ui/hold.js` wraps `fetch`: a change met by a 401 asks for the sign-in and goes again; with no answer never (it may have arrived). Words typed in a post form are kept a week, sealed with `/me/keep`'s `hold` key, under "Left unfinished" (`ui-hd`). Sign-out empties it. |
| No connection | `data-hold="New task"` on a form or its button: with no answer it is kept, sealed (`/ui/wait.js`, 20 MB, a week), and goes by itself under its first id; other forms say why. Never on mail, money, approvals, rights or a delete. A redirect with `already=Maya` says who was first. |
| Motion | The moves (`/ui/moves.js`, `ui-mv`), 280 to 400 ms, bars and head still: a row or its panel (`ui-peek`) grows into its record and closes back; a tab passes its way; other pages rise 10 px; a row a form took off folds, Undo opens it. The marked tab, segment or section carries `.ui-mark`, which glides. None under reduced motion. |
| Focus and scroll | Focus moves to the new heading or to a form's errors. A change back to the same page keeps its scroll and brings its outcome into view. A link to `#section` is the browser's own. |
| Fetch ahead | The page under the pointer is fetched a moment ahead. `data-preload` (Email's folders) fetches its links when idle, 16 at most; `data-preload-skip` opts out; nothing on data saver. |
| Pages kept in memory | Each opened page stays in the tab's memory for 15 minutes, 40 at most, never on disk. It shows at once; past a minute it is fetched again and swapped in unless the person has tapped, typed or opened a dialog. Any change sent (but `/do/side`, `/do/theme`) or a failure forgets them all. |
| Marked once shown | `data-seen` naming an `/api/…/read` address sends it an empty JSON POST once the page is shown, never when only fetched ahead or kept. |
| Loading | The loading orb (`oltremOrb`) in a round chip at the top, and in a form's button while it sends; after 150 ms the page dims (`data-loading`). One still frame under reduced motion. |
| A change shown at once | A form or button with `data-optimistic` changes its row (`data-optimistic-row`) or the ticked rows before sending: `hide`, `set:<name>`, `unset:<name>`, `toggle:<name>` (with `aria-pressed` and `data-optimistic-label`). No answer puts them back and says so. |
| Small helpers | `data-copy` copies a value. `data-fill` (a field's id) puts its `data-value` there. |
| Lists to filter | `data-filter` hides the `data-filter-item` rows and emptied `data-filter-group`s of the element it names, and shows its `data-filter-empty` line when none match; the control starts `hidden` with `data-enhance`. |
| Script errors | An uncaught error goes to `/do/browser-error`, once per kind, three a page; a kind opens an Alerts warning once in 10 minutes. |

## The page alone

Each page carries a key of its frame (`data-frame`: name and icon, the person, the sidebar's rows,
the unread count, a page's own menu). The script sends it as `x-ui-frame`; when the new page's key
matches, the answer is only `<div class="ui-frame" data-here="…"><main>…</main></div>`, 40 to 80
percent smaller; `data-here` names the sidebar row to mark. Else it opens whole.

## Live blocks

A block with `data-live="name"` and `data-refresh="seconds"` (five at least) is refetched (from the
page, or the lighter one `data-refresh-from` names) and swapped alone. No fetch while the tab is
hidden, a dialog is open, a page is loading or the person is in a form. A copy without
`data-refresh` stops it; a failed fetch dims the block (`data-stale`) until one works.

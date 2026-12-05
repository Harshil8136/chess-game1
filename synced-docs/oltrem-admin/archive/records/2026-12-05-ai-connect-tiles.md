---
title: "Connect an AI app: a tile an app, each opening its own window"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [packages/screens/src/api-keys.tsx, packages/screens/src/access.tsx, packages/core-ui/src/primitives/brand-button.tsx]
---

# Connect an AI app: a tile an app, each opening its own window

**Changed.** The owner (2026-12-05), of `/access/keys?ai=gemini#keys-ai`: the card only showed
how to connect directly; he wanted the apps' logos to pick from, each giving every option and
the information to connect; the big "Copy and open Gemini" button looked ugly; and the page
changed size whenever another app was picked.

| | Before | Now |
|---|---|---|
| Picking an app | a chip row; the card's steps swapped in place, a page load each, so the page grew and shrank | a tile an app (logo, name, where it works); each opens its own window over the page, so nothing moves |
| The steps | three steps, the first a large primary "Copy and open" button | copy the address; where in the app to paste it (Settings › … as a trail); the app's own brand button, which still copies the address and opens the app in a new tab; press Allow |
| Cursor, VS Code | the install link as step one | "Add it in one press" with the app's brand button |
| A key instead | not offered | "Make a key for <app>": Make a key opens with that app picked (`/access/keys/new?app=`) |
| Which apps are in use | not shown | a tile says "N connected" for the app's working keys and sign-ins |

A window opens from a link too: `/access/keys?open=connect-gemini` (frame.js `?open=`).
`BrandButton` gained `newTab` and `copy`. No stylesheet change: Tailwind classes only.

**Verified.** `pnpm verify` green; looked at 390 and 1440 px, light and dark (local portal).
Phone tests P1363, P1365, P1371 reworded; P1524-P1525 added.

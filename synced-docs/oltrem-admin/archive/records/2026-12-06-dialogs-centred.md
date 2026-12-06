---
title: "Every pop-up a card in the middle of the screen, growing in and out"
status: record
owner: vendor
last_verified: 2026-12-06
sources: [the commit of this record]
---

# Every pop-up a card in the middle of the screen, growing in and out

**Changed.** Every dialog and confirm (the one shared `Dialog`, so every page at once) is now a
card in the middle of the screen on a phone too, 16 px from its edges, with rounded corners all
round. It opens by growing from 96% and rising 10 px while it fades in (240 ms), and closes the
same way back; the page behind is a little darker. The foot no longer leaves room for a phone's
home bar, which only a side panel touches. Side panels (filters, a record beside its list, the
notifications, the phone's menu) still slide in from their edge. No new script: the browser's own
modal keeps focus inside, Escape and a tap outside close it, and reduced motion turns it off.
**Why.** The owner, 2026-12-06: "EACH AND EVERY POPUP ... not at bottom but as a popup on middle
of page", "transitioned, animated ... lightweight, fast, smooth".
**Before → after.** A sheet from the bottom of a phone that faded in → a centred card that grows
in and out, at every size; no blur behind it, since a blur costs a phone every frame.
**Checked.** `pnpm verify`; a theme test that pins the centred card, its entry and exit and the
drawers' slide; a confirm, a form dialog and a side panel rendered headless at 390 and 1280 px,
light and dark, measured centred, and half-faded 60 ms into closing. Not checked: a real iPhone
or Android with its keyboard open; phone tests P854-P856.

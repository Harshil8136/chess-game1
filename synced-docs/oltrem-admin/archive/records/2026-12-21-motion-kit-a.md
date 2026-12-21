---
title: "Motion kit, part A (round 23): To Sent, toast stack with animated Undo, delete collapse, checkmark, odometer, button press"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [round 23 v2 spec MOTION-KIT.md, branch r17v2-home]
---

# Motion kit, part A

**Changed.** Two lazy files linked in every page's head by `page-head.ts`: `/ui/motion.css` (sheet `motion`,
prefix `ui-m`, rules in theme.css) and `/ui/motion.js` (`src/client/motion.js`, `window.oltremMotion`).
Nothing moves at rest; every motion is under `prefers-reduced-motion: no-preference`, one easing
`cubic-bezier(.32,.72,0,1)`, named properties, interruptible transitions. The ring of Undo is the one
`linear` clock.

- **To Sent**: `.ui-m-send` with `SentLabel` (core-ui); on Test now (connections).
- **Toast stack**: `.ui-m-stack` on `.ui-toasts` when more than one: 0.94 and 0.88, three shown, spread on
  hover or tap, swipe away. **Animated Undo**: `toast(text, {onUndo, onEnd})`, ring and "Restored".
- **Delete collapse**: `collapse(row, o)` or `data-m-collapse` on a form; `ConfirmDialog collapse="li"`
  (alert Delete): the post waits 6 s for Undo and is sent on `pagehide`.
- **Tick** `.ui-m-tick`, **odometer** `data-m-roll`, **press** 0.97 (80 in, 160 out).
- **Dark wipe**: frame.js already grows the circle from the pressed toggle; its easing and 0.5 s now
  follow the kit.

**Not built.** Tab indicator for button-based segments (the `ui-mark` covers `.ui-tabs`, `.ui-seg a`,
the side rows; each button segment needs its own markup). `data-m-roll` is wired to no page yet (no
polled value found); other To Sent buttons (Invite, Compose's Send) follow. The one-time sweep on restore.
**Sheets.** motion.js 7.2 KiB (budget 8), motion.css 2.7 KiB (3); app.js and app.css unchanged. P3005-P3008.

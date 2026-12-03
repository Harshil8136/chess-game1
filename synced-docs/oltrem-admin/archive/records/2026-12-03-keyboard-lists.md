---
title: "Lists by the keyboard, and exact times on hover"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/screens/src/client/frame.js, packages/screens/src/layout.tsx, packages/screens/src/users.tsx, packages/core-ui/src/theme.css]
---

# Lists by the keyboard, and exact times on hover

**Changed.** On every page, the frame script answers the keys a developer console answers: `J`
and `K` mark the next or previous row of the list on screen (the table on a computer, the cards on
a phone), `Enter` opens the marked row's first link, `X` ticks its box for the bulk bar, and `?`
opens a sheet of every key (`KEYS`, `dialog#portal-keys`, in the frame). The marked row takes the
grey band and a line in the primary colour. Every `time[datetime]` shows its exact date and time
in the reader's own zone as a tooltip, or in place of its words on a tap outside a link; the
sign-in times on Users ("5 min ago") are now such a `<time>`. Phone tests P1301 and P1302; P1152,
superseded by P1154, removed.

**Why.** The owner, 2 December: "other modern architectural approaches, design and other
features", after asking for Vercel's look; keyboard-first lists and exact times are what Linear,
Vercel and Stripe's dashboards share.

**Before → after.** Lists were mouse and touch only, `Ctrl K` the one key; a time in words had no
way to read the exact moment → five keys on every list with a sheet that names them, and the
exact time one hover or tap away.

**Checked.** screens (274) tests, two new frame-script tests (the keys, the time) and the sheet in
the frame; never while typing, with a modifier, over a pop-up, or Enter on a focused link;
`pnpm verify`.

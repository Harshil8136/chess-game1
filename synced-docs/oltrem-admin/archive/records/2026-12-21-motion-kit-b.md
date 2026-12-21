---
title: "Motion kit, part B (round 23): segments glide, odometer on live figures, icon morphs, magnet, spotlight, expanding filter"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [round 23 v2 spec MOTION-KIT.md Part 3, branch r17v2-home]
---

# Motion kit, part B

**Changed.** The two lazy files of part A grew; nothing at rest moves (the tests read the sheet), one
easing, all under `no-preference`, mouse effects also under `hover` and `pointer: fine`.

- **Segments glide**: `.ui-swb-seg` (Connected jobs), `.ui-s2-seg` (Settings jump bar), `.ui-jx-seg`
  (People state), `.ui-amap-opts` (access map levels). One `.ui-m-mark` behind the words, copied from the
  chosen item's look, slides by transform for 250 ms; interruptible. Works in place and across a soft swap.
- **Odometer**: frame.js `glideFigures` now calls `roll` (it was a 400 ms count tween, now smaller);
  Jobs' figures are its first user; `data-m-roll` is wired to no other page yet. Counting up on arrival is unchanged.
- **Icons**: plus to cross by CSS rotate on `[aria-expanded]` or open `details` (same strokes);
  Copy to check on `data-copied` as a 120 ms rotate and fade.
- **Magnet** `data-m-magnet`: Connect a service, Use this set. **Spotlight** `data-m-spot`: Browse cards,
  palette cards on /look. **Expanding filter**: clip-path reveal on a phone's 44 px filter.

**Not built.** Play/pause on Jobs (the state flips by a page post, no element stays); Send (its form is
in another repository); spotlight on Features add-ons (they are list rows); slide direction (`data-dir`
was removed by the owner on 2026-12-07); expanding cards (View Transition: out of budget).
**Sheets.** motion.js and motion.css budgets raised to 12 and 4 KiB (the two new files only); app.js and
app.css do not grow. P3009-P3014.

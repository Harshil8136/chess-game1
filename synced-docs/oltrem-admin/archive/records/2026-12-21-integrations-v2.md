---
title: "Integrations v2 (round 23): Connected as a live map with the portal's logo, cards by job, plain Connect steps"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [round 23 v2 spec INTEGRATIONS-V2.md, branch r17v2-home]
---

# Integrations v2

**Changed.** Connected (`/providers`) is a hero card with an SVG map: the portal's own mark (the
sidebar's: picture, brand CDN or initials) in a padded surface disc at the hub, one node per service,
spokes that start at the disc's edge (r+4) and flow outward, the hub ring and border in the primary
colour, a failed check in the attention colour; its aria-label says how many and which failed. Beside
it "N connected" and the figures the instances really say (keys sealed, checks failing, keys over 90
days, last check). A job segment (`?job=`, counts, dims the other nodes), a dashed "Filter services"
(the frame's `data-filter`), + to Browse, cards grouped by job with a thin header, a role chip that
never shrinks and a failed card tinted; "Not set up yet" chips only for jobs whose part is on. The
rail: Needs you, Keys (by age), Recent. Browse: the find row is gone, "Filter N services" leads the chip
row (an icon on a phone), cards tilt on a computer only. Connect: no "Name on this portal" (the
service's own name is the default, in `connectKey`), steps Create a key, Paste the key, Connect, a Paste
button and a show/hide eye (a checkbox, no script). One service: Test now, Replace key and a 40 px
"..." on one row; "..." holds Make it the main route, Pause sending and Disconnect (the confirm dialog).

**Code.** `connected-board.tsx`, `connections-map.tsx`, `key-box.tsx`; `connections-board.tsx` keeps
Browse and the shared parts. No new route. **Not built.** Emails sent today, AI today, files stored and
the use meter (the list does not read them); the 24 h bars; "/" on the filter (the frame's search owns
it); Choose models, the monthly limit and Test again (no setting or route fits); Rename (no route).
**Sheets.** `/ui/sw.css` 10 KiB; app.js at 135.0 KiB, app.css unchanged. P2999-P3004.

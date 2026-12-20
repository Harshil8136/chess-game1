---
title: "Automations as flows of steps: the builder (round 15, push B)"
status: record
owner: vendor
last_verified: 2026-12-20
sources: [round 15 build brief, push B]
---

# Automations as flows of steps: the builder (round 15, push B)

**Changed.** An automation's page is the builder: tabs Builder, Runs and Settings, a state pill
(Draft, Live, Live · draft open, Paused, Off) with a warning band when paused or off. The map
(`/ui/flow.js`, fetched only on that page) adds, moves, copies and undoes steps, saves the draft
by itself, runs a practice that sends nothing and publishes with a checklist and earlier
versions to restore. A step's failure can try again, skip, stop or run other steps (an error
path, framed on the map). Without the script the page lists the steps. New: Start blank.
**Why.** The owner's picks in the round 15 picker.
**Before → after.** One form per automation → a map of up to 60 steps; the old form's fields
are under Settings.
**Checked.** `pnpm verify` (summary in the commit), the model tests (layout, undo, ids, error
paths, values on a path), local captures at phone and computer sizes, light and dark, read by two
reviewers (fixed: dark colours when the phone picks dark, the map opening too small, the name
shown twice); not checked: phone tests P2460 to P2467.

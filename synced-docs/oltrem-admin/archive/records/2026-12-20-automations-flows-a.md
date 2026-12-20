---
title: "Automations as flows of steps: engine and storage (round 15, push A)"
status: record
owner: vendor
last_verified: 2026-12-20
sources: [round 15 build brief, push A]
---

# Automations as flows of steps: engine and storage (round 15, push A)

**Changed.** An automation is now a draft and published versions of a flow of steps (if, paths,
loops, waits, wait for an audited action, per-step failure handling), run in the tick when it has
no wait and in the one Workflow otherwise; practice runs send nothing; five failures in a row switch
it off. Migration `0192`; four capabilities split from `automations.manage` (each joins it).
**Why.** The owner's picks in the round 15 automation builder picker; the browser builder follows
in push B.
**Before → after.** One trigger, one action → one trigger, up to 60 steps; automations made before
keep version 0 and run their one action unchanged.
**Checked.** `pnpm verify` (summary in the commit); not checked: a live Workflow run (tests use
stand-ins for the binding), phone tests (no page changed in this push).

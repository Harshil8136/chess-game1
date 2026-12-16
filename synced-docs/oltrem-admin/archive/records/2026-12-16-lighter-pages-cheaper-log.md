---
title: "Lighter shared files, a cheaper audit log, quieter jobs: redesign phase 6"
status: record
owner: vendor
last_verified: 2026-12-16
sources: [redesign phase 6 commits]
---

# Lighter shared files, a cheaper audit log, quieter jobs: redesign phase 6

**Changed.** The Files page script and three page-only stylesheets load only where used; audit
rows carry a `kind` (indexed, migration 0182) so the "what changed" feed reads only changes;
successful key and AI reads are a per-minute count in `oltrem_audit_reads`, not a row each; a
health run reads only the checks it runs; an idle cron tick reads no D1. **Why.** The owner's
D1 plan phase 2, and his yes of 15 Dec to win back the browser budget in this phase.

**Before → after.** app.js 150 → 129 KiB, app.css 281 → 252 KiB; a key or AI read 7 rows
written → 1; idle tick 1 read → 0.

**Checked.** `pnpm verify` before the push. Not checked: a live portal. Waiting on the owner:
dropping three audit indexes and AUTOINCREMENT (removals).

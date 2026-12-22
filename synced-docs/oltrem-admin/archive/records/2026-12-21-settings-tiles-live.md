---
title: "Visual run 4: the Settings tiles say the portal's real state"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [round 22 design, SETTINGS-BUILD section 1]
---

# Settings tiles say the real state (visual run 4)

The design (round 22) gives each area tile a live line. Features and Look had one; now:

- Health and safety: checks needing a look (the Status page's own count) and the newest backup
  copy's age, from the `backup.fresh` check.
- System: jobs from the `jobs.runs` check, the last release from `github.deploy`.
- Apps and connections: services connected, and the one failing (key refused, not answering).

Checks come from their KV copy (no database read); connections cost one query, and
`/settings/home` stays within All settings' count. A check not run for 30 minutes is not quoted.

Left out:

- People and access keeps its description: people and roles are two more reads, over the budget.
- Billing's inherited value and part groups were already there.
- Appearance and Menu layout are not parts, so Features has no row to lock.

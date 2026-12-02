---
title: "Audit log: people by their initials, the day in view on a phone"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/screens/src/audit-log.tsx, packages/core-ui/src/theme.css]
---

# Audit log: people by their initials, the day in view on a phone

**Changed.** Phase 9 of the Audit log, the look. A person's row starts with their initials in
the round `Avatar` the rest of the portal uses for people, in place of one generic person icon;
an API key, an outside caller, a shared link and the portal keep their icons. On a phone the
day's name stays under the top bar while its rows scroll by; from 1024 px the section's tabs
hold that place, so it does not stick there. The coloured edge on refused and failed rows was
already in place; no other edge was added (the design rules forbid a coloured bar per row).

**Why.** The owner picked "Timeline, sensitive, look" on 2 December: who did it should read at a
glance, and a long day should not lose its date.

**Checked.** A screens test (initials for a person, icons for a key and the portal); `pnpm
verify`. Not looked at in a browser here: the local portal has no company to fill the log; phone
test P1292.

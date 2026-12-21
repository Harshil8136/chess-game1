---
title: "Releases every 6 hours, and Release now, instead of a build on every push"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [modules/github/src/github.ts, packages/cli/src/fleet.ts, packages/screens/src/screens.tsx]
---

# Releases every 6 hours, and Release now, instead of a build on every push

**Changed.** A push to the kit starts no build. The test portal's job `github.release` calls the
fleet's deploy hook every 6 hours; Release now on its Deployments page (Vendor only) calls it at
once and that run releases every client, in waves. `[release now]` in a commit does nothing now.
**Why.** Cloudflare's free build minutes ran short with a build on every push and many threads
pushing all day (the owner's ask).

**Before → after.**

| | Before | After |
|---|---|---|
| What starts a build | every push to `main` | the test portal, every 6 hours; Release now |
| Builds a day | one per push (often 15 to 30) | at most 4, plus each Release now |
| Every client now | `[release now]` in the commit | Release now on Deployments |
| Clients | once a day | once a day (unchanged) |

```mermaid
flowchart LR
  P[Push to main] -. no build .-> N[Nothing happens]
  C[Test portal, every 6 h] --> H[Deploy hook] --> F[Fleet run]
  R[Release now] --> M[fleet_release_asked] --> H
  F --> T[Test portal] --> K[Clients due, or all after Release now]
```

The watch path of the fleet's build names a file no push changes (`.no-push-builds`); a push of 20
or more commits still builds. Details: [the fleet](../../docs/reference/fleet.md).

**Checked.** `pnpm verify` (summary in the commit); github and fleet tests; phone tests
P2640-P2644. The watch path itself is a Cloudflare setting, set once outside the repository.

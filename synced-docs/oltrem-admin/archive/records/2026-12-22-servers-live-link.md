---
title: "Servers: the Go agent 2.0 and its live link"
status: record
owner: vendor
last_verified: 2026-12-22
sources: [modules/server, modules/server/agent, the owner's three picks of 2026-12-21]
---

# Servers: the Go agent 2.0 and its live link

**Changed.** A Go agent (2.0.0, standard library only, one file per chip) replaces the sh agent on
Intel/AMD and ARM servers; other chips keep 1.x in basic mode. It makes an Ed25519 key on the
server, joins with the public half only, and keeps one WebSocket open to a new Durable Object
(`SERVER_LINK`, class `ServerLink`, hibernating). The open is signed (host, time, one-use number;
5 minutes; replays refused). Tasks reach it at once; it updates itself from the brand CDN only to
the version and hash the kit pins (`src/release.ts`), keeping the old file to roll back.
Migration 0203 adds `server_hosts.pubkey`. Batch-1 review faults fixed: a check-in racing a removal
no longer brings the server back, and removal ages from its own time.

**Why.** The owner's picks: Go agent, a second Durable Object for a live link (approved
2026-12-21), power tools only switchable at the server. A check-in a minute was one D1 write a
server a minute (about 69 servers a portal).

**Before → after.** HTTPS every 15 to 60 s, a bearer token → one signed link; stats each 60 s in
memory, one history row per 15 minutes; tasks in under a second.

```mermaid
flowchart LR
  A[Agent 2.0] -- signed open --> W[Portal Worker]
  W -- checks key, time, nonce --> D[ServerLink object]
  D -- tasks, welcome --> A
  A -- hello, stats, results --> D
  D -- rollups, state --> DB[(D1)]
```

**Checked.** Go vet and tests (WebSocket client, signature, proxy, red-line parity with agent.ts);
`scripts/server-agent.test.mjs` rebuilds the pinned files and compares hashes; server tests 61;
an end-to-end run against `pnpm dev` (join, link, tasks, removal, leave, bad and replayed opens).
Not proven: systemd modes on a real server, updates and rollback live. Phone tests P3132-P3134.

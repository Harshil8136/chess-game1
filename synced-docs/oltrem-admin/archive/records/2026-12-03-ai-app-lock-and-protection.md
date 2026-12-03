---
title: "Keys locked to their AI app; Cloudflare protection in one press (2026-12-03)"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [modules/iam/src/keys.ts; packages/core-http/src/mcp.ts; packages/core-http/src/app.ts; modules/connect/src/protect.ts]
---

# Keys locked to their AI app; Cloudflare protection in one press

**Changed.** An API key now learns, on its first use, which AI app called it: the app names
itself at the AI door (MCP `clientInfo`), so nothing is a fixed list. Another known app on the
same key, or a door app's key called directly, pauses the key at once and puts it under Needs you.
An unknown app name or a new TLS print only marks the row unusual (networks are not used: a laptop
changes Wi-Fi). The audit row adds the app, the model the AI said it is (never trusted for a
block), and the connection: Cloudflare's data centre, TLS version, a short TLS print and, on plans
that have it, the bot score. AI apps never read these fields back through `what_changed`.

The Website board gains **Protection** for a Cloudflare app: each setting of the domain beside the
free plan's advice, Turn on for the apps' manager, and Cloudflare's Security Center scan. Bot Fight
Mode, Block AI crawlers and the browser check are never offered on the portal's own domain, since
Cloudflare allows no exceptions and AI apps could not reach the portal. SSL mode is only shown.
**Why.** The owner's ask of 3 December ("auto-detect, auto block", "Cloudflare tools ... auto sync
it and configure it") and his card pick "Yes, one press to apply".

```mermaid
flowchart LR
  A[AI app] --> D[AI door: clientInfo] --> K{Key's app}
  K -- first use --> L[Learn it]
  K -- same --> OK[Call runs]
  K -- other known app --> P[Pause key, Needs you]
  K -- unknown name or new print --> U[Runs, row unusual]
```

**Impact.** iam (migration `0112`, column `seen`), core-http (`mcpClientOf`, connection facts),
core-module, screens (audit facts), connect and analytics (Protection list, one route), relay
(Cloudflare asks for zone, bot and firewall change scopes, which may be unticked). No table,
secret, binding or dependency.

**Checked.** iam, core-http, connect, analytics and relay tests; `pnpm verify`.

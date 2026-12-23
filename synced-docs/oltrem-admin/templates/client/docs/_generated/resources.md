---
title: "Resources"
status: generated
source: `oltrem.manifest.json` and `wrangler.jsonc`
---

# Resources

> Written by `oltrem docs` from the files named above; never edited by hand. `oltrem docs --check` in verify refuses a stale copy.

One of each resource (R-09): every binding, queue, class, cron, var and secret the Worker may
have is listed in `oltrem.manifest.json`; `oltrem manifest check` refuses anything else.

| Binding | Kind |
|---|---|
| `AI` | ai |
| `AI_DB` | d1 |
| `CACHE` | kv |
| `DB` | d1 |
| `EVENTS` | queue |
| `FILES` | r2 |
| `JOBS` | workflow |
| `LIMITS` | ratelimit |
| `LIMIT_120` | ratelimit |
| `LIMIT_15` | ratelimit |
| `LIMIT_6` | ratelimit |
| `LIMIT_60` | ratelimit |
| `MAIL_DB` | d1 |
| `MAIL_PRESENCE` | durable_object |
| `METRICS` | analytics_engine |
| `SERVER_LINK` | durable_object |

| What | Names |
|---|---|
| Queues | `oltrem-client-events`, `oltrem-client-events-dlq` |
| Durable Object classes | `MailPresence`, `ServerLink` |
| Crons | `*/2 * * * *` |
| Vars | `CLIENT_ID`, `ENVIRONMENT`, `PUBLIC_HOST` |
| Secrets (by name) | `ACCESS_AUD`, `KEK`, `KIT_OPS_TOKEN` |

| Exception | Reason | Approved |
|---|---|---|
| `d1` | Owner's round 16 AI build: AI's own database (AI_DB) | 2026-12-20 |
| `d1` | Owner's overnight ask of 2026-12-21: email in its own database (MAIL_DB) | 2026-12-21 |
| `ratelimit` | Owner's round 14 API keys build: any per-minute value | 2026-12-19 |
| `ratelimit` | Owner's round 14 API keys build: any per-minute value | 2026-12-19 |
| `ratelimit` | Owner's round 14 API keys build: any per-minute value | 2026-12-19 |
| `ratelimit` | Owner's round 14 API keys build: any per-minute value | 2026-12-19 |

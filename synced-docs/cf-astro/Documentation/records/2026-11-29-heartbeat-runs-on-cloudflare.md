{% raw %}
---
title: 'The booking and consent heartbeat no longer depends on the server'
status: historical
audience: [owner, non-technical, technical, ai, operator]
last_verified: 2026-11-29
verified_against: [code, infra]
owner: harshil
related_code: [src/lib/heartbeat.ts, src/pages/api/health.ts]
related_docs: [../CONSENT-RECORD-SYSTEM.md, ../WHERE-THE-DATA-LIVES.md, ../../SECURITY.md]
tags: [record, heartbeat, consent, bookings, cron]
---

# The booking and consent heartbeat no longer depends on the server

> **In one minute (for everyone)**
>
> - **What changed:** the website's hourly self-check on consents and bookings is now started by
>   the admin portal's own Cloudflare schedule. The server job and the GitHub workflow that could
>   start it are gone.
> - **Why:** the owner asked for no scheduled job to depend on the server (2026-11-29).
> - **What you will notice:** nothing on the website. In the portal, Scheduled jobs → Booking and
>   consent check runs every hour.
> - **What it costs or saves:** nothing new; one secret copy and one GitHub workflow fewer.

|                       |                                                                                                                       |
| --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Date**              | 2026-11-29                                                                                                            |
| **Asked for by**      | Harshil: "can we remove that dependency and make it full cloudflare native internally just like all other cron jobs?" |
| **Done by**           | Claude (AI agent), project thread "Move VPS-dependent cron to Cloudflare"                                             |
| **Commits**           | cf-astro, cf-admin and cf-vps, one each, the same day                                                                 |
| **Risk**              | Low: the website's check itself is unchanged; only who starts it changed                                              |
| **Can it be undone?** | Yes (§8)                                                                                                              |

## 1. What happened, for non-technical staff

Every hour something asks the website to prove it can still save a cookie consent and that no
booking is stuck. That used to be the hotel's server, with the admin portal standing by. Now the
portal asks every hour itself, inside Cloudflare like its other scheduled jobs, so the check works
even when the server is down. An old GitHub copy, which Cloudflare's bot protection had blocked
since October, is removed. The check, its rules and its results are the same.

## 2. Impact on each service

| Service                   | Before                                                           | After                                          | Does anyone need to act? |
| ------------------------- | ---------------------------------------------------------------- | ---------------------------------------------- | ------------------------ |
| Public website (cf-astro) | Runners `vps`, `cf-admin`, `github`, `manual`; a GitHub workflow | Runners `cf-admin`, `manual`; workflow removed | No                       |
| Admin portal (cf-admin)   | Fallback runner                                                  | The one runner, hourly                         | No                       |
| Server dashboard (cf-vps) | Ran the check hourly                                             | Job removed                                    | One server step (cf-vps) |

The full record is cf-admin's `documentation/records/reports/2026-11-29-heartbeat-runs-on-cloudflare.md`.

## 3. How it worked before

```mermaid
flowchart LR
    V["Server job, hourly"] -->|"internet + HEALTH_CHECK_SECRET"| H["?probe=heartbeat"]
    G["GitHub workflow, by hand"] -.->|"blocked by challenge"| H
    P["Portal tick"] -->|"only if 70 min stale"| H
    H --> R["heartbeat-last-run"]
```

Three possible runners; the server did the work, the portal stepped in when the server missed, and
the GitHub workflow could no longer reach the site.

## 4. How it works now

```mermaid
flowchart LR
    P["Portal Cloudflare Cron, hourly"] -->|"ASTRO_SERVICE binding"| H["?probe=heartbeat"]
    M["Someone by hand"] -.->|"HEALTH_CHECK_SECRET"| H
    H --> R["heartbeat-last-run"]
```

One scheduled runner, inside Cloudflare. A run by hand still works and is recorded as `manual`.

## 5. Technical detail (for engineers)

- `src/lib/heartbeat.ts`: `HEARTBEAT_RUNNERS` is `cf-admin`, `manual`; a `runner=vps` or
  `runner=github` is now recorded as `manual`.
- Deleted `.github/workflows/consent-heartbeat.yml` and `test/heartbeat-workflow.test.ts`.
- Comments in both replay routes and `wrangler.toml`; `SECURITY.md` (§ heartbeat, secrets table),
  `CONSENT-RECORD-SYSTEM.md`, `WHERE-THE-DATA-LIVES.md`, `db/README.md`.
- No route, secret, binding or table changed. `HEALTH_CHECK_SECRET` stays for runs by hand.
- The portal-watch line still works, but the portal's scheduler now runs the heartbeat, so it
  catches the checks job stopping on its own, not the whole scheduler stopping.

## 6. How it was verified

| Check       | Command or method                             | Result                                  |
| ----------- | --------------------------------------------- | --------------------------------------- |
| Last runner | Cloudflare D1 connector, `heartbeat-last-run` | `vps`, 2026-11-29 06:07 UTC, verdict ok |
| Full gate   | `npm run verify`                              | exit 0 (quoted in the commit message)   |

Not checked: the first hourly run by the portal in production.

## 7. What is left

Nothing here. The server step is cf-vps's; the weaker outside watch of the portal's scheduler is
tracked in cf-admin's maintenance list (CR-8).

## 8. Rolling back

Revert the commit: the runner list and the workflow come back unchanged.

## Phone test steps

1. In the portal, open Scheduled jobs → Booking and consent check → Run now: the log says
   "Heartbeat verdict ok".
2. Open System health: Booking and consent heartbeat says "by the portal".

{% endraw %}

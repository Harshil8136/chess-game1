{% raw %}
---
title: 'Documentation Index & Map'
status: active
audience: [non-technical, ai, technical]
last_verified: 2026-10-17
verified_against: [code]
owner: harshil
related_docs: [../RULES.md]
tags: [meta, index]
---

# cf-astro Documentation

> **TL;DR:** This is the map of all project documentation for the `cf-astro` edge application.

## Start here

- **Operating rules & policy** → root `RULES.md`
- **AI start point** → root `main.md`, the contract every agent follows (Claude Code loads it through `CLAUDE.md`)
- **Big changes** → a dated record in [`records/`](records/), from [`_templates/change-record.md`](_templates/change-record.md)

## Architecture & Systems

| Doc                                                                                                                  | Purpose                                                                                                                   | Audience                     | Status     |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------- | ---------- |
| [`SYSTEM-ARCHITECTURE.md`](SYSTEM-ARCHITECTURE.md)                                                                   | Lean Edge stack, request lifecycle, module pattern, CPU budget                                                            | ai, technical                | active     |
| [`adr/0001-fail-open-rate-limiting.md`](adr/0001-fail-open-rate-limiting.md)                                         | ADR-0001 — rate limiting fails open (AGENTS.md invariant #3)                                                              | ai, technical                | active     |
| [`adr/0002-no-captcha-on-booking.md`](adr/0002-no-captcha-on-booking.md)                                             | ADR-0002 — no Turnstile/CAPTCHA on booking and contact (invariant #1)                                                     | ai, technical                | active     |
| [`adr/0003-audit-first-dead-letter.md`](adr/0003-audit-first-dead-letter.md)                                         | ADR-0003 — audit-first D1 dead-letter for booking/consent attempts (invariant #2)                                         | ai, technical                | active     |
| [`adr/0004-visibility-beyond-aguascalientes.md`](adr/0004-visibility-beyond-aguascalientes.md)                       | ADR-0004 — visibility beyond Aguascalientes without doorway pages (accepted)                                              | non-technical, ai, technical | active     |
| [`assessments/2026-08-codebase-assessment-and-progress.md`](assessments/2026-08-codebase-assessment-and-progress.md) | Codebase assessment, invariants ledger, and progress tracking, as of 2026-08-29 (the living backlog is `TODO-BACKLOG.md`) | ai, technical, operator      | historical |
| [`2026-06-18-system-review-and-iso5055-benchmark.md`](2026-06-18-system-review-and-iso5055-benchmark.md)             | Multi-level system architecture, edge platform health, and ISO-5055 benchmark, as of 2026-06-18                           | ai, technical                | historical |
| [`SYNC-SYSTEM-REVIEW.md`](SYNC-SYSTEM-REVIEW.md)                                                                     | Sync-system architecture review + durability roadmap                                                                      | ai, technical                | active     |
| [`FRONTEND-AND-SEO.md`](FRONTEND-AND-SEO.md)                                                                         | UI architecture, Glassmorphism, Astro configurations                                                                      | ai, technical                | active     |
| [`ARCHIVE-RULES-HISTORY.md`](ARCHIVE-RULES-HISTORY.md)                                                               | Frozen pre-2026-07-pruning snapshot of `RULES.md` — several statements now disproven, kept for history only               | ai, technical                | historical |

## Security & Compliance

| Doc                                                                                      | Purpose                                                                                                                                   | Audience                | Status     |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ---------- |
| [`COMPLIANCE-SECURITY-AND-HISTORY.md`](COMPLIANCE-SECURITY-AND-HISTORY.md)               | Privacy dashboard, consent records, GDPR/LFPDPPP and legacy security history                                                              | ai, technical, operator | active     |
| [`19-SECURITY-COMPLIANCE-REVIEW-2026-05.md`](19-SECURITY-COMPLIANCE-REVIEW-2026-05.md)   | Security review + remediation, scored (A− 91/100)                                                                                         | technical, operator     | historical |
| [`20-SECURITY-REVIEW-REMEDIATION-2026-06.md`](20-SECURITY-REVIEW-REMEDIATION-2026-06.md) | Security fix pass of June 2026                                                                                                            | technical               | historical |
| [`23-CODEBASE-REVIEW-AND-RATINGS-2026-07.md`](23-CODEBASE-REVIEW-AND-RATINGS-2026-07.md) | Full-repo deep codebase review, fix plan, and multi-benchmark ratings (as-found 5.5/10 → wave 2 8.3/10)                                   | technical, operator     | historical |
| [`CONSENT-ENGINEERING-RECORD-2026-08.md`](CONSENT-ENGINEERING-RECORD-2026-08.md)         | Full engineering record of the 2026-08-07 consent outage: what broke, why nobody was told, and the durable-write system built in response | ai, technical           | active     |
| [`CONSENT-RECORD-SYSTEM.md`](CONSENT-RECORD-SYSTEM.md)                                   | Operational runbook for the consent recording system — read when consent writes are on fire                                               | ai, technical, operator | active     |
| [`WHERE-THE-DATA-LIVES.md`](WHERE-THE-DATA-LIVES.md)                                     | Which store holds which consent/data record (Supabase vs D1) — read before declaring data is missing                                      | ai, technical, operator | active     |
| [`DB-HARDENING-APPLIED-VIA-SUPABASE-MCP.md`](DB-HARDENING-APPLIED-VIA-SUPABASE-MCP.md)   | Historical record of DB hardening (FKs, constraints, indexes) applied directly via Supabase MCP, outside the Drizzle migration chain      | technical               | historical |
| [`ARCO-DSR-RUNBOOK.md`](ARCO-DSR-RUNBOOK.md)                                             | Step-by-step runbook for handling ARCO/data-subject-request submissions within the LFPDPPP 20-business-day deadline                       | technical, operator     | active     |

## Operations & Infrastructure

| Doc                                                                                                              | Purpose                                                                                                                                                                                        | Audience                | Status     |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ---------- |
| [`OPERATIONS.md`](OPERATIONS.md)                                                                                 | Cloudflare resource inventory (D1, R2, KV, queues) and the wrangler commands that verify it — IDs are redacted there; `wrangler.toml` holds the live values                                    | ai, technical, operator | active     |
| [`SEO-OPERATIONS.md`](SEO-OPERATIONS.md)                                                                         | Dashboard-level SEO/GEO runbook and IndexNow configs                                                                                                                                           | ai, operator            | active     |
| [`2026-08-30-BLOG-RENDERING-AND-INDEXABILITY.md`](2026-08-30-BLOG-RENDERING-AND-INDEXABILITY.md)                 | Dated record (2026-08-30, updated 2026-10-04) of public blog rendering, indexability and security: the tag-page regression, missing CSP on SSR routes, the AIO block, sitemap/feed correctness | ai, technical, operator | historical |
| [`BACKLINKS-PLAYBOOK.md`](BACKLINKS-PLAYBOOK.md)                                                                 | Owner-facing off-page SEO playbook — backlink/citation targets, KPIs, and canonical NAP block                                                                                                  | non-technical, operator | active     |
| [`INCIDENT-2026-04-18-EMAIL-OUTAGE.md`](INCIDENT-2026-04-18-EMAIL-OUTAGE.md)                                     | Outage post-mortem and resolution for async emails                                                                                                                                             | technical               | historical |
| [`INCIDENT-2026-08-07-CONSENT-OUTAGE.md`](INCIDENT-2026-08-07-CONSENT-OUTAGE.md)                                 | Outage post-mortem: consent records silently discarded for ~7h45m due to an unapplied schema migration                                                                                         | technical               | historical |
| [`INCIDENT-2026-10-02-REDIS-KEYS-WITHOUT-EXPIRY.md`](INCIDENT-2026-10-02-REDIS-KEYS-WITHOUT-EXPIRY.md)           | Post-mortem: rate-limit analytics kept 179 visitors' IPs in Redis keys with no expiry (up to 56 days); analytics off, Upstash timeouts now use the KV fallback, keys cleaned                   | technical               | historical |
| [`INCIDENT-2026-09-02-BOOKING-REPLAY-AUTH.md`](INCIDENT-2026-09-02-BOOKING-REPLAY-AUTH.md)                       | Outage post-mortem: cf-admin's outbox-drain poke got HTTP 401 from `/api/booking/replay/` for three days — a secret-selection short-circuit, and the fix stuck behind a lockfile-broken CI     | technical               | historical |
| [`TODO-BACKLOG.md`](TODO-BACKLOG.md)                                                                             | The living backlog: open items, owner steps and problems found, newest first                                                                                                                   | technical, operator     | active     |
| [`archive/2026-03-17-tailwind-build-crash-resolution.md`](archive/2026-03-17-tailwind-build-crash-resolution.md) | Plan from the Astro 5 + Tailwind v4 build crash (moved from `docs/plans/` 2026-09-15)                                                                                                          | technical               | historical |
| [`archive/2026-04-12-async-email-logging-design.md`](archive/2026-04-12-async-email-logging-design.md)           | Original async email + audit-logging design (moved from `docs/superpowers/` 2026-09-15; the consumer now sends via Brevo, not Resend)                                                          | technical               | historical |

## Business / Strategy

| Doc                                                                                                                        | Purpose                                                                  | Audience             | Status     |
| -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | -------------------- | ---------- |
| [`21-PLATFORM-STATUS-SUMMARY-2026-06.md`](21-PLATFORM-STATUS-SUMMARY-2026-06.md)                                           | Executive status, ratings, scale & cost                                  | non-technical, owner | historical |
| [`22-BUSINESS-VIABILITY-AND-COMPLIANCE-ASSESSMENT-2026-06.md`](22-BUSINESS-VIABILITY-AND-COMPLIANCE-ASSESSMENT-2026-06.md) | Viability of selling the platform, multi-jurisdiction compliance posture | non-technical, owner | historical |

## Records

Dated change records: one per big change since 2026-10-04 (`main.md` §4), written for staff and
engineers, with before-and-after flowcharts. A record is frozen once written.

| Record                                                                                                                           | What it holds                                                                                                                                                                                                                                                                                                                | Audience                                      | Status     |
| -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ---------- |
| [`records/2026-10-04-agent-contract-alignment.md`](records/2026-10-04-agent-contract-alignment.md)                               | `main.md` becomes the contract every agent follows; `CLAUDE.md` and the Antigravity rule load it; branch work ends; the Pages-era comments in `wrangler.toml` corrected; change records begin                                                                                                                                | non-technical, ai, technical, owner           | historical |
| [`records/2026-10-04-resource-usage.md`](records/2026-10-04-resource-usage.md)                                                   | The public website does less work for the same result: settings, page text and feeds reused; made-up blog URLs are 404s; logs and traces sampled; rate limits on Cloudflare's binding instead of Upstash; the heartbeat is one job and fails when it has no credentials (its two secrets are unset)                          | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-10-07-heartbeat-in-the-worker.md`](records/2026-10-07-heartbeat-in-the-worker.md)                                 | The hourly consent and booking heartbeat runs inside the website (`?probe=heartbeat`): any runner needs one secret, the Cloudflare token is no longer needed, and each run is recorded for the admin portal's fallback                                                                                                       | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-10-10-blog-seo-audit-fixes.md`](records/2026-10-10-blog-seo-audit-fixes.md)                                       | Blog SEO audit fixes: the sitemaps list only real tag pages and real translations, posts name the business as the home page does, and the publish purge finally matches Cloudflare's cache label                                                                                                                             | non-technical, ai, technical, owner           | historical |
| [`records/2026-10-10-blog-round-2-ai-json-and-cache.md`](records/2026-10-10-blog-round-2-ai-json-and-cache.md)                   | Blog round 2: leaked AI JSON is stripped from post bodies, the answers box is a light section, and the page cache does less work per page and per publish                                                                                                                                                                    | non-technical, ai, technical, owner           | historical |
| [`records/2026-10-10-sentry-delivery-and-blog-redirect-cache.md`](records/2026-10-10-sentry-delivery-and-blog-redirect-cache.md) | Sentry receives cf-astro again (server DSN in code, browser sampler fixed, warn/error logs) and a blog 301 is cached for an hour, not forever                                                                                                                                                                                | non-technical, ai, technical, owner           | historical |
| [`records/2026-10-15-website-permissions.md`](records/2026-10-15-website-permissions.md)                                         | Permissions review #40: forms accept posts only from the website's own hosts, cf-admin's secret works only through its service binding (booking replay unchanged), and every ARCO identity document served is recorded first                                                                                                 | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-10-17-alerts-grouped-and-watched.md`](records/2026-10-17-alerts-grouped-and-watched.md)                           | Website alerts: a repeat of an open problem is counted on its row with no second email, a problem snoozed on the portal's System health stays quiet, compliance records are never folded, and the hourly heartbeat fails when the portal's own checks stopped                                                                | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-10-18-ci-on-schedule.md`](records/2026-10-18-ci-on-schedule.md)                                                   | The `CI` and `security` workflows no longer run on every push to `main` (about 6.5 billed minutes a push); they run weekly, on pull requests and by hand, and `npm run verify` on the workstation stays the only gate before a deploy                                                                                        | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-10-25-actions-minutes.md`](records/2026-10-25-actions-minutes.md)                                                 | The `security` workflow's job stops after 5 minutes (a hung job could bill up to six hours); a test requires a time limit on every job and keeps the checks off push                                                                                                                                                         | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-10-30-blog-pages-remade.md`](records/2026-10-30-blog-pages-remade.md)                                             | The blog's pages remade: an article opens with its short answers and a list of its sections and ends with the real prices, Book, WhatsApp and share links; the list leads with the newest article, a sideways topics row and covers drawn from each title; the "Hotel Madagascar" byline is the hotel in the structured data | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-11-19-one-address-npm-12-workers-issues.md`](records/2026-11-19-one-address-npm-12-workers-issues.md)             | Security plan, batch 1: the site answers only on its domain (workers.dev and version URLs off), builds install with npm 12 with dependency install scripts off and a 7-day wait for new versions, and Workers Issues is on                                                                                                   | non-technical, ai, technical, owner, operator | historical |
| [`records/2026-11-29-heartbeat-runs-on-cloudflare.md`](records/2026-11-29-heartbeat-runs-on-cloudflare.md)                       | The hourly consent and booking heartbeat is started by cf-admin's own Cloudflare Cron, not the server; the GitHub workflow removed                                                                                                                                                                                           |
| [`records/2026-11-13-fewer-database-round-trips.md`](records/2026-11-13-fewer-database-round-trips.md)                           | Fewer waits on the database: blog pages ask their independent questions together and a translation in one query, the booking API reads its double-tap key while the audit row is filled in, the Brevo webhook appends an event in one UPDATE, and `email_audit_logs.resend_id` has an index                                  | non-technical, ai, technical, owner, operator | historical |

## Templates

| Template                                                     | Use it for                                            | Status |
| ------------------------------------------------------------ | ----------------------------------------------------- | ------ |
| [`_templates/change-record.md`](_templates/change-record.md) | The dated record every big change gets (`main.md` §4) | active |

## Root-level entry docs

| Doc                         | Purpose                                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------------------------- |
| `../RULES.md`               | Operational Rules Bible + policy contract                                                                |
| `../main.md`                | The contract for every AI agent: session start, the Golden Rules, what to read, which document to update |
| `../CLAUDE.md`              | Loads `main.md` in Claude Code                                                                           |
| `../AGENTS.md`              | The invariants (no CAPTCHA on booking, audit-first, fail-open rate limiting, least privilege)            |
| `../SECURITY.md`            | Every security layer, the rate limits, the secrets and the environment variable inventory (§13)          |
| `../README.md`              | What the site is, the stack, the project layout and how it deploys                                       |
| `../AI_CODE_MAINTENANCE.md` | The clean-up and pruning guide                                                                           |
| `../db/README.md`           | The two migration trees (D1 and Postgres), number ownership and the ledgers                              |

These root files are not on the public docs mirror (only `RULES.md` and `Documentation/` are),
so the links from this folder to them open only in the private repository.

`../seo-workspace/` holds the owner's SEO research notes (dated reports); it is not part of the
documentation set.

{% endraw %}

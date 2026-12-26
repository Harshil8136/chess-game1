---
title: "@oltrem/connect: website analytics"
status: living
owner: vendor
last_verified: 2026-12-24
sources: [modules/connect/src/web.ts, oneclick.ts, module.ts, types.ts, mcp.ts]
---

# @oltrem/connect: website analytics

> Part of [the @oltrem/connect README](../README.md).

## Website analytics

Each connection is a providers instance of kind `analytics` (`src/definitions/analytics.ts`): its
key sealed by the registry, its address built only from pinned fields.
`src/web.ts` reads each app into one `WebReport`: visitors, visits, page views, bounce share, average visit, the window
before, each day, top pages, sources, countries, devices, browsers, events and people on the site
now. A report may also hold events, goals, errors, stuck taps and recordings among its figures; entry
and exit pages, regions, cities, systems and campaigns among its lists; visits by
weekday and hour on the company's clock (`hours`, `zone`); kinds of source with their bounce and
visit length (`channels`); page speed per device at 3 visits in 4 (`speed`); pages where visitors
got stuck (`trouble`); right now (`now`); and the app's own page for each part (`links`). PostHog
adds five recordings, the five errors met most (`issues`), a `funnel`, its `notes` on the whole site and the days before (`previousDaily`).

**PostHog** is asked four HogQL questions, two at a time:
the figures (which must answer), where visitors came from, where they are and what they use with
the hours, then speed, stuck taps, right now, recordings, errors and the funnel. Its recordings (`src/web-visits.ts`) are two more: the latest `RECORDINGS_MAX` (50) visits of the window, each joined with its
events and narrowed by `show` or `only`; and one visit's first 200 events (`VISIT_ID` checks its
id) told as steps, a stuck or repeated tap folded into the tap it marks. A funnel step is
a page path (a trailing `*` takes every page under it) or an event name (`WEB_STEP`, no quote), kept on the connection as the providers option `steps` and counted
with `windowFunnel` (each step within a day of the one before).

**Cloudflare's domain** (`src/edge*.ts`): beside a site tag, or alone, a Cloudflare connection reads
its website's domain (`zone`, else the token's only domain; a token made for Web Analytics alone is
left quiet). The report says only what is `worth` a look: requests stopped, DMARC, the page that
rose, the slowest on a phone. The pages: **requests** (`httpRequests1dGroups`, up to 90 days; hosts,
pages, cache answers, who asked by the hour (`edge-kinds.ts`) and failed addresses 30), **workers** (against 100,000 a day; needs Account
Analytics Read), **stopped** (by reason and day, the latest 20; one of them with what the
same visitor did in 24 hours, their address kept on the server), **domain** (lookups; records, certificate and registrar where the token reads
them; a server's address and a TXT's words are left out) and **mail** (SPF, DKIM, DMARC and MX from
public DNS, Email Routing, Turnstile). The days before show where Cloudflare still keeps them.

**One visitor let through** (`connect.webPass`, `src/edge-pass.ts`): an IP Access rule on that zone
allows the one address of the event, asked of Cloudflare again by its ray. Only a stop that Cloudflare
documents Allow to pass over (`LIFTED`), at most a week old, qualifies. The rule's note is `PASS_NOTE`; only a rule with
exactly that note, mode, zone and one address is ever deleted. What is open (20 at most, no address) is
in `oltrem_meta` (`connect.passes:<company>`); the job `connect.pass-end` ends each a day after its
`created_on`. A key needs Zone, Firewall Services, Edit. A restore keeps today's list. With Integrations
switched off the job does not run, so nothing ends until it is on again. A connection lost any other way
than Remove leaves its rule at Cloudflare: the job fails once and names it, to delete by hand.

**The other six apps** fill the same parts where their APIs allow (the table below). A report's
calls are shared: `WEB_CALLS` (40 of the 50 a request may make) split evenly between the
apps (`how.calls`). A part it does not know (400, 404) is left out; other failures are named in `missing`. All but Cloudflare give places, systems and campaigns. Hours on the app's own clock (Plausible, Google
Analytics, Fathom) carry no `zone`. Each part links the app's own report (`links`).

| App | Asked through | Other parts | Not given |
|---|---|---|---|
| PostHog | Four HogQL questions, `POST /api/projects/<id>/query/` (Query Read key) | All of them, with recordings, errors and the funnel | Goals (its events stand in) |
| Plausible | Stats API v2, `POST /api/v2/query`, 10 calls, then one per part | Channels, hours (site's clock), entry and exit pages, right now | Speed, stuck taps, minutes |
| Umami | `stats`, `pageviews`, `metrics`, `active`, then `metrics/expanded`, `sessions/weekly` (Cloud under `api.umami.is/v1`) | Channels, hours (company clock), entry and exit pages, right now with minutes | Speed, stuck taps |
| Cloudflare Web Analytics | GraphQL `rum*AdaptiveGroups` (Account Analytics Read); the domain's `httpRequests*`, `firewallEventsAdaptive`, `dnsAnalytics*`, `emailRouting*` (Zone Read, Zone Analytics Read); `turnstileAdaptiveGroups` | Hours (company clock), systems, speed (microseconds), right now with minutes, what the domain has `worth` a look, and pages of its own | Visitors (from Web Analytics), bounce, average visit, events, channels, places below country |
| Google Analytics 4 | Data API batches and realtime reports, a token for the service account's JSON key signed in the Worker (`analytics.readonly`; the account a Viewer) | Channels, hours (property's clock), landing pages, goals (`keyEvents`), right now with minutes | Exit pages, speed; its built-in events and `(not set)` left out |
| Matomo | One `API.getBulkRequest` POST, the token in the body; a part switched off leaves only itself out | Channels, entry and exit pages, goals | Visitors over a range unless turned on, hours, speed, right now |
| Fathom | `/aggregations`, `/current_visitors?detailed=true`: nine calls, `FATHOM_AT_ONCE` (5) at a time, then one per part | Hours over 7 days or less (site's clock), entry and exit pages, right now | Visits apart from visitors, events, channels, speed |

An answer past `ANSWER_MAX` (2 MB) is refused. A report is kept in the Cache API: fresh for `WEB_CACHE_SECONDS` (10
minutes), then shown while a new one is read, for `WEB_KEEP_SECONDS` (a day); with no
answer it comes with `kept` (why).
`connect.web(env, tenantId, days, how)` (`WEB_DAYS`: 7, 30, 90; `how`: the company's `zone`, `waitUntil`) answers at most `WEB_MAX` (4) connections.
`connect.webApps(env, tenantId)` lists them;
`connect.webApp(env, tenantId, id, days, how)` answers one with every call of the request
(`WEB_CALLS`), its kind (`service`) and the apps to move between;
`connect.webLive` its right now, `connect.webRecordings` its recordings (PostHog only), and
`connect.webReplay(env, tenantId, id, visit, run?)` one recording for the player: its blocks (at
most `REPLAY_BLOCKS`), or with `run` (at most `REPLAY_RUN`) PostHog's answer. `connect.webList(env, tenantId, id,
{days, of})` (`web.list`) is one HogQL question for `events` (by day, beside the days before, `EVENTS_MAX` 100) and for `visitors`
(the latest 50, the 20 who came most); it asks for no name, address or email. For Cloudflare it is `protection`
(`src/protect.ts`): settings beside the free plan's advice and the Security Center scan, read live;
`connect.webProtect` turns one on, never `websiteOnly` ones on the portal's zone. The routes mount only with `registry`.

**A service's own pages** (`connect.webSheet`, `src/sheet.ts`): `SHEETS_OF` names them for each
service. Each answers figures
and blocks, at most three queries at once, kept as a report is. Surveys, flags, experiments, dashboards, alerts,
error states, emailed reports and notes each need one more permission, optional at the
sign-in; a refusal names it in `needs`, and `posthog-access.ts` asks each for one row (Settings, never kept). Errors (`src/posthog-health.ts`) are
counted from the events. What came with an event
(`src/posthog-events.ts`) leaves out what may name a person, or that only one sent. `connect.webAct` (`src/posthog-acts.ts`) changes one
thing and drops its kept copies. Cloudflare's Web Analytics questions leave robots out. What changed, Pages,
Campaigns, one goal and Broken links are one reading (`visit-service.ts`; its shapes, PostHog's too, in `visit-reads.ts`):
a service (`<service>-pages.ts`) says what it `knows` and answers `read`. Broken links come from the 404 page: Plausible's
`404` goal (never counted as one), Matomo's `404/URL` title, for Google a title with 404 or "not found". Fathom gives hours for a week at most, and events one by one (10).

| Route (`/api/connect`) | |
|---|---|
| `GET /analytics` | The apps, fields, steps, `signIn` where set up, and connections with their last check |
| `POST /analytics` | Connect one (`definitionId`, `fields`, `label`), then a first check; the same site twice is `KIT-E-0422`; typed tokens, or a key for a sign-in-only app, are refused |
| `GET /analytics/:id` | Its open fields, its last check |
| `GET /analytics/:id/report?days=` | Its report (7 by default) |
| `POST /analytics/:id/credential` | A new key or field (left out keeps what is saved), checked at once; a signed-in connection's site changes only with a key |
| `POST /analytics/:id/check` | The last day; again within 30 s, the last answer |
| `POST /analytics/:id/steps` | PostHog's funnel: two to five `steps`, or none to remove it; another app or one step is `KIT-E-0422` |
| `DELETE /analytics/:id` | The connection and its sealed key |
| `POST /analytics/signin` | After signing in: `held` and `site`; saves, checks, answers `{id, again, check}` |

`GET /links` also answers `analytics` in the same D1 batch. Home's Needs you lists failing connections for
`connect.analytics.manage`.

**Google Search Console** signs in only (relay entry `google-search-console`): the
person picks a site from `GET /webmasters/v3/sites`, kept as `site`. Its queries fill `clicks`,
`impressions`, `ctr` and `position`, never visitors. Its pages (`src/search-pages.ts`): days end
yesterday, Pacific time; at most 13 questions. The daily check (`src/daily-check.ts`) also asks
Google about the 10 most read pages (`src/search-site.ts`) and keeps its answers.

## Signing in with PostHog, Google Analytics or Cloudflare

Through the same relay (entries `posthog`, `google-analytics`, `cloudflare`), the key in its own
window ("Use a key instead"). PostHog needs no app registered (its client id is the relay's
`/client/posthog`), so the portal renews itself; Google's is renewed through the relay's
`/renew/<id>`, which adds the secret.

**Cloudflare** signs in to Cloudflare's own MCP server (`mcp.cloudflare.com`) with the relay's
`/client/cloudflare`. Its token opens that server, not the API: every question goes through its
`execute` tool as one `cloudflare.request(…)` built from data, never typed text (`src/mcp.ts`),
renewed at `mcp.cloudflare.com/token`. The sites are each account's Web Analytics sites (up to 4
accounts).

1. **Continue with <app>** posts `/connect/start`; the person allows access (read; optional
   changes for PostHog and Cloudflare).
2. **The sites.** The portal checks the tokens (a lifetime past a day is kept as a day), then reads PostHog in the
   token's region (`region`, else US then EU; only a 401 tries the other) by what the
   person allowed: chosen projects each by its own address
   (`/api/projects/<id>/`, a list is refused for them), a whole organization by its list
   (`/api/organizations/<id>/projects/`), everything by `/api/projects/`; or Google's GA4
   properties (`accountSummaries`): at most `SITES_MAX` (12).
3. **The site.** Tokens and sites wait in a sealed 10-minute row (`HELD_ROW`), opened on the server
   by `/analytics/signin`: at once for the only site or the one signed in again for, else on Connect.
4. **Saved** as a new connection, the one signed in again, or that site's, its tokens replacing a
   key (`setCredential` with `replace`); then a first check.

A renewal happens just before a read, from `RENEW_EARLY_MS` (5 minutes) before the end; of two at
once, the loser reuses the winner's tokens. A pasted key drops
the tokens, and signing in the key.

**The check** (`connect.analytics-check`, every 3 hours, "Check the analytics apps" on Scheduled
jobs): up to `DAILY_AT_ONCE` (3) connections unchecked for 20 hours, oldest first, one at a time. A
change of state is logged once.

**Words.** Buttons say "Continue with <app>" and "Reconnect", never "Sign in with": Safe Browsing
flagged a portal for a logo beside sign-in words and a key box. No page shows both; a key box is `SecretInput` (hidden typing, not a password box).

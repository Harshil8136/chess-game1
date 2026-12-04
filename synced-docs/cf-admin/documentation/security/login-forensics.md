---

title: "Login Forensics — Security Audit Subsystem"
status: active
audience: [ai, technical]
last_verified: 2026-12-04
verified_against: [code, infra]
owner: harshil
related_docs: [SECURITY.md, RoPA.md, ../specs/2026-10-03-sign-in-alerts-v2-design.md, ../specs/2026-10-03-sign-in-alert-settings-design.md, ../architecture/plac-and-audit.md, ../features/USER-MANAGEMENT.md]
related_code: [src/lib/auth/stages/assertion.ts, src/lib/auth/stages/bootstrap.ts, src/lib/auth/cloudflare-access.ts, src/lib/auth/login-event.ts, src/lib/auth/security-logging.ts, src/lib/login-alerts/throttle.ts, src/lib/login-alerts/policy.ts, src/lib/login-alerts/store.ts, src/lib/login-alerts/decide.ts, src/lib/login-alerts/dispatch.ts, src/lib/login-alerts/outcomes.ts, src/lib/dal/LoginLogRepository.ts, src/workers/scheduled-log-sync.ts, src/pages/api/audit/login-logs.ts, src/pages/api/audit/delete-targeted.ts, src/pages/api/users/probes.ts]
tags: [security, forensics, login, audit, cloudflare-access]
---

# Login Forensics — Security Audit Subsystem

> **TL;DR (non-technical):** How the system records and investigates sign-in activity — successful and failed logins, where they came from, how each person signed in, and the alert emails sent about them (urgent for a sign-in that moves or one made without Google).

> **Status:** Production Active (v3 — CF Zero Trust)
> **Access Gate:** Owner and Vendor support by default; grantable via PLAC pseudo-path `/dashboard/logs#security`
> **Migrations:** `0014_create_admin_login_logs_table.sql`, `0015_enhance_admin_login_logs.sql`, `0020_cf_zero_trust_schema.sql` — all applied; the v3 columns are carried by `migrations/0000_baseline.sql`, and the `alert` column by `migrations/0064_login_alert_outcome.sql`
> **Writability:** the query API is read-only, but the table is **not** immutable and is **not** sealed — see §8
> **Related:** `supabase/migrations/supabase_0001_add_cf_sub_id.sql` (adds `cf_sub_id` to `admin_authorized_users` — executed 2026-04-27)

Dedicated security pipeline that captures, stores, and surfaces all authentication events against the `cf-admin` portal. Operates independently from the general-purpose Ghost Audit Engine (`admin_audit_log`). v3 removes all GoTrue/Supabase Auth coupling and Tier 2 client-side telemetry; replaces with CF Zero Trust edge data.

---

## 1. Architecture Overview

### 1.1 Auth Flow (CF Zero Trust)

```
1. User navigates to secure.madagascarhotelags.com (the Worker's only route)
   │
   ▼  CF Zero Trust Edge (CF_Authorization cookie validation)
   │  If no valid cookie → CF redirects to CF Access login (the providers the Access application offers)
   │  If valid cookie → CF injects headers into request
   │
   ▼
2. CF-Access-JWT-Assertion header present in Worker request
   ├─ stages/assertion.ts: verifyZeroTrustJwt(jwt, audience, teamName) — RS256 via JWKS
   ├─ Extract: email, cfSubId (sub claim), loginMethod (the token's idp.type, when it has one), cfRayId
   ├─ stages/bootstrap.ts from here: bot score gate (a score below 30 is refused)
   ├─ JWT/email match check
   ├─ Lookup email in admin_authorized_users (Supabase)
   │    directory unreachable → directory_unavailable
   │    not whitelisted or is_active=false → 403
   ├─ Check KV revocation flag: revoked:{userId}   ← needs the row id, so it
   │    comes AFTER the lookup, not before
   └─ createSession() + computeAccessMap()

3. Login event (emitLoginEvent() in src/lib/auth/login-event.ts), inside waitUntil, after the response
   ├─ No provider in the token: ask Access's get-identity (accessIdentityProvider(), 2 s timeout)
   ├─ logAndAlert() (src/lib/login-alerts/dispatch.ts): decide the alert (decide.ts), then
   │    logLoginAttempt() → D1 INSERT to admin_login_logs (LOGIN_SUCCESS, or LOGIN_FAILED via refuse() — see §2.1 for the six reasons)
   └─ sendSecurityAlertEmail() when the decision says so → the email queue, else Brevo directly
        (a repeated failure is emailed at most once per repeat window: 15 minutes by default, 5 or 60 by policy — §7)

4. admin_login_logs (D1 — written here by INSERT, then the row's alert outcome; other write paths exist, §8)

5. Failed/blocked events (CF Access denied, unauthorized email)
   ├─ Polled from CF Access Audit Log API every 5 minutes
   └─ Written by scheduled-log-sync.ts worker → admin_login_logs (LOGIN_BLOCKED only — LOGIN_FAILED is written inline by bootstrap.ts)
```

**Key architectural differences from v2:**

- No `LoginForm.tsx` — CF Access shows its own login UI; no client-side telemetry collection
- No `magic-link.ts` proxy — CF Access handles OTP dispatch
- No `callback.astro` — CF Access handles OAuth callback
- Successful logins (and Worker-side refusals) logged inline by the auth pipeline (same Worker request, `waitUntil` for side-effect)
- CF-side blocks polled via CF Audit Log API cron (not captured inline)

### 1.2 Data Trust Hierarchy

Almost all data captured in v3 is **Tier 1 — server-trusted**. Tier 2
client-reported fields (hardware, behavioral telemetry) have been removed.

**Two exceptions, corrected 2026-09-20.** `user_agent` is the `User-Agent`
request header and is entirely client-controlled — treat it as an attacker-
supplied string in any investigation, and note that it is interpolated into the
alert email (HTML-escaped since the 2026-05-24 fix). On the cron path, `email`
is whatever the visitor typed at the Cloudflare Access prompt, so a
`LOGIN_BLOCKED` row proves someone claimed that address, not that they hold it.

```
┌──────────────────────────────────────────────────────────────────┐
│  TIER 1 — SERVER-TRUSTED (cannot be spoofed by client)           │
│                                                                  │
│  Source: Cloudflare request.cf object + CF-Connecting-IP header  │
│  • city, country (joined into geo_location)                      │
│  • latitude, longitude, postalCode, timezone                     │
│  • asn, asOrganization, colo, continent                          │
│  • tlsVersion, httpProtocol, clientTcpRtt                        │
│  • botManagement.score (cf_bot_score)                            │
│                                                                  │
│  Source: CF-Access-JWT-Assertion claims                          │
│  • cfSubId (sub), cfJwtTail                                      │
│  • idp.type when the token has one (absent in production)        │
│                                                                  │
│  Source: Cloudflare Access get-identity (since 2026-10-16)       │
│  • idp.type → cfIdentityProvider and loginMethod                 │
│                                                                  │
│  Source: CF-RAY header                                           │
│  • cfRayId — links directly to CF dashboard trace                │
│                                                                  │
│  Source: Application logic                                       │
│  • Event type, success/fail, authorized status                   │
└──────────────────────────────────────────────────────────────────┘
```

> **Tier 2 fields removed in v3:** `cores`, `ram_gb`, `screen_res`, `color_depth`, `platform`, `browser_time`, `is_webdriver`, `was_pasted`, `keystroke_avg_iki_ms`, `keystroke_entropy`, `email_sent_at`, `email_latency_ms`, `client_origin`, `server_env`. These collected client-reported fingerprinting data via the (now-deleted) `LoginForm.tsx`. With CF Zero Trust, there is no login form.

### 1.3 Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Inline success logging in middleware | Same CF Tier 1 data (IP, geo, Ray ID) available at bootstrap time |
| Cron polling for failed logins | CF Access denied events are not surfaced as Worker requests — must be fetched via CF Audit Log API |
| Separate D1 table (`admin_login_logs`) | Different schema from the general audit log, and a different access gate |
| `waitUntil()` for all side-effects | Zero latency impact on auth/navigation flow |
| IP masked in table view | Privacy-first: masked in list, **raw** IP in the expanded panel and in the stored row |
| Append-mostly, **not immutable** | Forensic-grade records, but the writes after INSERT are real: the row's own `alert` outcome, `dismissProbe()` (`is_authorized_email = -1`), the targeted-delete tool (`DELETE /api/audit/delete-targeted` with `targetTab: 'security'`) and the retention purge — see §8 |

---

## 2. Database Schema

### 2.1 Event Types

| Event Type | Logged By | Description |
|------------|-----------|-------------|
| `LOGIN_SUCCESS` | bootstrap.ts (inline) | CF ZT authentication + whitelist check passed → KV session created |
| `LOGIN_FAILED` | bootstrap.ts (inline, `refuse()`) | Worker-side refusal after a valid CF JWT — six reasons, below |
| `LOGIN_BLOCKED` | cron: scheduled-log-sync.ts | CF Access explicitly blocked — not in CF Access policy. `failure_reason` is `cf_access_denied` |

**Removed in v3:** `MAGIC_LINK_REQUESTED`, `MAGIC_LINK_SENT` (no OTP dispatch in Worker).

#### `LOGIN_FAILED` reasons (`src/lib/auth/stages/bootstrap.ts`, in evaluation order)

| `failure_reason` | Meaning | Page redirect |
|---|---|---|
| `bot_score_too_low_<n>` | CF bot score below 30 (1 is certainly automated, 99 certainly a person). Applies to every sign-in that carries a score; one without a score is not refused here (§2.2, `cf_bot_score`) | — (403) |
| `jwt_email_mismatch` | The verified JWT's `email` claim does not match the `CF-Access-Authenticated-User-Email` header | — (403) |
| `directory_unavailable` | The Supabase whitelist lookup failed for a reason other than "no row". Added 2026-09-16 — a directory outage must not be rendered as "not authorized" | `/?error=directory_unavailable` |
| `account_inactive` | Row found, `is_active = false` | `/?error=account_inactive` |
| `not_whitelisted` | No row for that address | `/?error=access_denied` |
| `revocation_block_active` | A live `revoked:{userId}` KV flag. **The most common failure in production** — 13 of the 14 `LOGIN_FAILED` rows on record (read 2026-10-16). It is written by the force-kick path with a fixed 24 h TTL, so a deactivation, a deletion or a Sessions-page block locks the address out for a day unless an operator lifts it (reactivating the user, or `DELETE /api/sessions/active-revocations`) | `/?error=access_revoked` |

A seventh refusal exists and is deliberately **not** logged here: an unrecognised
stored role (`/?error=role_unrecognised`) is a configuration error, not a sign-in
attempt, so it emits no login event. If you are chasing a login that left no row,
that is the case to check.

### 2.2 Column Inventory (v3 schema)

> **Migration status: ✅ APPLIED** — verified against the live `madagascar-db`
> on 2026-08-13. `PRAGMA table_info(admin_login_logs)` confirms the CF columns
> (`cf_ray_id`, `cf_access_method`, `cf_identity_provider`, `cf_jwt_tail`,
> `cf_bot_score`) are present and the Tier-2 fingerprinting columns (`cores`,
> `ram_gb`, `is_webdriver`, `keystroke_entropy`, …) are gone. This line read
> "pending" for months after the migration had actually run.

| Column | Type | Category | Source | Trust |
|--------|------|----------|--------|-------|
| `id` | TEXT PK | Identity | D1 auto | — |
| `email` | TEXT NOT NULL | Identity | CF-Access-Authenticated-User-Email | Tier 1 |
| `event_type` | TEXT NOT NULL | Identity | App logic | Server |
| `success` | INTEGER NOT NULL | Outcome | App logic | Server |
| `is_authorized_email` | INTEGER NOT NULL | Outcome | Whitelist check | Server |
| `failure_reason` | TEXT | Outcome | App logic | Server |
| `login_method` | TEXT | Identity | Coarse bucket of the provider type (`loginMethodFromIdp()`): `google` / `github` / `otp` / `unknown`. **`unknown` on every login from 2026-09-05 to 2026-10-16**, and since then whenever Access does not answer; see the IdP note below | Tier 1 |
| `created_at` | TEXT NOT NULL | Timing | D1 default | Server |
| `ip_address` | TEXT | Network | `CF-Connecting-IP` header — stored **raw**, not hashed. This is the deliberate exception to the platform's IP-hashing posture ([`RoPA.md`](RoPA.md) §2.1) | Tier 1 |
| `user_agent` | TEXT | Network | `User-Agent` header, truncated to 512 chars — **client-controlled** | Client |
| `geo_location` | TEXT | Network | `request.cf.city` and `request.cf.country` joined ("Toronto, CA"); on the cron path, the audit log's country only | Tier 1 |
| `latitude` | TEXT | Network | `request.cf.latitude` | Tier 1 |
| `longitude` | TEXT | Network | `request.cf.longitude` | Tier 1 |
| `postal_code` | TEXT | Network | `request.cf.postalCode` | Tier 1 |
| `timezone` | TEXT | Network | `request.cf.timezone` | Tier 1 |
| `continent` | TEXT | Network | `request.cf.continent` | Tier 1 |
| `asn` | INTEGER | Network | `request.cf.asn` | Tier 1 |
| `asn_org` | TEXT | Network | `request.cf.asOrganization` | Tier 1 |
| `colo` | TEXT | Network | `request.cf.colo` | Tier 1 |
| `tls_version` | TEXT | Network | `request.cf.tlsVersion` | Tier 1 |
| `http_protocol` | TEXT | Network | `request.cf.httpProtocol` | Tier 1 |
| `client_rtt_ms` | INTEGER | Network | `request.cf.clientTcpRtt` | Tier 1 |
| `cf_ray_id` ★ | TEXT | CF ZT | `CF-RAY` header | Tier 1 |
| `cf_access_method` ★ | TEXT | CF ZT | Same value as `login_method` — `emitLoginEvent` passes `loginMethod` to both | Tier 1 |
| `cf_identity_provider` ★ | TEXT | CF ZT | The provider type only (`google`, `github`, `onetimepin`, …): the assertion's `idp.type` when it has one, else get-identity's (since 2026-10-16); **not** a full descriptor, and no `idp.id`. On the cron path, the audit log's `connection_type`. NULL when neither says (see the IdP note below) | Tier 1 |
| `cf_jwt_tail` ★ | TEXT | CF ZT | Last 16 chars of JWT assertion (audit reference — not full token). Since 2026-10-03 it also identifies the sign-in for the alerts: one email per tail (§7) | Tier 1 |
| `cf_bot_score` ★ | INTEGER | CF ZT | `request.cf.botManagement.score`, 1 to 99. NULL when Cloudflare sends none: on every row before 2026-10-10, and on the cron path. Every sign-in row since 2026-10-10 carries one (read 2026-10-16), so the `< 30` refusal in `bootstrap.ts` (§2.1) applies to them | Tier 1 |
| `alert` | TEXT | Outcome | What happened to the row's alert email: `queued`, `queued-urgent` or `queued-method` (on the email queue; delivery is in the email log), `sent`, `sent-urgent` or `sent-method` (Brevo directly); `-urgent` is a sign-in that moved, `-method` one made without Google (since 2026-10-16); `failed` (`sending` until one of them answers), or why none went: `repeat`, `paused`, `area`, `never`, `usual`, `throttled`, `off` (`src/lib/login-alerts/outcomes.ts`, §7). Migration `0064`, 2026-10-03; NULL on older rows and on `dev-login` rows | Server |

★ = Added in v3 (migration `0020_cf_zero_trust_schema.sql`). All nullable.

> **IdP attribution: lost from 2026-09-05, asked of Access since 2026-10-16.**
> In production the Cloudflare Access application token carries no `idp` claim,
> so every sign-in from 2026-09-05 until permissions item #37 was logged with
> `login_method = 'unknown'` and a NULL `cf_identity_provider`; the `google`
> values on older rows were a hardcoded default, not evidence of the provider
> used, so those rows answer nothing. Since 2026-10-16 the login event asks
> Access instead, for successful and refused sign-ins alike: the assertion
> stage hands it a lookup (`identityProvider`), and inside its `waitUntil`,
> after the response, `emitLoginEvent()` calls it when the token named no
> provider. The lookup (`accessIdentityProvider()` in
> `src/lib/auth/cloudflare-access.ts`) sends the verified assertion as the
> `CF_Authorization` cookie to the team domain's `/cdn-cgi/access/get-identity`,
> with a 2 s timeout, and keeps only `idp.type`; `loginMethodFromIdp()` turns
> that into `login_method` and `cf_access_method`. When the call fails or the
> answer has no `idp.type`, the row is logged as before (`unknown`, NULL),
> never guessed (RULE #0.5). Cloudflare documents that a Worker's own
> `ctx.access` does not reach a Worker with static assets, which this one is,
> so the endpoint is the route. The session itself keeps the token's method, so
> the Sessions page's session cards still read Unknown; the sign-in row has the
> provider. For rows before the change, use the Cloudflare Access audit log.

**Columns removed in v3 (migration drops these):** `cores`, `ram_gb`, `screen_res`, `color_depth`, `platform`, `browser_time`, `is_webdriver`, `was_pasted`, `keystroke_avg_iki_ms`, `keystroke_entropy`, `email_sent_at`, `email_latency_ms`, `client_origin`, `server_env`.

---

## 3. CF Zero Trust Data Extraction

**File:** `src/lib/auth/stages/assertion.ts`, `src/lib/auth/stages/bootstrap.ts` + `src/lib/auth/login-event.ts` (on KV session bootstrap — `src/middleware.ts` only sequences the header and auth middlewares) and `src/workers/scheduled-log-sync.ts` (cron polling)

### 3.1 Inline logging (assertion, bootstrap, login event)

On every sign-in that reaches bootstrap, successful or refused (excerpts, abridged):

```typescript
// stages/assertion.ts: the verified claims, and a lookup for later
const claims = await verifyZeroTrustJwt(jwt, env.CF_ACCESS_AUD, env.CF_TEAM_NAME);
const loginMethod = resolveLoginMethod(claims);   // claims.idp?.type → 'google'|'github'|'otp'|'unknown'
const jwtTail = jwt.length > 16 ? jwt.slice(-16) : jwt;
const identityProvider = () => accessIdentityProvider(env.CF_TEAM_NAME, jwt);

// stages/bootstrap.ts: what every login event of this request carries
const cfBotScore = cf?.botManagement?.score ?? null;
const telemetry = { loginMethod, rayId, cfIdentityProvider: claims.idp?.type ?? null, cfJwtTail: jwtTail, cfBotScore, identityProvider };

// login-event.ts, emitLoginEvent(): inside waitUntil, after the response
if (!cfIdentityProvider && identityProvider) {
  cfIdentityProvider = await identityProvider();      // get-identity's idp.type, or null
  if (cfIdentityProvider) loginMethod = loginMethodFromIdp(cfIdentityProvider);
}
const geoLocation = [cf.city, cf.country].filter(Boolean).join(', ');   // "Toronto, CA"
const latitude = cf.latitude?.toString() ?? null;
// ... postalCode, timezone, continent, asn, asOrganization, colo, tlsVersion, httpProtocol, clientTcpRtt
await logAndAlert(env, data, { subject: alertSubject, place: placeFromCf(cf) });   // row, decision, email (§7)
```

In local dev, `request.cf` is undefined — all network fields will be empty/null. Expected.

### 3.2 Failed Login Cron Polling (scheduled-log-sync.ts)

Polls CF Access Audit Log API every 5 minutes:

```
GET /accounts/{CF_ACCOUNT_ID}/access/logs/access-requests?since={lastSynced}&until={now}&direction=asc&limit=100   (up to 10 pages, 5 s timeout)
Authorization: Bearer {CF_API_TOKEN_READ_LOGS}
```

Maps CF Access log fields to `admin_login_logs` schema (the method through the same `loginMethodFromIdp()`, so an unrecognised `connection_type` is `unknown`; until 2026-10-16 it was recorded as `google`, MAINTENANCE SP-8) and INSERTs `LOGIN_BLOCKED` events, skipping any `cf_ray_id` already present (dedupe). The `cf-audit-last-synced` watermark lives in D1 `admin_portal_settings` (global scope — not KV). Fires `sendSecurityAlertEmail()` via Brevo for at most 5 events per batch, with a suppression digest beyond that. *Corrected 2026-09-14 — this paragraph described the 2026-05 version (KV watermark, Resend, unlimited alerts).*

**Watermark advance is not simply "after each successful poll"** *(corrected
2026-09-20)*. On a poll that returns nothing, the watermark moves only once the
window is older than `cf-audit-watermark-max-staleness-minutes` (default 60);
when the page cap is hit, it advances to the last processed row's `created_at`
rather than to `now`. Both rules exist so a mid-window failure cannot skip
events — which also means a stalled watermark is the expected symptom of a
poll that is failing, not of one that has nothing to do.

---

## 4. SecurityLogData Interface

**File:** `src/lib/auth/security-logging.ts`

```typescript
export interface SecurityLogData {
  // ── Core ──
  email: string;
  eventType: LoginEvent;        // 'LOGIN_SUCCESS' | 'LOGIN_FAILED' | 'LOGIN_BLOCKED'
  success: boolean;
  isAuthorizedEmail: boolean;
  failureReason?: string;
  ipAddress: string;            // CF-Connecting-IP
  userAgent: string;            // client-controlled (§1.2)
  geoLocation: string;          // "City, CC" from request.cf; the country alone on the cron path
  loginMethod: string;          // 'google' | 'github' | 'otp' | 'unknown'

  // ── Network / Geo — Tier 1 (Cloudflare request.cf, server-trusted) ──
  latitude?: string | null;
  longitude?: string | null;
  postalCode?: string | null;
  timezone?: string | null;
  continent?: string | null;
  asn?: number | null;
  asnOrg?: string | null;
  colo?: string | null;
  tlsVersion?: string | null;
  httpProtocol?: string | null;
  clientRttMs?: number | null;

  // ── Cloudflare Zero Trust fields ──
  cfRayId?: string | null;            // CF-RAY header — links to CF dashboard trace
  cfAccessMethod?: string | null;     // the same bucket as loginMethod
  cfIdentityProvider?: string | null; // provider type: the token's idp.type, else get-identity's
  cfJwtTail?: string | null;          // last 16 chars of the assertion (audit reference)
  cfBotScore?: number | null;         // request.cf.botManagement.score
}
```

**Removed from v2 interface:** `cores`, `ramGb`, `screenRes`, `colorDepth`, `platform`, `browserTime`, `isWebdriver`, `wasPasted`, `keystrokeAvgIkiMs`, `keystrokeEntropy`, `emailSentAt`, `emailLatencyMs`.

---

## 5. API Endpoints

### `GET /api/audit/login-logs`

Fetches paginated, filtered login forensics from D1.

**Access Control:** a deny on `/dashboard/logs` refuses first; then `canReadSignInHistory` (`src/lib/auth/surface-guards.ts`): an explicit grant or deny on `/dashboard/logs#security`, and with neither, Owner and Vendor support only.

| Param | Description |
|-------|-------------|
| `limit` | Max rows (1–200, default 50) |
| `offset` | Pagination offset (default 0) |
| `email` | Filter by email (LIKE match) |
| `eventType` | Filter by event type (`LOGIN_SUCCESS`, `LOGIN_FAILED`, `LOGIN_BLOCKED`) |
| `success` | Filter by outcome (`true` / `false`) |
| `method` | Filter by IdP (`login_method = ?`: `google`, `github`, `otp`, `unknown`) |
| `dateFrom` / `dateTo` | ISO date range |

There is no `cfAccessMethod` parameter: `method` filters `login_method`, which holds the same value as `cf_access_method` (§2.2). `magic_link` is no longer a value.

### `GET /api/audit/stats`

Returns login forensic metrics to users with security clearance (`/dashboard/logs#security`, Owner and Vendor support by default):

- **Total Login Logs** — cumulative count
- **Failed Logins Today** — count of rows with `success = 0` today (`LoginLogRepository`; equivalent to `LOGIN_FAILED` + `LOGIN_BLOCKED`)

---

## 6. Dashboard UI

**Tab:** "Login Forensics" (tab id `security`, 5th of six) in the Activity Center at `/dashboard/logs`

### 6.1 Access Control

Login Forensics contains PII (full IPs, UA fingerprints, geo location, CF Ray IDs). Double-layer defense:

- Tab is **conditionally hidden** from UI for unauthorized users
- API **independently enforces** the same role/PLAC check

### 6.2 Table View

| Column | Description |
|--------|-------------|
| Timestamp | UTC attempt time |
| Email | Email used, with ⚠ UNAUTH chip if not in whitelist |
| Event | Color-coded badge (cyan=SUCCESS, rose=FAILED, amber=BLOCKED) |
| Outcome | ✓ OK (emerald) / ✗ FAIL (rose) |
| Method | Icon and value (🔵 `google`, ⚫ `github`, 🔑 `otp`, ❓ anything else, `unknown` included) |
| IP Address | **Masked** in table view (e.g., `192.168.***.***`) |
| Location | `geo_location` (city and country from `request.cf`) |

The Ray ID is in the expanded panel, not the table.

**Visual indicators:**

- 🔴 Rose left-border — failed login
- 🟡 Amber left-border — blocked / unauthorized email attempt
- ⚠ UNAUTH chip — email not in authorized users list

### 6.3 Expanded Forensic Detail Panel (3 Sections)

`ForensicPanel` in `LoginForensicsTab.tsx`. Its header shows the outcome badge, the email
(with ⚠ UNAUTH EMAIL when it is not on the user list) and the UTC time.

**Section 1 — IDENTITY & AUTH**

```
Event Type     LOGIN_SUCCESS / LOGIN_FAILED / LOGIN_BLOCKED
Auth Method    [cf_access_method, else login_method] (with icon)
Failure Reason [failure_reason]
Alert Email    Emailed / Not emailed: <why> / Not recorded (the `alert` column, §7)
CF Ray ID      [cf_ray_id]
JWT Tail       …[cf_jwt_tail] (last 16 chars — not the full token)
Record ID      [id]
```

**Section 2 — NETWORK ORIGIN** (Tier 1)

```
IP Address     [full unmasked IP]
Location       [geo_location]  e.g. "Toronto, CA"
Coordinates    [latitude], [longitude]
Postal Code    [postal_code]
Timezone       [timezone]
Continent      [continent]
ASN            AS[asn] ([asn_org])
CF Colo        [colo]  e.g. "JFK"
TLS Version    [tls_version]
HTTP Protocol  [http_protocol]
Client RTT     [client_rtt_ms]ms
User Agent     [user_agent], in full (client-controlled, §1.2)
```

**Section 3 — CF ZERO TRUST** (replaces Behavioral + Hardware + Email Delivery from v2)

```
Access Method     [cf_access_method]
Identity Provider [cf_identity_provider]
Bot Score         [cf_bot_score], with "⚠ Likely Bot" below 30
```

Below the sections, **View Raw Event Payload** opens the whole row as JSON.

**Design rules:**

- Null fields render `—` (em dash), never `undefined` or empty string
- *2026-09-14:* the "zero inline styles" and `.lf-forensic-*` / `.lf-cf-context-*` claims that stood here were not true of the shipped component: `LoginForensicsTab.tsx` uses inline `style` objects throughout (permitted by `style-src 'unsafe-inline'` — there is no nonce on `style-src`; corrected 2026-09-20), and `src/styles/pages/audit.css` has no `lf-` classes — the panel uses `security-row-blocked/-failed/-unauth`, `security-unauth-chip`, `security-ip-mono`, `security-method-chip` and the shared `audit-*` classes

### 6.4 Filters

Email search, event type dropdown (`LOGIN_SUCCESS` / `LOGIN_FAILED` / `LOGIN_BLOCKED`), outcome toggle, CF access method dropdown (`google` / `github` / `otp`), date range picker.

The method dropdown filters `login_method`. Rows from 2026-09-05 until permissions item #37
(2026-10-16) all carry `unknown`, which the dropdown does not offer, so a provider filter over
that stretch returns nothing; rows written since carry the provider whenever get-identity
answered. Older `google` rows are the hardcoded default described in the IdP note in §2.2.

---

## 7. Security Alert Emails

Every login attempt is logged (§2). Whether it is also emailed is decided by
`src/lib/login-alerts/` (`decide.ts`, run by `logAndAlert()` in `dispatch.ts` inside the login
event's `waitUntil`) and recorded in the row's `alert` column (§2.2). Two kinds of sign-in are
emailed as urgent whatever the settings say: one whose assertion turns up on another country or
device, and, since 2026-10-16, one made without Google (the table below). The full rules and why are in
[sign-in alerts v2](../specs/2026-10-03-sign-in-alerts-v2-design.md) §3. An email (the portal's
shared email layout since 2026-10-26, [design](../specs/2026-10-26-portal-emails-look.md)) goes onto `EMAIL_QUEUE` as a `custom_email` from `Madagascar Security
<security@madagascarhotelags.com>`, after its `email_audit_logs` row is written;
`cf-astro-email-consumer` sends it through Brevo, then Resend, with retries (v2 spec §9).
Only without the queue, or when it refuses the message, does it go to the Brevo
transactional API directly (`api.brevo.com/v3/smtp/email`, `BREVO_API_KEY`):

- Dispatched via `ctx.waitUntil()` — zero latency impact. A direct Brevo call that has not
  answered after 8 seconds is abandoned and the row records `failed`
- The subject carries the outcome, the account and, when known, the location
  (`🟢 LOGIN SUCCESS: name@example.com · Toronto, CA`), so the inbox can be
  triaged without opening each alert. A sign-in that moved reads `🚨 SIGN-IN MOVED: …`, and
  one made without Google `🚨 SIGN-IN WITHOUT GOOGLE: …` (since 2026-10-16)
- Contains (`buildSecurityAlertHtml`): account, time and date, sign-in method, a
  device string (with the full UA in the `title` attribute), location when known,
  **masked** IP, the failure reason on a failed attempt, and one line saying why
  it was emailed. *Corrected 2026-09-20 — it does not contain the CF Ray ID.*
  The device string names phones correctly since 2026-10-03: until then an Android
  User-Agent read "Linux" and an iPhone one "macOS"
- The time is printed in the sign-in's own time zone (`request.cf.timezone`), or
  in UTC when there is none, as on the cron path (`alertTime()`). Until
  2026-10-03 it was hardcoded to `America/Chicago`, an hour off Toronto all year
  and off Mexico, which has no daylight saving time, every summer
- All user-controlled fields are HTML-escaped (`escHtml` from the 2026-05-24 fix; since
  2026-10-26 the shared layout's `escapeHtml`, `src/lib/email/layout.ts`, which escapes every
  value it is given) — the `User-Agent` header reaches this template
- Since 2026-10-26 the rows read Account, When, Signed in with (Tried with on a refused one),
  Device, Where, Network address (shortened) and Why it was refused; the method is named Google,
  GitHub or One-time PIN by email. The button goes to Sessions, red on an urgent alert, and the
  footer links to **Manage sign-in alerts**. The subjects are unchanged
- Recipients: the alert policy's, up to 5, else `SECURITY_ALERT_EMAIL`. That name is
  neither a `[vars]` entry nor a declared secret, so in production the hardcoded
  business-address fallback (`DEFAULT_ALERT_RECIPIENT`) receives every alert until the
  policy names recipients
- Inline HTML template (no external dependencies)

**What is emailed** (since 2026-10-03):

| Event | Emailed? | Outcome when not |
|---|---|---|
| Success, the first row of its Access assertion | Per the policy's mode for the role: every sign-in (the default for every role), only unusual ones (a new place or device in 90 days), or none; and not inside the account's trusted areas or during its pause (below) | `never`, `usual`, `area`, `paused` |
| Success, the same assertion again on the same device in the same country: another tab, a new portal session | No. The INSERT claims the sign-in, so two sessions opened at once cannot both email | `repeat` |
| Success, the same assertion from another country or device | Yes, urgent, whatever the settings say; once per new country and device | — |
| Success made without Google: the provider Access names is not `google` (since 2026-10-16, permissions item #37) | By the way's rule (2026-10-23; the account's own `ways`, else the policy's, else `urgent`), for GitHub and the one-time PIN: `urgent`, emailed as urgent whatever else is set; `areas`, quiet inside one of the account's trusted areas and urgent anywhere else; `normal`, the first row. Any other provider is always urgent. The same assertion again is still a `repeat`. A sign-in whose provider is not known (get-identity did not answer) follows the rows above | `repeat`, `area` |
| Failure, inline (a refusal in `bootstrap.ts`) | Unless the policy switched its kind off: at most one email per account and failure reason in each fixed window (15 minutes by default, 5 or 60 by policy), saying how many attempts like it the past hour held. Counted before the row is written (`LoginLogRepository.getFailureCounts()`); when that read fails, the email is sent | `off`, `throttled` |
| Blocked at Cloudflare Access (cron) | Unless the policy switched `access_blocked` off: at most 5 per batch, with a digest line on the fifth (`src/workers/scheduled-log-sync.ts`) | `off`, `throttled` |

Until 2026-10-03 the inline path had no cap, so a person behind a live `revoked:` flag
generated one email per request, and a sign-in was emailed once for every portal session it
opened: 88 extra emails over the table's life. A sign-in not emailed writes an
`auth.login_alert_skipped` line to Cloudflare Observability with the reason. The Sessions
history shows each row's outcome under its badge; both log drawers (Sessions and the
Activity Center's Security tab) show it as **Alert Email**.

**The account's own settings** (version 1). A person holding `/dashboard/sessions#alerts`
can pause their own sign-in alerts (at most 7 days, only for the country the pause was set
in) and trust up to 3 areas (where Cloudflare places them when they add it, radius 25, 50 or
100 km). Bootstrap passes the account, its role, and whether it still holds the key, read
from the access map it just computed. A paused sign-in from another country is emailed, and
the email says the account is paused; unreadable or malformed settings read as none. Turning
alerts down (a pause, a new area) emails the security inbox once (`sendAlertSettingsEmail`,
subject `🔕 SIGN-IN ALERTS PAUSED` or `🔕 TRUSTED AREA ADDED`) and writes a `security` audit
row. The settings are one `admin_portal_settings` row per person (scope `user`, key
`login_alerts`), deleted with the account; a person can also choose every or unusual for
themselves, pause every country, trust a place from their recent sign-ins, and get a copy
of each alert. The alert policy is one global row (`login_alerts_policy`), changed on the
Sessions page by holders of `/dashboard/sessions#alert-policy`; until someone saves it, the
default, which switches nothing off, applies. Design, decisions and residual risk:
[`../specs/2026-10-03-sign-in-alert-settings-design.md`](../specs/2026-10-03-sign-in-alert-settings-design.md)
and [`../specs/2026-10-03-sign-in-alerts-v2-design.md`](../specs/2026-10-03-sign-in-alerts-v2-design.md).

---

## 8. Security Considerations

**Trust tiers:** no hardware or behavioural client telemetry remains, but two
fields are still client-supplied — `user_agent` always, and `email` on the cron
path. See §1.2.

**XSS:** All fields rendered via Preact JSX (auto-escaped). No `innerHTML` or `dangerouslySetInnerHTML`. The alert email escapes every value through the shared email layout (`escapeHtml` in `src/lib/email/layout.ts`, since 2026-10-26).

**SQL injection:** All fields use D1 parameterized binds. No string concatenation.

**This table is not immutable.** The query API (`GET /api/audit/login-logs`) is
read-only, and the login pipeline changes a row only once after its INSERT: it
records what became of the row's alert email in the `alert` column
(`LoginLogRepository.setAlertOutcome()`). Three other write paths exist, and a
forensic reader needs to know all three:

| Path | Effect | Audited? |
|---|---|---|
| `LoginLogRepository.dismissProbe()`, via `DELETE /api/users/probes?email=` (Owner and above, and the `/dashboard/users` page) | Flags that address's unauthorized rows `is_authorized_email = -1`, so they leave the probe feed | Only as the generic `api_mutation_attempt` row — no entry names the dismissed probe |
| `DELETE /api/audit/delete-targeted` with `targetTab: 'security'` | **Deletes** up to 5,000 matching rows by filter. Owner and Vendor support only, refused by a deny on `/dashboard/logs`, and it needs a sign-in from the last 10 minutes ([`PERMISSIONS-SYSTEM.md`](../architecture/PERMISSIONS-SYSTEM.md) §10.5). The screen previews the match first (`POST`, the same filters, which does not ask for the recent sign-in) and asks for a typed confirmation | Yes: one `delete` row in the activity log, with the filters, the count and a 10-row sample |
| Retention Review (`/dashboard/retention`, `DELETE /api/retention/purge`) | Deletes rows older than the age the operator chooses (365 days by default). Owner and Vendor support only, with a recent sign-in. Manual — nothing purges this table automatically (`src/lib/retention-tables.ts`) | Yes |

**It is not sealed either.** The daily seal covers the activity log
(`admin_audit_log`) only ([`plac-and-audit.md`](../architecture/plac-and-audit.md)
§3.6); no seal fingerprints or copies `admin_login_logs`. The record that a
targeted delete or a purge happened is its row in the activity log, which is
sealed.

The accurate claim: *sign-in events are written through an insert-only
application path, which afterwards records only the alert outcome; deletion is
restricted and audited, but the record is not tamper-evident.* (Until
2026-09-20 this document called the table "INSERT/SELECT only, immutable" and
its deletions "all audited"; both were wrong.)

**JWT tail is not sensitive:** The last 16 chars of a JWT are from the signature segment — no claims data. Storing it provides an audit correlation reference without exposing the full token.

---

## 9. D1 Migration Reference

### `database/legacy_migrations/0020_cf_zero_trust_schema.sql` (applied)

> *2026-09-14:* every statement in that legacy file is commented out on disk; the columns it describes are carried by `migrations/0000_baseline.sql` (`admin_login_logs`, Tier-2 columns absent). The SQL below is the intent, reproduced for reference.

```sql
-- Drop Tier 2 client-reported columns (removed with GoTrue/LoginForm)
ALTER TABLE admin_login_logs DROP COLUMN cores;
ALTER TABLE admin_login_logs DROP COLUMN ram_gb;
ALTER TABLE admin_login_logs DROP COLUMN screen_res;
ALTER TABLE admin_login_logs DROP COLUMN color_depth;
ALTER TABLE admin_login_logs DROP COLUMN platform;
ALTER TABLE admin_login_logs DROP COLUMN browser_time;
ALTER TABLE admin_login_logs DROP COLUMN is_webdriver;
ALTER TABLE admin_login_logs DROP COLUMN was_pasted;
ALTER TABLE admin_login_logs DROP COLUMN keystroke_avg_iki_ms;
ALTER TABLE admin_login_logs DROP COLUMN keystroke_entropy;
ALTER TABLE admin_login_logs DROP COLUMN email_sent_at;
ALTER TABLE admin_login_logs DROP COLUMN email_latency_ms;
ALTER TABLE admin_login_logs DROP COLUMN client_origin;
ALTER TABLE admin_login_logs DROP COLUMN server_env;

-- Add CF Zero Trust specific columns
ALTER TABLE admin_login_logs ADD COLUMN cf_ray_id TEXT;
ALTER TABLE admin_login_logs ADD COLUMN cf_access_method TEXT;      -- google / github / otp
ALTER TABLE admin_login_logs ADD COLUMN cf_identity_provider TEXT;  -- full IdP descriptor
ALTER TABLE admin_login_logs ADD COLUMN cf_jwt_tail TEXT;           -- last 16 chars of JWT
ALTER TABLE admin_login_logs ADD COLUMN cf_bot_score INTEGER;       -- CF bot management score

-- Performance indexes
CREATE INDEX IF NOT EXISTS idx_login_logs_cf_method ON admin_login_logs(cf_access_method);
CREATE INDEX IF NOT EXISTS idx_login_logs_cf_ray ON admin_login_logs(cf_ray_id);
```

**Already applied** — kept here as the schema record. Re-running it is not
required and the file now lives in `database/legacy_migrations/` with the rest
of the applied history.

---

## 10. File Map

| File | Purpose |
|------|---------|
| `database/legacy_migrations/0014_create_admin_login_logs_table.sql` | Initial D1 table schema (v1) |
| `database/legacy_migrations/0015_enhance_admin_login_logs.sql` | 24 new v2 columns via ALTER TABLE |
| `database/legacy_migrations/0020_cf_zero_trust_schema.sql` | v3: drop Tier 2, add CF ZT columns (applied; carried by `migrations/0000_baseline.sql`) |
| `supabase/migrations/supabase_0001_add_cf_sub_id.sql` | Adds `cf_sub_id` to `admin_authorized_users` (executed 2026-04-27) |
| `src/lib/auth/security-logging.ts` | `SecurityLogData` interface + `logLoginAttempt()` + the alert emails (email queue, else Brevo directly) |
| `src/lib/auth/cloudflare-access.ts` | JWT verifier (`verifyZeroTrustJwt`), header extractor (`extractCFHeaders`), the method bucket (`resolveLoginMethod`, `loginMethodFromIdp`) and the get-identity lookup (`accessIdentityProvider`, 2 s) |
| `src/lib/auth/stages/assertion.ts` | Verifies the assertion and hands bootstrap the method, the tail and the get-identity lookup |
| `src/lib/auth/stages/bootstrap.ts` + `src/lib/auth/login-event.ts` | Inline `LOGIN_SUCCESS` / `LOGIN_FAILED` logging on CF ZT session bootstrap; `emitLoginEvent()` asks get-identity, after the response, when the token named no provider |
| `src/lib/dal/LoginLogRepository.ts` | Reads of the table (history, counts, probes) and its two updates: `setAlertOutcome()` and `dismissProbe()` |
| `src/pages/api/users/probes.ts` | `GET` the unauthorized-probe feed, `DELETE ?email=` dismiss one (Owner and above) |
| `src/pages/api/audit/delete-targeted.ts` | Targeted delete: `POST` previews, `DELETE` deletes (§8) |
| `src/lib/login-alerts/dispatch.ts` | One login event's row and alert email, in order: decide, write the row with its outcome, send, record the result (§7) |
| `src/lib/login-alerts/decide.ts` | Whether a sign-in is emailed and the line that says why: repeats and moves, areas, pause, the mode, failure kinds and the repeat window (pure, §7) |
| `src/lib/login-alerts/outcomes.ts` | The `alert` column's values and their labels, shared by the server and both log views |
| `src/lib/login-alerts/throttle.ts` | Earlier failures of the same account and reason, in the policy's window and the past hour (§7) |
| `src/lib/login-alerts/policy.ts` + `src/lib/login-alerts/store.ts` | The alert policy and a person's sign-in alert settings: shapes, parsing, storage, and the account's recent sign-ins the decision compares with (§7) |
| `src/lib/login-alerts/handlers.ts` + `src/pages/api/sessions/sign-in-alerts.ts` | `GET`/`POST /api/sessions/sign-in-alerts`: pause, resume, trust or forget an area (self-service, `#alerts`) |
| `src/components/admin/users/sessions/SignInAlertsCard.tsx` | The "Your alerts" tab on Security → Sessions; a link ending `#alerts` opens it |
| `src/workers/scheduled-log-sync.ts` | 5-min cron: polls CF Audit Log API, writes LOGIN_BLOCKED, D1 watermark, ray-id dedupe, alert cap (wired in `cf-entry.ts`) |
| `src/pages/api/audit/login-logs.ts` | Query API (v3 schema). A deny on `/dashboard/logs` refuses first; then `canReadSignInHistory` in `src/lib/auth/surface-guards.ts`, which the Sessions page also asks before it shows its History tab |
| `src/pages/api/audit/stats.ts` | Stats API (login metrics) |
| `src/pages/dashboard/logs/index.astro` | `canViewSecurity` PLAC gate |
| `src/components/admin/logs/LoginForensicsTab.tsx` | SecurityForensicsTable + 3-section forensic panel (mounted by `ActivityCenter.tsx`) |
| `src/pages/api/users/[id]/session-status.ts` | Session telemetry API — gated by bare `requireAuth` plus PLAC on `/dashboard/sessions`, not by a role argument, so the registry row and any per-user override decide who may call it. Returns a handle for each session (never its ID, which is the session cookie: `src/lib/auth/session-ref.ts`), whether it is the caller's own, IP, UA, geo, Ray ID, lastActiveAt; Ghost Protection at the DB boundary |
| `src/components/admin/users/sessions/SessionForensicsDrawer.tsx` | One person's sessions, opened from the Users page: device, place, address, Ray ID, when each ends by itself, and End session (through `/api/sessions/active-sessions`, `#revoke`). On the shared Dialog since 2026-10-10 |
| `src/styles/pages/audit.css` | Shared `audit-*` / `security-*` classes (no `lf-` prefix) |

**Deleted files (v3):**

- `src/pages/api/auth/magic-link.ts` — CF Access handles OTP
- `src/pages/auth/callback.astro` — CF Access handles OAuth callback
- `src/components/auth/LoginForm.tsx` — No login form (CF Access UI)
- `src/components/auth/OneTapLogin.tsx` — Google One Tap used Supabase signInWithIdToken

---

## 11. Cross-References

- **PLAC pseudo-path** `/dashboard/logs#security` → See [PLAC-AND-AUDIT.md](../architecture/plac-and-audit.md) §2.4
- **Ghost Audit Engine** (separate system) → See [PLAC-AND-AUDIT.md](../architecture/plac-and-audit.md)
- **RBAC tiers** → See [USER-MANAGEMENT.md](../features/USER-MANAGEMENT.md)
- **CF Zero Trust session lifecycle** → See [SECURITY.md](./SECURITY.md) §1
- **3-Layer Force-Kick** → See [SECURITY.md](./SECURITY.md) §5.2
- **The activity log's daily seal** (which this table does not have) → See [PLAC-AND-AUDIT.md](../architecture/plac-and-audit.md) §3.6
- **Why a sign-in without Google is urgent** → the change record (private)
- **Session Forensics Drawer** (live session telemetry) → See [USER-MANAGEMENT.md](../features/USER-MANAGEMENT.md) §6 and §11.4 (§11.3 is the CF ZT endpoint list, not the drawer)
- **Raw vs hashed IP storage across the platform** → See [RoPA.md](RoPA.md) §2.1
- **Migration plan** → the original phase plan file is no longer in the repository (2026-09-14)

## 12. Verification log

| Date | Checked | Not checked |
|---|---|---|
| 2026-12-04 | 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written) | Behaviour on the live site, live data and counts not tied to a path, symbol or address |
| 2026-10-26 | claude, scope-limited to §7's template sentences and §8's XSS line, for the shared email layout: `renderAlertEmail`, `buildSecurityAlertHtml`, `sendAlertSettingsEmail` and `sendAlertTestEmail` in `src/lib/auth/security-logging.ts` against `src/lib/email/layout.ts`; `test/login-alerts.test.ts` and the other alert tests pass | The rest of §7; the rest of the document; how each mail app draws the email |
| 2026-10-23 | claude, scope-limited to §7's without-Google row, for the per-way rules (evening): `src/lib/login-alerts/decide.ts` and `policy.ts` (`WAY_RULES`, `wayRule`); `test/login-alert-ways-in.test.ts` | The rest of the document |
| 2026-10-23 | claude, scope-limited to §7's emergency-way-in row, for the alert policy's `normalWaysIn`: `src/lib/login-alerts/decide.ts` (`otherWayIn`) and `policy.ts`; `test/login-alert-ways-in.test.ts`. Live D1 (read only): 10 of the 12 alerts emailed since 2026-10-09 were GitHub sign-ins (`queued-method`) | The rest of the document |
| 2026-10-16 | claude, the whole document after permissions items #14, #21, #36 and #37: `src/lib/auth/stages/assertion.ts`, `bootstrap.ts`, `src/lib/auth/login-event.ts`, `cloudflare-access.ts`, `security-logging.ts`, `src/lib/login-alerts/` (`dispatch.ts`, `decide.ts`, `store.ts`, `throttle.ts`, `policy.ts`, `outcomes.ts`), `src/lib/dal/LoginLogRepository.ts`, `src/workers/scheduled-log-sync.ts`, `src/pages/api/audit/login-logs.ts`, `stats.ts`, `delete-targeted.ts`, `src/pages/api/users/probes.ts`, `src/pages/api/retention/purge.ts`, `src/lib/retention-tables.ts`, `LoginForensicsTab.tsx`, `ActivityFilterBar.tsx` and `shared.tsx`, and `migrations/0000_baseline.sql`; the targeted-delete case in `test/fresh-sign-in.test.ts` read. Live D1 through the connector (read only): no sign-in since the get-identity deploy; 14 `LOGIN_FAILED` rows (13 `revocation_block_active`); every sign-in since 2026-10-10 carries a bot score. Corrected: the flow in §1.1 (get-identity, `logAndAlert`, the queue, the repeat window), §1.2's sources, `geo_location` and `cf_bot_score` (it said the score was always null), §3.1's excerpt, §4's interface, §5's gates, §6.2–§6.4 against the shipped component, §8 (the probe dismiss is a `DELETE`, the targeted delete is `DELETE` with `targetTab` and asks for a recent sign-in, the alert update, the table is not sealed) and §10 | A real get-identity answer (no sign-in yet since the deploy); the Access application's providers; whether Brevo or the queue delivered any alert; not rendered in a browser |
| 2026-10-16 | §2.2's `login_method`, `cf_identity_provider` and `alert` rows, the IdP note, §3.1's snippet, §3.2's method mapping and §7's subject line and success rows against `src/lib/auth/cloudflare-access.ts` (`accessIdentityProvider`, `loginMethodFromIdp`), `src/lib/auth/login-event.ts`, `src/lib/login-alerts/decide.ts` and `dispatch.ts`, `src/lib/login-alerts/outcomes.ts` and `src/workers/scheduled-log-sync.ts`; pinned by `test/login-method.test.ts`, `test/login-alert-decide.test.ts` and `test/login-alerts.test.ts`. The live rows read through the D1 connector (method `unknown` on 115 sign-ins since 2026-09-05, `cf_identity_provider` NULL on all). Cloudflare's documentation for get-identity and for `ctx.access` with static assets | A real get-identity answer from production (it is first seen on the next sign-in after the deploy); which providers the Access application accepts today; the rest of this document |
| 2026-10-10 | §10's rows for `SignInAlertsCard.tsx`, `login-logs.ts`, `session-status.ts` and `SessionForensicsDrawer.tsx` against those files after the Sessions rebuild, pinned by `test/sessions-console.test.ts` and `test/session-ref.test.ts` | The rest of this document; not rendered in a browser |
| 2026-10-03 | §2.2 `alert` and §7's transport against `src/lib/auth/security-logging.ts` (`postSecurityEmail`) and `src/lib/dal/EmailAuditLogRepository.ts` after v2 step 3, pinned by `test/login-alerts.test.ts` ("the queued email", the Brevo fallback); the consumer's handling read from its deployed bundle (v2 spec §9) | Whether Resend accepts the security sender; the rest of this document |
| 2026-10-03 | §7's last paragraph against `src/lib/login-alerts/handlers.ts` and `policy-handlers.ts` after v2 step 2 (the card's new options and the alert policy panel), pinned by `test/login-alert-settings.test.ts` and `test/login-alert-policy.test.ts` | The rest of this document |
| 2026-10-03 | §2.2 `alert` and `cf_jwt_tail`, §6.3, §7 and §10 against `src/lib/login-alerts/` (`decide.ts`, `dispatch.ts`, `outcomes.ts`, `store.ts`, `throttle.ts`), `src/lib/auth/security-logging.ts`, `src/workers/scheduled-log-sync.ts` and the two log views, after sign-in alerts v2 step 1 and migration `0064`; pinned by `test/login-alert-decide.test.ts`, `test/login-alerts.test.ts` and `test/migrations-replay.test.ts`. Live D1, all rows to 2026-10-03: 370 successful rows with an assertion tail held 282 distinct sign-ins (88 duplicate emails); 90 days of User-Agents were Chrome on Windows and Chrome on Android only. `0064` read back from production `sqlite_master` and `d1_migrations` after it was applied | Whether Brevo delivered each alert; the policy panel, which is step 2; the rest of this document, last re-read 2026-09-20 |
| 2026-10-03 | §7 against `src/lib/auth/security-logging.ts`, `src/lib/auth/login-event.ts`, `src/lib/auth/stages/bootstrap.ts` and `src/lib/login-alerts/` after the inline failure throttle, the local-time and subject-location changes and the per-account alert settings; pinned by `test/login-alerts.test.ts` and `test/login-alert-settings.test.ts`. Live D1, 30 days to 2026-10-03: 64 `LOGIN_SUCCESS` and 13 `LOGIN_FAILED` rows, the 13 all `revocation_block_active` for one account on one day, spread over 5 of the 15-minute windows the throttle uses | Whether Brevo delivered each alert; the rest of this document, last re-read 2026-09-20 |
| 2026-09-20 | The immutability claim, which was wrong in three places and is now stated once, in §8, with the write paths tabulated (`src/pages/api/audit/delete-targeted.ts`, `src/lib/dal/LoginLogRepository.ts`, `src/lib/retention-tables.ts`). The six `LOGIN_FAILED` reasons and the unlogged seventh refusal, re-read from `src/lib/auth/stages/bootstrap.ts`; the bootstrap order (the revocation-flag check follows the directory lookup, not precedes it); IdP attribution (`claims.idp?.type` only, absent in production); `user_agent` and the cron-path email as client-supplied; the watermark advance rules in `src/workers/scheduled-log-sync.ts`; the alert email's real contents and recipient fallback in `src/lib/auth/security-logging.ts`; the `session-status` gate; the USER-MANAGEMENT cross-reference; raw `ip_address` storage. Row counts removed rather than restated | Live row counts (the coordinator's 2026-09-19 reading was 350 rows, 0 with a bot score, 0 with a non-null `cf_identity_provider`); CF Access IdP configuration; whether a CF Access JWT carries `idp` for any provider on this plan; whether a retention purge has ever been run against this table |
| 2026-09-14 | Cron cadence and dispatch (`wrangler.toml`, `cf-entry.ts`); the CF Access audit API call, pagination, D1 watermark, ray-id dedupe and alert cap in `scheduled-log-sync.ts`; where `LOGIN_SUCCESS` / `LOGIN_FAILED` are emitted (`bootstrap.ts`, `login-event.ts`); `admin_login_logs` columns in `migrations/0000_baseline.sql` against §2.2; `SecurityLogData` against §4; the login-logs API params; the Activity Center tab order; the shipped CSS classes; Brevo in `security-logging.ts`; PLAC `/dashboard/logs#security`; every file-map path. Twenty-one corrections above. | Live row counts; Supabase migration execution dates; CF Access IdP configuration; whether retention deletes have ever run |

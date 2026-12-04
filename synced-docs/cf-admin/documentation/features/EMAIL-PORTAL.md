---
title: "Email Portal"
status: active
audience: [non-technical, ai, technical, operator, owner]
last_verified: 2026-12-04
verified_against: [code, infra]
owner: harshil
related_code:

- src/pages/dashboard/emails/[...section].astro
- src/components/admin/emails/_components/EmailPortal.tsx
- src/components/admin/emails/_components/Composer.tsx
- src/components/admin/emails/_components/BrevoTelemetryView.tsx
- src/components/admin/emails/_components/ContactsSuppressionsView.tsx
- src/components/admin/emails/_components/TemplatesManagerView.tsx
- src/components/admin/emails/_components/DraftsManagerView.tsx
- src/components/admin/emails/_components/EmailWorkspaceHeader.tsx
- src/components/admin/emails/_components/ManageSenderModal.tsx
- src/components/admin/emails/_components/DnsDiagnosticModal.tsx
- src/components/admin/emails/_components/WebhookTestModal.tsx
- src/components/admin/emails/_components/AiGeneratorModal.tsx
- src/components/admin/emails/_components/QueueLogItem.tsx
- src/components/admin/emails/atoms/SenderSelect.tsx
- src/pages/api/emails/send.ts
- src/pages/api/emails/engine.ts
- src/pages/api/emails/senders.ts
- src/pages/api/emails/suppressions.ts
- src/pages/api/emails/dns-check.ts
- src/pages/api/emails/ai-generate.ts
- src/pages/api/emails/unsubscribe.ts
- src/pages/api/emails/webhook.ts
- src/lib/dal/EmailSuppressionRepository.ts
- src/lib/email/sanitize-html.ts
- src/lib/email/unsubscribe.ts
related_docs:
- ../architecture/ARCHITECTURE.md
- ../architecture/plac-and-audit.md
- USER-MANAGEMENT.md
- DASHBOARD.md
- ../operations/OPERATIONS.md
- ../security/SECURITY.md
- ../runbooks/brevo-webhook.md
tags: [feature, email, queue, brevo, plac, rbac, suppression, deliverability]

---

# Email Portal

> **TL;DR (non-technical):** A staff screen at `/dashboard/emails` for composing and
> sending email from the hotel's own addresses — with attachments, templates, drafts,
> scheduling and a delivery board. Since 2026-09-10 it also carries a Brevo control
> room: live sending quota, per-address sender permissions, an unsubscribe
> suppression list, DNS deliverability diagnostics, and an AI HTML generator.
> Every send is role-gated, rate-limited, sanitised, suppression-filtered and audited.

> **Status:** Production Active. The §0 defect is closed: fixed in code on 2026-10-01, and migration `0061` was applied the same day (live `d1_migrations` and the `email_sender_identities` row, read 2026-10-17).
> **Surface:** `/dashboard/emails` (cf-admin)
> **Role floor:** canonical **Manager or above** (stored `admin`/`super_admin`/`owner`/`dev`) for the page and the compose path; the Brevo Engine, Suppressions, DNS and sender-management routes require canonical **Admin** — see §4
> **Last verified against live code + D1:** 2026-10-17 (Supabase last on 2026-09-19)

---

## 0. FIXED 2026-10-01 — sending was broken for Admin and Manager

> **Fix:** `send.ts`, `senders.ts` and `engine.ts` now share one loader, `src/lib/email/sender-identities.ts` (the stored row, else the same defaults), and migration `0061_email_sender_identities_seed.sql` stores the row for the first time (the five senders the page showed; booking@ and admin@ with the email API switch on). Regression tests: `test/email-sender-identities.test.ts`. The composer suppression check now covers Cc and Bcc too (§3.3). Registered Senders is also the email API's sender list: each sender has an **API** switch (turning it on needs the Email API page's `#settings`); see `EMAIL-API-ACCESS.md`. The portal's API Access tab moved to that page on 2026-10-02, and its old addresses redirect there.
>
> **Severity was P1. Verified live 2026-09-11; row still absent 2026-10-01. The description below is the record of the defect.**

**Symptom.** A canonical **Admin** or **Manager** opens the portal, picks a sender
from the dropdown, writes an email, hits Send, and receives:

```
403 — Insufficient permissions. Only OWNER and VENDOR_SUPPORT roles
      can use unmapped custom sender aliases.
```

**Root cause — an asymmetric fallback between two routes:**

| Route | Reads `email_sender_identities` from D1 | Falls back to `DEFAULT_SENDER_IDENTITIES` when empty |
|---|---|---|
| `GET /api/emails/senders` (what the **dropdown** shows) | yes | **yes** — `senders.ts:95` |
| `POST /api/emails/send` (what **enforces**) | yes | **no** — `send.ts:133-141` |

The setting has **never been written**. Verified:

```sql
SELECT COUNT(*) FROM admin_portal_settings WHERE setting_key = 'email_sender_identities';
-- 0
```

Nothing seeds it — no migration creates it, and `senders.ts` only persists on the
`create`/`update`/`delete` POST actions (`senders.ts:282,340,395`). Its GET handler
substitutes the five defaults **in memory only**.

So `send.ts` sees `identities = []`, finds no match for any address, falls into the
unmapped-alias branch, and requires `isOwnerOrVendor` — which excludes precisely the
two roles the portal is built for.

**Who is affected right now** (live `admin_authorized_users`, 2026-09-11):

| Stored role | Canonical | Level | Can send today? |
|---|---|---|---|
| `dev` × 1 | `vendor_support` | 0 | ✅ yes |
| `owner` × 1 | `owner` | 1 | ✅ yes |
| `super_admin` × 1 | **`admin`** | 2 | ❌ **blocked** |
| `admin` × 1 | **`manager`** | 3 | ❌ **blocked** |
| `staff` × 2 | `staff` | 4 | ❌ blocked by the role floor (by design) |

**2 of 6 active accounts cannot send.** The owner can, which is why this was not
caught during acceptance.

**Why the test suite passed.** `test/api-email-senders.test.ts` covers `senders.ts`
— the route that *has* the fallback. No test exercises `send.ts` against an empty
`email_sender_identities`, which is the production state. The asymmetry is the bug
and the coverage gap is its mirror image.

**Three ways to fix, cheapest first:**

1. **Seed the setting** (no deploy). One `updateSetting` write of
   `DEFAULT_SENDER_IDENTITIES`, or any sender create/update in the UI as owner.
   Unblocks immediately; leaves the asymmetry for the next fresh environment.
2. **Give `send.ts` the same fallback** (one import + one line). Makes the two
   routes agree by construction. **Recommended** — this is the actual defect.
3. **Both**, plus a regression test asserting a Manager can send with the setting
   absent. This is what closes it permanently.

*Closed 2026-10-01:* fixes 2 and 3 shipped, and `0061` stored the row (fix 1).
The sender dropdown and the send route now read the same list.

---

## 1. Context / Scope

The Email Portal is the operator surface for **outbound custom email**. It does not
handle transactional auth email (CF Access OTP, Supabase GoTrue recovery — see
[USER-MANAGEMENT.md](USER-MANAGEMENT.md)) nor the automated security alerts. Since
2026-10-03 those travel the same queue as `custom_email` from
`security@madagascarhotelags.com`, so Queue Logs lists them (`payload.source`
`security-alert`); see
[sign-in alerts v2](../specs/2026-10-03-sign-in-alerts-v2-design.md) §9.

What it covers today:

- **Compose & send** custom HTML from a verified `@madagascarhotelags.com` address,
  with CC/BCC and attachments.
- **Schedule** up to 30 days out.
- **Drafts** — per-operator, autosaved.
- **Templates** — shared, reusable subject + HTML.
- **Queue Logs** — per-message delivery timeline from the Supabase ledger.
- **Brevo Engine** *(new 2026-09-10)* — live account telemetry, quota, settings.
- **Sender management** *(new)* — per-address RBAC clearance.
- **Suppressions** *(new)* — CAN-SPAM/GDPR unsubscribe list, enforced pre-send.
- **DNS diagnostics** *(new)* — live SPF/DKIM/DMARC inspection.
- **AI generator** *(new)* — Workers AI HTML drafting.

---

## 2. Architecture

Sending is **decoupled** from the provider: cf-admin never blocks the operator on
Brevo. It sanitises, filters, writes a ledger row, enqueues, and returns.

```
 Operator (Email Portal island)
        │  POST /api/emails/send
        ▼
 cf-admin API
        ├─① sanitize HTML            (HTMLRewriter — stored-XSS backstop)
        ├─② role floor · PLAC · rate limit · recipient cap
        ├─③ SENDER CLEARANCE         (per-address minRole)   ◄── §0, fixed 2026-10-01
        ├─④ SUPPRESSION PARTITION    (drop unsubscribed, audit the drop)
        ├─⑤ INSERT email_audit_logs  (Supabase — queued|scheduled)
        └─⑥ EMAIL_QUEUE.send(job)    (Cloudflare Queue "madagascar-emails")
                      │
                      ▼
        cf-astro-email-consumer  (separate worker/repo) ──▶ Brevo
                      ▲
        Brevo webhooks ──▶ /api/emails/webhook ──▶ update delivery_events
                      ▲
        Queue Logs ─── GET /api/audit/emails?purpose=custom_email
```

Steps ① ③ and ④ are new as of 2026-09-10 and are the substantive security additions.

**Stores:**

| Store | Object | Holds |
|---|---|---|
| Supabase | `email_audit_logs` | delivery ledger (status, payload, `delivery_events`) |
| D1 | `admin_email_drafts` | per-operator drafts |
| D1 | `admin_email_templates` | **orphan.** The table still exists live, but nothing in `src/` reads or writes it — `templates.ts` constructs `EmailTemplateRepository(brevoApiKey)` and templates live in Brevo. A RULE #0.9 cleanup candidate. *Corrected 2026-09-19.* |
| D1 | `admin_email_suppression` | unsubscribe list (PK `email`) |
| D1 | `admin_portal_settings` | engine settings + sender identities |
| R2 (`IMAGES`) | `email-attachments/` | attachment blobs, private prefix |

---

## 3. What shipped 2026-09-10 (commit `5781fb8`)

46 files, +8,049/−1,373. Five new operator surfaces and four new API routes.

### 3.1 Brevo Engine / telemetry — `BrevoTelemetryView.tsx` (1,211 lines)

Live panel reading `GET /api/emails/engine`, which calls Brevo v3 for account, plan,
domains, webhooks and 30-day aggregate stats, merged with D1 engine settings. Shows
daily/monthly quota consumption, plan type, latency, and whether the figures are live
or fallback (`isLiveBrevoData`). Also hosts the branding form (§6) and the
**Webhook Test** modal (`WebhookTestModal.tsx`), which posts a synthetic event to
verify the webhook path end to end.

`POST /api/emails/engine` dispatches **five** actions: `ping`, `sync_webhook`,
`save_settings`, `test_webhook` and `update_webhook_events`. It requires canonical
Admin. *Corrected 2026-09-19: this said three.*

### 3.2 Sender management — `senders.ts` + `ManageSenderModal.tsx`

Replaces the old binary `#custom-sender` model with **per-address clearance**. Each
identity carries `{ id, name, email, minRole, active, department, isDefault }`.
`GET` merges D1 policy with live Brevo senders; `POST` supports
`create`/`update`/`delete`, all audited, all Admin+. *Corrected 2026-09-19: a
fourth `sync` action was listed here. There is none — the Brevo merge happens on
the GET.*

Guardrails verified in code: external domains rejected; the primary `info@` identity
cannot be deleted (`senders.ts`, covered by test).

The five defaults (`DEFAULT_SENDER_IDENTITIES`, `senders.ts:18`):

| Address | Department | Min role (canonical) |
|---|---|---|
| `info@` | General Support | staff |
| `booking@` | Reservations Desk | staff |
| `admin@` | Executive & Ops | **admin** |
| `team@` | Guest Care | staff |
| `billing@` | Accounts & Billing | **manager** |

> Until 2026-10-01 these existed **only in code** (§0). Migration `0061` stored them in D1
> as the `email_sender_identities` row, and `src/lib/email/sender-identities.ts` falls back to
> them only if that row is ever missing.

### 3.3 Suppressions — `suppressions.ts` + `ContactsSuppressionsView.tsx`

A real compliance control, not a UI nicety. `EmailSuppressionRepository.partition()`
splits the recipient list **before the ledger write and before the enqueue**. If
every `to` recipient is suppressed the send is refused with a clear error. Drops
are written to the audit log with the suppressed addresses in `context`.

> **Fixed 2026-10-01: To, Cc and Bcc are all partitioned now**, in one query
> (`src/pages/api/emails/send.ts`), and the queue payload carries only the allowed
> addresses. What follows is the record of the gap. *Corrected
> 2026-09-19: this section claimed "a suppressed address never reaches the queue
> at all".* `src/pages/api/emails/send.ts` partitions `to` and then puts `cc` and
> `bcc` into the queue payload unfiltered; the ledger's `payload.to` also keeps
> the original, unpartitioned list. `src/lib/schemas/email.ts` accepts both
> fields, so this is reachable from the composer. An unsubscribed address CC'd on
> a message is mailed anyway, which is the CAN-SPAM/CASL failure the mechanism
> exists to prevent. It is **latent, not active** — the suppression list has had 0
> rows since it shipped — but it should be fixed before any campaign use.
> Logged in `../MAINTENANCE.md` (private).

Table `admin_email_suppression`: `email` (PK), `reason` (default `unsubscribe`),
`source` (default `one_click`), `actor_email`, `ip_hash`, `created_at`.
Live row count on 2026-09-11: **0** — the list works but nobody has unsubscribed yet.

Fed by `/api/emails/unsubscribe` (RFC 8058 one-click, added 2026-07-26 in `06d71af`)
and by manual add/remove in the UI. `buildUnsubscribeHeaders` attaches
`List-Unsubscribe` and `List-Unsubscribe-Post` to every send.

### 3.4 DNS deliverability — `dns-check.ts` + `DnsDiagnosticModal.tsx`

Live DNS-over-HTTPS queries against Cloudflare `1.1.1.1`, cross-referenced with
Brevo's domain-verification telemetry. Inspects SPF, DKIM and DMARC and reports what
is missing. Genuinely useful — deliverability failures are otherwise invisible until
mail starts landing in spam.

### 3.5 AI generator — `ai-generate.ts` + `AiGeneratorModal.tsx`

Cloudflare Workers AI (`env.AI.run`) drafts raw HTML email bodies into the composer.
The `#ai-generate` PLAC anchor ("Design emails with AI") is checked by the screen and,
since 2026-10-15, by `ai-generate.ts` too — see the table in §4. Has its own quota route
(`ai-quota.ts`).

### 3.6 Workspace redesign

`EmailPortal.tsx` was restructured (−334/+334 net churn) into a workspace shell with
`EmailWorkspaceHeader`, and the tab bodies split into `TemplatesManagerView`,
`DraftsManagerView` and `QueueLogItem`. `QueueTracker` shrank by ~50% as its row
rendering moved to `QueueLogItem`.

---

## 4. Access control — RBAC + PLAC

Two engines — an RBAC role floor, then Page-Level Access Control with fragment
sub-capabilities. Each capability defaults to **granted** unless an explicit deny
exists; **deny always wins**. The page resolves them once and passes a
`permissions` object to the island. The model, the resolution order and the
bypass rules are owned by
[`../architecture/PERMISSIONS-SYSTEM.md`](../architecture/PERMISSIONS-SYSTEM.md);
[`plac-and-audit.md`](../architecture/plac-and-audit.md) covers the audit side.
What follows is only which anchors this page defines and which of them the server
actually checks.

**All ten anchors, with the `required_role` actually stored in D1** (queried live
2026-09-11; shown in stored vocabulary with the canonical name in brackets). The
last column was added 2026-09-19 after grepping every route under
`src/pages/api/emails/` for the anchor string, when three of the ten were UI-only; since
2026-10-15 only `#preview` is, because it has nothing on the server to check.
`test/action-keys-enforced.test.ts` fails if a check leaves its route.

| Capability | `required_role` in D1 | Grants | Server-enforced? |
|---|---|---|---|
| `/dashboard/emails` | `admin` [manager] | See the portal; read drafts and templates | yes — every route |
| `…#compose` | `admin` [manager] | Send email | yes (`send.ts`) |
| `…#attachments` | `admin` [manager] | Attach files | yes (`send.ts`, `attachments.ts`) |
| `…#templates` | `admin` [manager] | Create/update/delete shared templates | yes since 2026-10-15 (`templates.ts` POST, PUT and DELETE; listing stays on the page key, because writing an email picks from the list) |
| `…#ai-generate` | `admin` [manager] | AI HTML drafting | yes since 2026-10-15 (`ai-generate.ts`; until then it checked the page key twice) |
| `…#preview` | `admin` [manager] | Preview and send a test copy to self | **no, by design** — the preview is drawn in the browser, and a test send is an ordinary `send.ts` call under `#compose` |
| `…#contacts` | `admin` [manager] | Recent-recipient autocomplete | yes (`contacts.ts`) |
| `…#bulk-send` | `super_admin` [admin] | More than one recipient per message | yes (`send.ts`) |
| `…#custom-sender` | `owner` | Unmapped alias (see §0) | yes (`send.ts`) |
| `…#queue-logs` | `owner` | Delivery-queue timeline | yes (`audit/emails.ts`) |

> *Corrected 2026-09-19, closed 2026-10-15.* This section used to say "the page
> resolves them once and passes a `permissions` object to the island; **every API
> route re-checks independently**". Until 2026-10-15 the second half was not true:
> denying an operator `#templates` or `#ai-generate` hid the control and nothing
> more. This was the same class of gap as **D-5** in
> `../MAINTENANCE.md` (private) (a hash key is not a path descendant, so
> a page-key check never covers a fragment). Both routes now check the page key and
> then the anchor, deny-only like the rest of this page.

**Sender clearance is a second, independent layer.** Even with `#compose`, the
`from` address must satisfy that identity's `minRole` (`send.ts:150-165`). An
unmapped address additionally requires `isOwnerOrVendor` **and** `#custom-sender`.

**Bypasses.** `owner` and `vendor_support` bypass the per-hour rate limit, the
recipient cap **and every PLAC deny on this page** — `requirePageAccess()` returns
immediately for those two roles (`src/lib/auth/guard.ts`), which is ADR-0002
answer 2, not an oversight. They do not bypass sanitisation or suppression.
*Corrected 2026-09-19: this said they do **not** bypass PLAC denies. They bypass
all of them, so every anchor above binds canonical Admin and below.* The model
itself is owned by
[`../architecture/PERMISSIONS-SYSTEM.md`](../architecture/PERMISSIONS-SYSTEM.md).

**The portal's role floor is not uniform.** The page and the compose path admit
canonical **Manager**, but `engine.ts`, `suppressions.ts`, `dns-check.ts` and the
`senders.ts` POST all require `isAdminOrAbove`. A Manager therefore sees the Brevo
Engine, Suppressions and DNS tabs and gets a 403 from each. *Added 2026-09-19.*

---

## 5. Send pipeline — exact order

`POST /api/emails/send`, first failure wins:

| # | Check | Failure |
|---|---|---|
| 1 | `requireAuth` | 401 |
| 2 | `isAdmin` role floor (manager+) | 403 |
| 3 | PLAC `#compose` | 403 |
| 4 | Rate limit 10/hour/user (a D1 counter row since 2026-10-04, Upstash before; owner+vendor bypass) | 429 + `X-RateLimit-*` |
| 5 | `DB` and `EMAIL_QUEUE` bindings | 500 |
| 6 | Zod `sendEmailSchema` | 400 |
| 7 | **HTML sanitisation** (`sanitizeEmailHtml`, HTMLRewriter) | — rewrites, never rejects |
| 8 | ≥1 recipient | 400 |
| 9 | Recipient cap (`custom_email_max_recipients`, live value **10**) | 400 |
| 10 | `#bulk-send` if >1 recipient | 403 |
| 11 | Domain must be `@madagascarhotelags.com` | 400 |
| 12 | **Sender clearance** by `minRole`, else owner/vendor + `#custom-sender` | 403 |
| 13 | `#attachments`; cumulative size ≤ **25 MB** | 403 / 400 |
| 14 | Schedule window: future, ≤30 days | 400 |
| 15 | **Suppression partition** of To, Cc and Bcc (§3.3); all To suppressed → refuse | 400 |
| 16 | Ledger insert → enqueue with Sentry trace headers → Ghost Audit | — |

**Why sanitisation matters.** Templates and drafts are shared across operators of
differing privilege, so a lower-privileged author could otherwise plant active markup
that executes in a reviewer's browser. DOMPurify/jsdom crash workerd, so this uses
Workers-native `HTMLRewriter`.

---

## 6. Engine settings — what is real and what is not

`engine.ts` reads `brevo_api_key` plus **ten** engine settings. Of those ten, only
**one** exists in D1 (verified 2026-09-11, re-verified 2026-09-19 and 2026-10-17); the other nine
fall back to hardcoded defaults on every request. `email_sender_identities` is
listed below because it was the §0 defect, but note that **`engine.ts` never reads
it** — only `senders.ts` and `send.ts` do. *Corrected 2026-09-19: this said
`engine.ts` reads eleven settings including that one.*

| Setting | In D1? | Default in code | Consumed by the send path? |
|---|---|---|---|
| `custom_email_max_recipients` | ✅ `10` | 10 in both, from `src/lib/configuration.ts` (since 2026-10-10) | **yes** — changed on the Configuration page, not here |
| `email_sender_identities` *(not read by `engine.ts`)* | ✅ since `0061` (2026-10-01) | the five defaults (`src/lib/email/sender-identities.ts`) | **yes** |
| `brevo_daily_limit` | ❌ | 300 | no — display only |
| `brevo_monthly_limit` | ❌ | 9000 | no — display only |
| `brevo_track_opens` | ❌ | true | no |
| `brevo_track_clicks` | ❌ | true | no |
| `email_logo_url` | ❌ | site logo URL | no |
| `email_brand_color` | ❌ | `#3b82f6` | no |
| `email_footer_address` | ❌ | hardcoded street address | no |
| `email_support_phone` | ❌ | empty (the placeholder was removed 2026-10-10) | no |
| `email_reply_to` | ❌ | `info@…` | no |

Three honest observations:

1. **The branding panel persists settings nothing reads.** `email_logo_url`,
   `email_brand_color`, `email_footer_address`, `email_support_phone` and
   `email_reply_to` are written by `save_settings` and read back into the form — but
   `send.ts` reads only `custom_email_max_recipients` and `email_sender_identities`,
   and the queue payload does not carry them. The panel is **configured but not
   wired**. No customer has ever seen these values.
2. **`+52 (449) 123-4567` is a placeholder, and it is still reachable.** Harmless
   in customer mail today precisely because of (1), but it must not be wired up
   as-is (RULE #0.5). *Updated 2026-09-19 — MAINTENANCE item **E-8**:* on
   2026-09-16 `4cefa2b` removed the client-side fallback and added a "Saved, but
   not yet applied to outgoing email" notice. That is a partial fix only.
   *Updated 2026-10-10:* `engine.ts` no longer substitutes the placeholder (an
   absent setting reads as empty), so pressing Save no longer stores the invented
   number. `LiveEmailPreviewPane.tsx` still hard-codes it into the operator's email
   preview.
3. ~~**The recipient-cap defaults disagree**~~ — *fixed 2026-10-10:* `send.ts` and
   `engine.ts` both read the limit through `configNumber` in `src/lib/configuration.ts`
   (default 10, range 1 to 500). The limit moved to the Configuration page, under its own
   permission `/dashboard/configuration#email-limit`; this page shows it read-only with a link,
   and `save_settings` now saves only the engine form's own nine keys, each at most 500
   characters.

**`brevo_api_key` is a dead read.** Six routes do
`settingsRepo.getSetting('brevo_api_key')` as a fallback to `env.BREVO_API_KEY`, but
nothing ever writes it (the allow-list that named the writable keys was deleted on
2026-10-10 with the generic settings route). `getSetting` is
ungated, so each of those is a real D1 query that always returns `NULL` — six
wasted reads per portal interaction. (Also worth noting: a provider secret in a
settings table would be an anti-pattern; ROADMAP chunk 12 explicitly plans to move
credentials out of that table. The good news is nothing puts it there today.)

---

## 7. Usage allowance and scale

**Provider ceiling.** Brevo's free plan allows **300 emails/day** (~9,000/month),
which the code's defaults mirror exactly. The count resets daily and does not roll
over. Paid tiers start around **$9/month** (Starter, 5k emails/month).

**Platform ceilings, and which binds first:**

| Limit | Value | Binds at |
|---|---|---|
| Per-user send rate | 10/hour (owner/vendor exempt) | 240/day/user in theory |
| Recipients per message | 10 (D1 setting) | — |
| Attachment size | 25 MB cumulative per message | — |
| Brevo free plan | **300/day** | **the real ceiling** |
| Cloudflare Queue | **10,000 operations/day** per account, 24 h max retention (Workers Free) | ~3,300 messages/day shared across `EMAIL_QUEUE`, `SYNC_QUEUE` and cf-astro's producer — still not binding. *Corrected 2026-09-19: this said "1M ops/month free · ~33k/day".* |
| D1 rows written | 100k/day free | not binding |

With 6 active accounts, the **provider's 300/day is the binding constraint**, and
only if all six sent ~50 messages daily. Actual volume is far below this: the portal
is used for occasional operator correspondence, not campaigns.

**What would change the picture.** Bulk sending to a guest list — a seasonal
promotion to a few hundred contacts — would hit 300/day immediately. That is the
trigger to move to Starter, not a code change.

---

## 8. Where it is used today, and what it is for next

**Current, verified from the live ledger and settings:**

- Operator-to-guest correspondence from `info@` / `booking@` (ad-hoc, low volume).
- Manual follow-up on bookings, alongside the automated booking confirmations that
  run through the *same* queue but a *different* producer (cf-astro).
- Delivery troubleshooting — Queue Logs is the only place a human can see whether a
  given message actually landed.

**Realistic next uses, in the order they would pay off:**

1. **Wire the branding settings** (§6) so templates inherit logo/colour/footer
   centrally instead of each author pasting markup. Highest value per hour of work.
2. **Seasonal guest campaigns** — needs the suppression list (already built) plus a
   paid Brevo tier and a recipient-cap raise.
3. **Template-driven operational mail** — vaccination reminders, pickup reminders.
   The scheduling and template machinery already exist; only the trigger is missing.
4. **Feeding the AI generator from booking context** so a follow-up drafts itself.

---

## 9. Standalone commercial assessment (honest)

The owner asked what this would be worth sold separately. Assessed 2026-09-11 against
what the code actually does.

**What it is.** An operator console layered over a third-party ESP, with RBAC,
per-address sender clearance, audit, suppression and deliverability diagnostics. It
is **not** an ESP, not a marketing-automation platform, and not a campaign builder.

**Honest market position.** As a *standalone SaaS product this is weak.* It sends
through Brevo, so a buyer already paying Brevo gets a console from Brevo. The market
for "a nicer front-end to someone else's ESP" is thin, and the incumbents
(Postmark ~$15/mo, SendGrid, Mailgun) bundle their own dashboards free.

**Where the real value is.** The parts a generic ESP dashboard does *not* give you:

- per-address sender clearance tied to an org's own role model;
- PLAC sub-capabilities, so "can send" and "can send as billing@" are separable;
- every send audited into the same ledger as the rest of the admin platform;
- suppression enforced *server-side before enqueue*, not trusted to the provider;
- deliverability diagnostics in the same screen as sending.

That is integration value, and it only exists **inside** a larger admin platform.

**What to charge — three honest framings:**

| Framing | Realistic price | Reasoning |
|---|---|---|
| **Module in the existing platform** | **$15–40/mo per tenant** | Fits beside the Velox tiers ($59/$149/$299/$499). Defensible as an add-on; not defensible as a standalone line item. |
| **One-off client build** | **$6,000–12,000** | ~8,000 lines with genuine security work (sanitisation, suppression, RBAC, audit). At $75–120/hr that is 60–110 hours, which is about right for a careful build plus tests. |
| **Standalone SaaS** | **don't** | Undifferentiated against the ESPs' own consoles; you would be reselling Brevo with extra steps and owning the support burden. |

**How well does it actually do the job?** Mixed, and worth saying plainly:

- **Strong:** the security model. Sanitisation, pre-enqueue suppression, per-address
  clearance and full audit are better than most in-house email consoles.
- **Strong:** decoupling. A Brevo outage delays delivery; it never breaks the UI.
- **Weak:** the settings layer is largely decorative (§6) — ten of eleven settings
  either aren't stored or aren't read.
- **Weak:** test coverage. One test file for four new routes; the §0 defect shipped
  green because the untested route is the one that enforces.
- **Blocking (as assessed 2026-09-11; fixed 2026-10-01):** the §0 defect. A product
  that four of six roles cannot use is not shippable to a third party as-is.

**Verdict.** Keep it as a platform module. Fix §0 and wire §6 before it is ever
demonstrated to a paying client.

---

## 10. Operational notes

- **Success toast means *enqueued*, not *delivered*.** Confirm in Queue Logs.
- **A double-submit from the composer is deduplicated; an API caller's is not.**
  *Corrected 2026-09-19 — this said "No send idempotency. Each POST mints a fresh
  `trackingId`; a double-submit enqueues twice. Tracked in MAINTENANCE.md", and
  MAINTENANCE has no such item.* The composer mints one `trackingId` per compose
  session (`useEmailPortalState.ts`) and sends it with the request; `send.ts` uses
  it as the ledger primary key and returns success on a `23505` unique violation,
  so the second submit is swallowed rather than enqueued. Only a caller that omits
  `trackingId` gets a fresh one per POST and is therefore unprotected.
- **A scheduled send cannot be cancelled from the portal.** `POST /api/emails/cancel`
  was never built; the claim was removed 2026-09-02.
- **Attachments are private.** Stored under a private R2 prefix, resolved server-side
  by the consumer. The portal stores the key, never a public URL.
- **There is no orphan sweep for attachments.** *Corrected 2026-09-19 — this said
  the Sunday R2 cleanup "garbage-collects `email-attachments/` against
  `cms_content`, active drafts and the ledger".* It does the opposite:
  the cleanup in `src/workers/scheduled-asset-cleanup.ts` lists only the
  portal's photo folders (`DELETABLE_PREFIXES`, `src/lib/content/photos.ts`), so
  `email-attachments/` is **always excluded** from deletion, deliberately, because the DB reference queries may be incomplete if
  Supabase is down. Orphaned attachment blobs therefore accumulate indefinitely.
  Tracked as **E-1** in `../MAINTENANCE.md` (private).
- **Server errors reach Sentry via `@sentry/cloudflare`** (`withSentry` in
  `cf-entry.ts`). `@sentry/astro`'s server SDK is a silent no-op in workerd.

### Schema and migrations

`5781fb8` added **zero migrations** — the feature reuses existing tables, which is
RULE #0.9 working as intended. Two standing items, both predating it:

- `migrations/0008_email_suppression.sql` (authored 2026-07-26, applied 2026-08-04)
  sits in cf-admin's series at a number **RULE #0.7b assigns to cf-astro** (which
  owns `0001`–`0032`; cf-admin owns `0033`+). The live `d1_migrations` ledger now
  carries three different files numbered `0008`. It is already inside the "26
  duplicate numbers" main.md records, and because the ledger keys on *filename* all
  three applied correctly — so this is untidy, not broken. **Do not renumber an
  applied migration.**
- That migration **now has a row** in
  [`../reference/schema-change-ledger.md`](../reference/schema-change-ledger.md),
  recorded as applied 2026-08-04 with the date taken from `d1_migrations`.
  *Corrected 2026-09-19: this section said the absence of a row was correct
  because the ledger "only tracks changes from 2026-08-12 forward and is
  deliberately not backfilled". The ledger was backfilled on 2026-09-15 and does
  record `0008`.* (An earlier draft called the migration a RULE #0.7 violation. It
  is not — the number collision is untidy, not broken, and an applied migration is
  never renumbered.)

---

## 11. Verification log

| Date | Checked by | Method | Result |
|------------|-----------|-------------------------------|------------------------|
| 2026-12-04 | claude | 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written); the attachments note corrected: the cleanup's `PROTECTED_PREFIXES` became the `DELETABLE_PREFIXES` allow-list (`src/lib/content/photos.ts`) | Passed. Behaviour on the live site, live data and counts not tied to a path, symbol or address not checked |
| 2026-11-13 | claude | Re-read `engine.ts` `save_settings` | The engine settings are saved in one D1 batch (`PortalSettingsRepository.updateSettings`), all or none, and a failed save answers 500 instead of reporting success (record (private)). Nothing else re-checked |
| 2026-10-17 | claude | Re-read against `send.ts` (suppression of To, Cc and Bcc; pipeline order), `engine.ts` (five actions), `src/lib/email/sender-identities.ts`, the `brevo_api_key` reads; live D1 (connector): `0061` applied 2026-10-01 02:53 UTC, `email_sender_identities` stored, the nine branding and limit keys still absent, `admin_email_templates` still read by nothing | Closed §0 and §3.3, which still read as open; §5 step 15 and §6 updated. Not re-checked: Supabase, Brevo plan prices, §7 to §9's figures |
| 2026-10-15 | claude | §3.5 and §4 only, against `src/pages/api/emails/ai-generate.ts`, `templates.ts` and `test/action-keys-enforced.test.ts` | `#ai-generate` and `#templates` are now checked on the server; `#preview` stays screen-only by design; nothing else re-checked |
| 2026-10-10 | claude | §6 only, against `src/pages/api/emails/engine.ts`, `send.ts`, `src/lib/configuration.ts` and `test/api-configuration.test.ts` | The recipient limit reads one default (10) in both routes and is changed on the Configuration page; `save_settings` takes nine keys; the placeholder phone is gone from `engine.ts`; nothing else re-checked |
| 2026-10-07 | claude | The send pipeline's step 4 only, against `src/pages/api/emails/send.ts` (`getRateLimiter({ requests: 10, window: '1 h' }, 'custom-emails')`) and `src/lib/ratelimit.ts` | 10 an hour per user, now a D1 counter row (since 2026-10-04); nothing else re-checked |
| 2026-10-03 | claude | §1 only, against `src/lib/auth/security-logging.ts` | Security alerts now share the queue and Queue Logs; nothing else re-checked |
| 2026-09-19 | claude | Re-grepped every `src/pages/api/emails/` route for its PLAC anchors and role floors; re-read `send.ts` end to end; live D1 re-check of `email_sender_identities` and `custom_email_max_recipients` | §0 defect **still live** (no `email_sender_identities` row). Corrections: owner/vendor **do** bypass every PLAC deny; `#templates`/`#ai-generate`/`#preview` are not server-enforced; `cc`/`bcc` escape the suppression partition; attachments are never swept; the composer *is* idempotent; `0008` **is** in the schema ledger; engine actions 5 not 3; senders POST has no `sync`; queue free tier is 10k ops/day; `admin_email_templates` is orphaned; E-8's fix is partial |
| 2026-06-07 | claude | code read | pass — schema-provisioning gap noted |
| 2026-06-07 | claude | deep UI + backend review | corrected sender-IP wording; added ledger detail |
| 2026-06-07 | claude | mobile-first redesign | bottom tab bar, `MobileComposer`, autosave, `#preview`/`#contacts` |
| 2026-09-11 | claude | full re-audit of `5781fb8` — read all 4 new API routes + `send.ts`; live D1 (`admin_portal_settings`, `admin_pages`, `admin_email_*`, `d1_migrations`); live Supabase (`admin_authorized_users`) | **P1 defect found (§0)**: `email_sender_identities` absent from D1; `senders.ts` falls back, `send.ts` does not → canonical Admin and Manager get 403 on every send. 2 of 6 active accounts blocked |
| 2026-09-11 | claude | `SELECT` over the 11 engine settings | only `custom_email_max_recipients` exists; 10 fall back to code defaults; 5 branding settings are written but read by nothing in the send path (§6) |
| 2026-09-11 | claude | `grep` for `brevo_api_key` readers/writers + `KNOWN_SETTING_KEYS` | 6 reads, 0 writes, not a known key — a dead D1 read on every portal interaction |
| 2026-09-11 | claude | `admin_pages` query | 10 PLAC anchors live, incl. new `#ai-generate`; `required_role` recorded in §4 |
| 2026-09-11 | claude | `git show --stat 5781fb8`; `d1_migrations` query; ledger scope note | 0 migrations in the commit — RULE #0.9 reuse working as intended. `0008_email_suppression.sql` applied 2026-08-04; its absence from the schema-change ledger is **correct** (that ledger starts 2026-08-12 and is not backfilled), and its number collides with cf-astro's series but is already inside the 26 duplicates main.md records |
| 2026-09-11 | claude | Brevo plan limits cross-checked against vendor pricing pages | 300/day, ~9,000/month free — code defaults are accurate, not invented |

---

## 12. Related

- [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) — Lean Edge stack, request lifecycle
- [plac-and-audit.md](../architecture/plac-and-audit.md) — PLAC + Ghost Audit
- [USER-MANAGEMENT.md](USER-MANAGEMENT.md) — RBAC hierarchy, role vocabulary
- [DASHBOARD.md](DASHBOARD.md) — Email Queue health widget
- [OPERATIONS.md](../operations/OPERATIONS.md) — bindings, queue, secrets registry
- [brevo-webhook.md](../runbooks/brevo-webhook.md) — webhook verification runbook
- [SECURITY.md](../security/SECURITY.md) — CSRF, session model

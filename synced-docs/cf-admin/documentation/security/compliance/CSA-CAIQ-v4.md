---

title: "CSA STAR Level 1 — CAIQ v4.0.3 (cf-admin-madagascar)"
status: active
audience: [technical, operator, owner]
last_verified: 2026-12-04
verified_against: [code, config, mcp]
owner: harshil
related_docs: [ASVS-L2.md, SOC2-TSC-mapping.md, ../SECURITY.md]
tags: [compliance, csa, star, caiq, self-attestation]
---

# CSA STAR Level 1 — Consensus Assessments Initiative Questionnaire (CAIQ v4.0.3)

> **TL;DR:** This is our answered CSA CAIQ v4.0.3 questionnaire, ready for
> submission to the free CSA STAR Level 1 registry
> (<https://cloudsecurityalliance.org/star/registry/>) **once its answers are
> re-keyed to the official question IDs — see *Submission format*.** Every
> answer is traceable to code, config, or an operator runbook. Registry listing
> is a strong enterprise-buyer trust signal at $0 cost. Nothing here has been
> submitted: every box in the checklist at the end is still unticked.

## Submission format

CSA publishes CAIQ as a spreadsheet with columns `Question ID | Question |
Response (Yes/No/NA) | Notes`. This Markdown file mirrors that *structure*.

> **Read before submitting (added 2026-09-19).** The row keys below —
> `A&A-01`, `AIS-02`, `LOG-02` … — are CCM v4.0 **control-domain** identifiers,
> not CAIQ v4.0.3 **question** IDs. A real CAIQ question ID takes the form
> `A&A-01.1` / `AIS-04.3`, one per assertion, and there are far more of them
> than there are rows here. This file is therefore a **CAIQ-aligned
> self-questionnaire**: the answers are real and traceable, but they must be
> mapped onto the official v4.0.3 question IDs before anything is uploaded to
> the STAR registry. That mapping step is in the submission checklist at the
> end. Do not describe the file as "copy-paste ready" — the previous wording
> promised something it cannot deliver.

## Applicability

- **Provider:** Madagascar Hotel (mascotasmadagascar-cmd)
- **Service under attestation:** `cf-admin-madagascar` (private admin dashboard)
- **Deployment model:** Public cloud (Cloudflare Workers), single-tenant
- **Service model:** Software-as-a-Service (SaaS) — first-party, not resold
- **Cloud provider(s) leveraged:** Cloudflare (Workers, D1, KV, R2, Queues,
  Access, Analytics Engine), Supabase (Postgres — GoTrue auth retired, see `SECURITY.md` §1), Upstash (Redis; cf-astro and cf-chatbot only, cf-admin left it on 2026-10-04),
  Sentry (error tracking), Brevo (email). **The authoritative sub-processor list
  is `documentation/security/RoPA.md` §3**, which owns the count; the five named here
  are the platform dependencies, not the Art. 28 list.

## Domain answers

Rows use `Q ID | Q | Answer | Evidence`. `CCM v4.0` domain codes are the
CSA-canonical column headers.

### A&A — Audit & Assurance

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| A&A-01 | Are audit and assurance policies established? | Yes | `RULESAd.md` §9 + `documentation/security/reviews/` dated review cadence. |
| A&A-02 | Are independent audits performed? | Partial | Internal deep reviews on a quarterly cadence (see GRC-03 — this row said "monthly"; corrected 2026-09-14); external audit not yet engaged. |
| A&A-03 | Is a risk-based audit plan documented? | Yes | `MAINTENANCE.md` + `../../records/reviews/2026-07-05-comprehensive-codebase-and-system-review.md`. |
| A&A-04 | Are audit findings tracked to resolution? | Yes | `MAINTENANCE.md` open-items table with severity + status. |
| A&A-05 | Are audit reports made available to customers? | Partial | **Corrected 2026-09-19 — these self-assessments are published, not "on request".** `.github/workflows/sync-docs.yml` copies every `.md` under `documentation/` to a public repository except the excluded prefixes (`program/`, `records/`, `commercial/`, `MAINTENANCE.md` and five named files); `security/compliance/**` is not excluded, so this file, `SOC2-TSC-mapping.md` and `ASVS-L2.md` are readable by anyone. The source repository `cf-admin-madagascar` is separately **private**, which remains true. No third-party audit report exists to share. *(The 2026-07-29 correction that replaced "Public repo" with "on request" over-corrected.)* |
| A&A-06 | Is a self-attestation available? | Yes | This document + `ASVS-L2.md` + `SOC2-TSC-mapping.md`. |

### AIS — Application & Interface Security

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| AIS-01 | Are SSDLC / secure coding standards enforced? | Yes | `documentation/reference/coding-standards.md`, `RULESAd.md` §9.0 CI-enforced rules, `scripts/rules_check.py`. |
| AIS-02 | Is app-level authentication multi-factor? | **Partial** | **Corrected 2026-09-19 — "Yes" was not defensible.** Cloudflare Zero Trust is the only login path (Supabase Auth was retired — `SECURITY.md` §1, ASVS 2.1.1), and its Access application accepts three identity providers: Google, GitHub and **One-Time PIN**. Google and GitHub accounts may carry MFA, but that is the user's setting at those providers and we neither enforce nor evidence it; One-Time PIN is a single emailed code and is single-factor by construction. Making this a "Yes" requires an Access policy that requires MFA (or dropping the OTP provider) and a screenshot of it. See `ASVS-L2.md` 2.2.3. |
| AIS-03 | Are inputs validated at every boundary? | Yes | Zod schemas at every API handler. |
| AIS-04 | Is output encoded to prevent injection? | Yes | Preact/Astro auto-escape; `src/lib/email/sanitize-html.ts` HTMLRewriter sanitizer. |
| AIS-05 | Is CSRF protection in place for state-changing ops? | Yes | `src/lib/csrf.ts::validateCsrf()` on all mutation methods. |
| AIS-06 | Are dependencies scanned for vulnerabilities? | Yes | `npm audit --omit=dev --audit-level=high`, gated by `scripts/audit_gate.py`, in `npm run verify` before every push and in `quality.yml` weekly, on pull requests and by hand (it left the push on 2026-10-18), which fails the build on any undocumented high/critical advisory **and** on an expired exception. Blocking since **2026-07-25**; before that date the step was suffixed `|| true` and could not fail. Date added 2026-07-29. |
| AIS-07 | Are APIs protected by strong authentication + rate limiting? | Yes | `requireAuth()` + per-route rate limits (`src/lib/ratelimit.ts`): Cloudflare's Workers Rate Limiting binding for one-minute limits, D1 counter rows for hour and day limits. *(Corrected 2026-10-07: Upstash Redis until 2026-10-04.)* |

### BCR — Business Continuity Management & Operational Resilience

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| BCR-01 | Is a BC/DR plan in place? | Partial | Cloudflare edge redundancy + Supabase point-in-time backups provide baseline recovery. Procedures are written in `documentation/runbooks/disaster-recovery.md`, which states plainly that **they have never been executed** and that its RTO/RPO figures are vendor estimates, not measurements. No formal business-continuity plan exists. Corrected 2026-07-29 — the prior answer cited `architecture/ARCHITECTURE.md`, which contains no BC/DR content. |
| BCR-02 | Are BC/DR tests conducted? | Partial | **Updated 2026-10-17.** The cf-admin `backups.yml` drill described here on 2026-09-19 never succeeded and was deleted on 2026-09-27. Backups now run in the cf-backup repository's engine (`secondary-pipeline.yml`), which restores every export into a scratch database and checks it against the source before archiving it; `backup_runs` records 19 successful backups between 2026-09-26 and 2026-10-14 (read 2026-10-17). Full restore tests on a separate server started on 2026-10-08 ([plan of record 15](../../program/cf-backup/15-restore-tests.md)). **Not yet evidenced:** a rehearsed recovery of the production services themselves, so the RTO figures in the [disaster-recovery runbook](../../runbooks/disaster-recovery.md) are still estimates. Sentry still covers degraded-state alerting. |
| BCR-03 | Are backups encrypted and tested? | Partial | **Updated 2026-10-17.** cf-backup encrypts every archive with `age` before it reaches R2, and each run restore-verifies every store before archiving it (BCR-02). The Supabase organisation is on the **free** plan, so the dashboard "Backups → Restore" path does not exist for this project; restores come from cf-backup's archives ([disaster-recovery runbook](../../runbooks/disaster-recovery.md)). Still Partial because no production recovery has been rehearsed end to end. Corrected 2026-07-29 — the prior answer was "Yes … tested". |
| BCR-04 | Are systems monitored for outages? | Yes | Sentry error tracking + Cloudflare native monitoring + `/api/health` endpoint. |
| BCR-05 | Is capacity monitored? | Yes | KV budget monitoring (`documentation/architecture/KV-RESILIENCE.md`); free-tier limits documented in `documentation/operations/OPERATIONS.md`. |
| BCR-06 | Are dependencies mapped for continuity? | Partial | Runtime dependencies are enumerated in `package.json` and a CycloneDX SBOM is produced on every CI run. Sub-processors are listed in `documentation/security/RoPA.md`. Cloudflare bindings are registered in `wrangler.toml` and `documentation/operations/OPERATIONS.md` §1, which was rebuilt from config on 2026-08-13 and is now complete (it had been missing `SYNC_QUEUE`, both DLQs, both service bindings and the AI binding). No continuity-specific dependency mapping (single points of failure, provider exit paths) exists; `compliance/ISO-27017-27018.md` records the missing provider exit plan as an open gap. Corrected 2026-07-29 — the prior answer cited `architecture/ARCHITECTURE.md`, which enumerates neither dependencies nor service bindings. |

### CCC — Change Control & Configuration Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| CCC-01 | Are changes tested before production? | Yes | **Updated 2026-11-03.** Before every push, which is a deploy: `npm run verify` (rules, docs check, markdownlint, a11y, audit gate, secret scan, gate self-tests, typecheck, ratchet/ESLint, vitest; `scripts/lib/verify-runner.mjs`). Nothing on GitHub enforces that it was run. Since 2026-10-18 CI runs weekly, on pull requests and by hand, not on push: `quality.yml` (unified — secret scan, compliance rules, a11y, docs check, markdownlint, audit gate, types:check, typecheck, ratchet/ESLint, gate self-tests, vitest, build, SBOM). No branch protection — see CCC-02. *(Consolidated 2026-09-22: `security.yml` and `docs-quality.yml` merged into `quality.yml` — same gates, one runner. See `records/reports/2026-09-22-ci-workflow-consolidation.md`. Corrected 2026-09-14: this row claimed "per-branch protection".)* |
| CCC-02 | Is a change-approval process documented? | **Partial** | **Corrected 2026-08-13 — there is no PR-review requirement.** `RULESAd.md` §12 mandates the opposite: *"DO NOT create new branches. ALWAYS push directly to `origin main`"*, with no branch protection. The real, documented gate is automated and pre-push: `npm run verify` (typecheck, ratchet/ESLint, the full vitest suite, gate self-tests, `rules_check`, `docs_check`, markdownlint, `a11y_check`, `audit_gate`), and CI re-runs the same guards on `main`. *(2026-09-19: the exact test count — "855 as of 2026-09-14" — was dropped. A number that changes with the next commit and cannot be re-derived by the reader is not evidence.)* *Corrected 2026-08-23:* this row also cited a monorepo-root checklist script that is not part of this repository. That is a genuine change control, but it is a **machine** approval, not a second pair of human eyes. `SOC2-TSC-mapping.md` CC8.1 states this correctly and was contradicted by this row. |
| CCC-03 | Are unauthorized changes detected? | Partial | Git history; Cloudflare Worker version history; Workers Builds deploys only from `main`. There is **no** branch protection (CCC-02), so force-push is not prevented. *(Corrected 2026-09-14.)* |
| CCC-04 | Is configuration baseline maintained? | Yes | `wrangler.toml` + `documentation/operations/OPERATIONS.md` binding registry. |
| CCC-05 | Are separation-of-duty controls enforced? | **Partial** | **Corrected 2026-08-13.** *Within the application*, yes: the six-tier role ladder (`vendor_support > owner > admin > manager > staff > viewer`, `architecture/plac-and-audit.md` §1.1) plus PLAC per-page overrides genuinely separate duties between portal users, and some destructive operations refuse self-targeting (`src/pages/api/users/force-kick.ts`, `src/lib/users/manage-apply.ts` for suspending, deleting or re-roling yourself, and access requests in `src/lib/access-requests/handlers.ts`). Since 2026-10-16 the two-person rule makes a top-tier role change, a deletion, suspending the last Owner and a log-retention change wait for a second Owner or Vendor support, never the person who asked (`mayDecide`, `src/lib/approvals/rules.ts`). *In the deployment pipeline*, no: a single operator writes, approves and ships every change. Do not present this as an organisational SoD control. |

### CEK — Cryptography, Encryption & Key Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| CEK-01 | Is data at rest encrypted? | Yes | Cloudflare D1/KV/R2 native encryption at rest; Supabase managed encryption. |
| CEK-02 | Is data in transit encrypted (TLS)? | Yes | HTTPS-only + HSTS `max-age=63072000; includeSubDomains; preload`. |
| CEK-03 | Are approved crypto algorithms used? | Yes | Web Crypto SubtleCrypto — SHA-256 (IP hashing), `RSASSA-PKCS1-v1_5` / RS256 (Cloudflare Access JWT verification) and HMAC-SHA256 — enforced by SEC-10. *(Corrected 2026-09-19: this row said "RSA-256", which is not an algorithm name; `ASVS-L2.md` 6.2.2 fixed the same wording on 2026-09-14 and CAIQ was not updated with it.)* |
| CEK-04 | Are keys stored in a dedicated key store? | Yes | Cloudflare Worker Secrets binding. |
| CEK-05 | Is key rotation documented and periodic? | Partial | Manual rotation via dashboards; not automated. Accepted risk for admin-only app. |
| CEK-06 | Are keys generated with strong entropy? | Yes | `crypto.getRandomValues()` — used for CSP nonce (128-bit), session IDs, tokens. |

### DCS — Datacenter Security

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| DCS-01–DCS-08 | Physical DC controls | Inherited | Handled by Cloudflare + Supabase + Upstash — see their respective SOC 2 / ISO 27001 attestations. |

### DSP — Data Security & Privacy Lifecycle Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| DSP-01 | Is data classified and tracked? | Partial | The data inventory is `documentation/security/RoPA.md`; there is no written classification into tiers (`PRIVACY.md` documents the consent dashboard, not a classification). *(Corrected 2026-09-14 — the previous answer pointed at a classification that does not exist.)* |
| DSP-02 | Are data-retention policies enforced? | **Partial** | **Corrected 2026-09-19 — "Yes" contradicted this document's own LOG-03.** Retention *targets* are registered per table in `src/lib/retention-tables.ts`, whose header states the owner policy verbatim: *"NO data is ever auto-purged. Everything here is target/informational."* Only two things are actually enforced without a human: the weekly R2 asset cleanup (`src/workers/scheduled-asset-cleanup.ts`, with `email-attachments/` protected) and the 180-day purge of `storage_share_access_logs` in the same worker. Everything else — including `admin_audit_log` and `admin_login_logs` — is deleted only when an operator runs the Retention Review tool by hand (`/api/audit/prune` was removed on 2026-10-16, and since then Retention Review keeps every `admin_audit_log` row for at least 180 days). |
| DSP-03 | Are data-subject rights honored (GDPR/LFPDPPP)? | Yes | Privacy dashboard, consent records, deletion + export flows. |
| DSP-04 | Are logs privacy-safe? | Yes | Sentry `sendDefaultPii: false`; IP hashed via `hashIp()` (`src/lib/audit-helpers.ts`). |
| DSP-05 | Are cross-border transfers governed? | Yes | Data resides in US-East (Supabase) + Cloudflare's global edge; PII limited to authorized-user emails + admin-generated content. |
| DSP-06 | Is data deleted on request? | Yes | Privacy request handler + Supabase RLS-enforced deletes. |
| DSP-07 | Are data-sharing agreements documented? | Partial | Sub-processors are enumerated with transfer mechanisms in `documentation/security/RoPA.md` §3 — **the authoritative list** — and mirrored in `compliance/data-residency.md` §2; each vendor's published DPA terms apply. *(Corrected 2026-09-19: this row listed five of them — Cloudflare, Supabase, Upstash, Sentry, Brevo — omitting Resend, PostHog, OpenRouter and Google. An incomplete Art. 28 list in a buyer-facing questionnaire is a substantive error, so the list is now cited rather than restated.)* **Countersigned DPAs are being collected individually and are available on request once held.** `data-residency.md` notes that relying on published terms is weaker evidence than a signed agreement. Corrected 2026-07-29 — the prior answer read "DPAs on file". |

### GRC — Governance, Risk & Compliance

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| GRC-01 | Is a compliance/governance program in place? | Yes | `RULESAd.md` — governance codified as CI-enforced rules. |
| GRC-02 | Are regulatory obligations tracked? | Yes | GDPR + Mexican LFPDPPP tracked in `documentation/security/RoPA.md` and `runbooks/incident-response.md` (`PRIVACY.md` only names them). |
| GRC-03 | Are internal audits conducted? | Yes | **Quarterly cadence**, plus an ad-hoc review on any significant architectural change. Evidence: the dated snapshots in `documentation/security/reviews/` (2026-04-24 → 2026-07-17) **and** the later passes filed under `documentation/records/` — `reports/2026-08-02-ui-consolidation-and-security-remediation.md` and `reports/2026-09-07-audit-log-hardening-sentry-and-dev-server.md`, plus `reviews/2026-07-22-compliance-certification-audit-all-frameworks-and-roadmap.md`. *(Corrected 2026-09-19: citing only `security/reviews/` made the cadence look as if it stopped in July, which understates it.)* Corrected 2026-07-29 — the prior answer claimed a monthly cadence that the actual review dates (2026-04-24, 05-24, 05-25, 05-26, 06-13, 07-17) do not support. Quarterly is what a single-operator team can sustain and evidence. |

### HRS — Human Resources

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| HRS-01 | Are background checks performed on staff with system access? | Partial | Owner-only currently; staff onboarding process documented per contract. |
| HRS-02 | Is security awareness training provided? | Partial | AI-agent + human operators guided by `RULESAd.md`. |
| HRS-03 | Are acceptable-use policies signed? | Yes | GitHub organization TOS + `RULESAd.md` §12. |
| HRS-04 | Is access revoked on offboarding? | Yes | Force-kick + session flush + CF Access revocation — `documentation/features/SESSION-MANAGEMENT.md`. |

### IAM — Identity & Access Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| IAM-01 | Is IAM policy documented? | Yes | `documentation/architecture/plac-and-audit.md` + `documentation/features/USER-MANAGEMENT.md`. |
| IAM-02 | Is access reviewed periodically? | Yes | 30-min automatic role recheck; per-user PLAC overrides audited via Ghost Audit. |
| IAM-03 | Is MFA enforced for privileged accounts? | **Partial** | **Corrected 2026-09-19.** Same fact as AIS-02: One-Time PIN is an accepted Cloudflare Access identity provider and is single-factor, and no Access policy in this repository requires MFA for any role. Privileged accounts are constrained by the `admin_authorized_users` allowlist and the role ladder, which is a real control — it is just not a second factor. |
| IAM-04 | Are shared/generic accounts forbidden? | Yes | Every user has unique CF sub-id → Supabase user row → RBAC role. |
| IAM-05 | Are privileged operations logged? | Yes | Ghost Audit — role changes, PLAC overrides, force-kicks, session revocations, exports. |
| IAM-06 | Is separation of duties enforced? | **Partial** | Application-layer only — see CCC-05. Role hierarchy + PLAC page-level gates + type-to-confirm on destructive operations, and privileged actions cannot target the actor's own account. No pipeline-level SoD (single operator). |
| IAM-07 | Are service accounts uniquely identified? | Yes | Named service bindings; service-role Supabase key kept out of client. |
| IAM-08 | Is enrollment tightly controlled? | Yes | `admin_authorized_users` allowlist; access requests via `/api/access-requests`, decided by the Owner or Vendor support, or by someone with the Users page for the roles below theirs, with an end date. |

### IPY — Interoperability & Portability

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| IPY-01 | Is data portable in standard formats? | Yes | JSON + CSV export at API + UI level (`/api/audit/export`, the Sessions page's CSV and JSON downloads in `SessionsConsole.tsx`). |
| IPY-02 | Are APIs documented and stable? | Partial | Per-feature docs; no OpenAPI schema yet — future work. |

### IVS — Infrastructure & Virtualization Security

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| IVS-01 | Is network segmentation enforced? | Yes | Cloudflare Zero Trust perimeter + service bindings (no public origin). |
| IVS-02 | Is host hardening applied? | Inherited | Cloudflare Workers isolate execution per V8 isolate. |
| IVS-03 | Are unnecessary ports/services closed? | Yes | Workers surface only HTTP(S) endpoints defined in `src/pages/api/**`. |
| IVS-04 | Is a WAF in front of the app? | Yes | Cloudflare WAF + Zero Trust. |

### LOG — Logging & Monitoring

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| LOG-01 | Are security-relevant events logged? | Yes | Ghost Audit + login forensics + Sentry. |
| LOG-02 | Are logs tamper-evident? | **Partial** | **Updated 2026-10-16 (`MAINTENANCE.md` C-9 closed).** The audit trail is `admin_audit_log` in **Cloudflare D1**, which has no row-level security. Each day of it is sealed the next morning: a SHA-256 fingerprint over the day's rows, chained to the day before, kept as a row of the log, as a copy in R2 and in an email to the sign-in alert list; the past week is checked again each morning, and any day on demand (`architecture/plac-and-audit.md` §3.6). No route edits a row or deletes one younger than 180 days (§3.2). **Why Partial:** the current day is unsealed until the next morning, and anyone with Cloudflare dashboard or API access can still run SQL against the table and, until the owner locks the R2 copies (`MAINTENANCE.md` AL-1), rewrite those too. The seals make such a change visible, not impossible; the emails already sent remain. For a single-operator deployment that holder is the same person who owns the trail. `admin_login_logs` (sign-in forensics) is not sealed. Wording: *tamper-evident* only for the sealed days, with that limit in the same sentence (plac-and-audit §3.2). The table was cleared through the application's own bulk-delete endpoint on 2026-09-18, before any of this; see LOG-03. |
| LOG-03 | Is log retention documented? | Yes | Retention registry in `src/lib/retention-tables.ts` (targets: `admin_audit_log` 180 d, `admin_login_logs` 365 d; nothing is auto-purged, deletion is a manual Retention Review run, which since 2026-10-16 never removes `admin_audit_log` rows younger than 180 days, and `/api/audit/prune` is gone); `storage_share_access_logs` purged at 180 d by the Sunday cron; Sentry 90-day. *(Re-stated 2026-09-14.)* **Retained history, measured 2026-09-19:** `admin_audit_log` holds **7 rows**, the oldest of which — `2026-09-18 04:49:11` UTC, action `delete`, module `logs` — is the bulk-delete event that cleared everything before it. The registered 180-day target is therefore a target only. **Re-measured 2026-10-16:** 95 rows, the oldest `2026-09-20 02:01:32` UTC, so the sampleable trail is under a month deep. |
| LOG-04 | Are logs correlated / SIEM-fed? | Partial | Sentry serves as SIEM-lite; no dedicated SIEM yet. |
| LOG-05 | Are alerts triggered on anomalies? | Yes | Sentry rules + login-forensics suspicious flagging (`src/components/admin/users/sessions/sessionRisk.ts`). |

### SEF — Security Incident Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| SEF-01 | Is an IR plan documented? | Yes | `documentation/runbooks/incident-response.md` (severity classification, roles, notification targets and deadlines) plus the per-failure runbooks. *(Updated 2026-09-14; the runbook post-dates this row. SEF-04 stays No — never exercised in a drill.)* |
| SEF-02 | Are IR roles assigned? | Yes | Owner (harshil) + AI agent (Claude) as documented in RULESAd.md. |
| SEF-03 | Is incident detection automated? | Yes | Sentry error tracking + login forensics suspicious flags. |
| SEF-04 | Are IR exercises performed? | No | Not yet. Follow-up. |
| SEF-05 | Are lessons learned documented? | Yes | Post-incident notes live in `documentation/operations/incidents/` (for example `2026-09-12-cf-access-sync-gateway-timeout.md`). *(Pointer corrected 2026-09-19: this row cited `documentation/security/reviews/`, which holds scheduled deep reviews, not incident write-ups.)* |

### STA — Supply Chain Management, Transparency & Accountability

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| STA-01 | Are third parties assessed? | Partial | The sub-processor list is `documentation/security/RoPA.md` §3. The major platform vendors — Cloudflare, Supabase, Upstash, Sentry — publish SOC 2 / ISO 27001 attestations; **no vendor report has been read or filed here**, so this is reliance on published claims, not an assessment. *(Corrected 2026-09-19: this row restated five of the then nine sub-processors; see DSP-07.)* |
| STA-02 | Is supply-chain risk tracked? | Yes | `npm audit --omit=dev` through `audit_gate.py` before every push (`npm run verify`) and weekly in CI. |
| STA-03 | Are SBOMs generated? | **Yes** | **Corrected 2026-08-13 — this row contradicted BCR-06 in this same document.** A CycloneDX SBOM is generated on every CI run, weekly, on pull requests and by hand since 2026-10-18 (`.github/workflows/quality.yml`, `npm sbom --sbom-format cyclonedx --sbom-type application`) and uploaded as the `sbom-cyclonedx` artifact; `npm run sbom` produces it locally. |
| STA-04 | Is source-code integrity enforced? | Yes | GitHub commit signing recommended; `scripts/secret_scan.py` refuses credential patterns in tracked files, blocking in `npm run verify` before every push (since 2026-11-03) and in CI. |

### TVM — Threat & Vulnerability Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| TVM-01 | Are vulnerabilities scanned? | Yes | Weekly `npm audit`, Supabase advisor MCP, `rules_check.py`. |
| TVM-02 | Are patches applied timely? | Yes | `audit_gate.py` blocking before every push and in the weekly CI run; Dependabot monthly groups; 0 high/critical advisories and no exceptions on 2026-12-04, in the production and development trees (`MAINTENANCE.md` DA-6, DA-8). |
| TVM-03 | Are pen tests performed? | No | Follow-up — external engagement not yet budgeted. |
| TVM-04 | Are secure defaults used? | Yes | Fail-closed API deny; SameSite=Strict cookies; nonce-based CSP. |

### UEM — Universal Endpoint Management

| # | Question | Ans | Evidence |
|---|----------|-----|----------|
| UEM-01 | Are endpoints managed via central policy? | Inherited | Cloudflare Zero Trust device posture check on operator devices. |
| UEM-02 | Are BYOD policies documented? | Partial | Zero-Trust posture check enforces baseline. |

---

## Submission checklist

- [ ] **Map each answer below onto the official CAIQ v4.0.3 question IDs**
      (`A&A-01.1`, `AIS-04.3`, …). The rows in this file are CCM control-domain
      codes, one per domain topic, not one per CAIQ assertion — see *Submission
      format* above. Nothing can be uploaded until this is done.
- [ ] Copy answers into the CSA CAIQ v4.0.3 workbook (Excel).
- [ ] Register at <https://cloudsecurityalliance.org/star/registry/>.
- [ ] Submit workbook + this URL as evidence attachment.
- [ ] Once approved (typically <2 weeks), our listing appears at
      `https://cloudsecurityalliance.org/star/registry/madagascar-hotel`.

*Refreshed 2026-07-08 post-compliance-wave; rows re-verified against the repo on 2026-09-14 (twelve corrections, each marked inline; vendor attestations, DPAs and GitHub settings were not re-checked).*

*2026-09-19 pass — ten rows changed, each marked inline.* **AIS-02 and IAM-03
Yes → Partial** (One-Time PIN is an accepted single-factor identity provider,
`SECURITY.md` §1.1). **DSP-02 Yes → Partial** (`src/lib/retention-tables.ts`
states that nothing is auto-purged). **LOG-02 store attribution rewritten** —
`admin_audit_log` is D1, not Supabase, so RLS was never protecting it.
**BCR-02/03 updated in our favour and against it**: `.github/workflows/backups.yml`
exists and is scheduled weekly, and it has never completed. Sub-processor lists
in DSP-07/STA-01 now cite `RoPA.md` §3 instead of restating five of nine.
A&A-05, SEF-05, GRC-03, CEK-03 and the §"Submission format" ID caveat corrected.
Checked today: the workflow file and its required secrets; `sync-docs.yml`'s
exclusion list; `migrations/0000_baseline.sql`; `src/lib/audit.ts`
(`ALLOWED_AUDIT_TABLES`); the three audit delete paths; a live
`SELECT COUNT(*), MIN(created_at) FROM admin_audit_log` (7 rows, oldest
`2026-09-18 04:49:11`). Still not checked: vendor SOC 2 / ISO 27001 reports,
countersigned DPAs, GitHub repository settings, and Cloudflare Access policy
contents.

*2026-10-07 pass — one row changed.* **AIS-07** names the stores cf-admin's rate
limits moved to on 2026-10-04 (the Rate Limiting binding and D1), checked against
`src/lib/ratelimit.ts` and `wrangler.toml`. Upstash stays in the sub-processor and
DCS rows: cf-astro and cf-chatbot still use it (`RoPA.md` §3). Not re-checked:
every other row.

*2026-10-17 pass — two rows changed.* **BCR-02** and **BCR-03** described cf-admin's
`backups.yml`, deleted on 2026-09-27; they now describe cf-backup's engine, checked against
`backup_runs` grouped by kind and status through the Cloudflare D1 connector (19 succeeded, last 2026-10-14), cf-backup `.github/workflows/secondary-pipeline.yml` (restore-verification steps), `ls .github/workflows/` here (no `backups.yml`), the disaster-recovery runbook's 2026-09-27 banner. Not re-checked: the cf-backup run reports themselves, and every other row.

*2026-11-03 pass — nine rows changed.* Every file, path and symbol the
questionnaire cites resolves (a scripted check of each backticked name). **AIS-06,
CCC-01, STA-02, STA-03 and TVM-02** say where the gates run since CI left the push
on 2026-10-18, checked against `.github/workflows/quality.yml` (`on:`) and
`scripts/lib/verify-runner.mjs`; **STA-04** names the secret scan that joined
`npm run verify` the same day (`scripts/secret_scan.py`); **TVM-02** reads
`python3 scripts/audit_gate.py` (0 groups, `.audit-exceptions.json` emptied).
**CCC-05** cited a `users/access` route that no longer exists; it now names the
self-targeting checks in code and the two-person rule (`src/lib/approvals/rules.ts`).
The scope paragraph and **DSP-07/STA-01** no longer state RoPA's sub-processor count
(nine on 2026-09-19, eleven on 2026-11-03), and the scope says cf-admin left Upstash.
Not re-checked: every other row's answer, vendor reports, DPAs, GitHub repository
settings and Cloudflare Access policy contents.

*2026-12-04 pass.* 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written); TVM-02 updated: no audit exceptions on 2026-12-04. Not re-checked: behaviour on the live site, live data and counts not tied to a path, symbol or address, and every row not named here.

---
title: 'One sign-in renewal, one key box, one field designer, one link look'
status: record
owner: vendor
last_verified: 2026-12-03
sources: [modules/providers/src/sign-in.ts, packages/core-crypto/src/envelope.ts, packages/core-module/src/company.ts, packages/core-audit/src/patterns.ts, packages/screens/src/field-designer.tsx, packages/core-ui/src/primitives/navigation.tsx]
---

# One sign-in renewal, one key box, one field designer, one link look

**Asked.** The owner: integrations, automations and pages repeat the same code; put it in one
core file and call it. Then: clean comments and dead code too.

**Measured.** Provider definitions are already data read by one adapter, so the copies were
elsewhere:

| Copied | Before | After |
|---|---|---|
| Renewing a sign-in | 5 calls (Email settings, Website board, Google Calendar, Airtable, Supabase) | `renewSignIn` (`@oltrem/providers`); each keeps its own words |
| The key box (envelope) | 6 stores, 2 of them made one per call | `envelopeOnce` (`@oltrem/core-crypto`), once per isolate |
| "The company is made first" | 19 copies | `companyOf` (`@oltrem/core-module`) |
| Event patterns | Automations and webhooks | `actionPatterns`, `matchesAction` (`@oltrem/core-audit`) |
| Field designer | Forms and Records, list, add form, three routes | `field-designer.tsx` (`@oltrem/screens`) |
| A link in text | 3 looks in 40 places | `TextLink` (`@oltrem/core-ui`), one look |
| Dead code | `AuthScheme`, `SmtpTransport`, `ANALYTICS_BUDGETS`, `REPORT_DAYS`, 2 stale comments | removed, fixed |

**Left as it is.** Quotes and Invoices share their shape but not their words, columns or
steps: one engine for both is the owner's call. 776 exports used only in their own file keep
`export` (no size gain).

**Checked.** `pnpm verify` (summary in the commit); new tests for each helper. Not checked: a live
portal (P1340–P1341).

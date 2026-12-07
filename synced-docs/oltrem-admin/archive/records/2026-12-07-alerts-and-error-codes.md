---
title: "Alerts that were not faults, error codes explained, the open audit entry compact"
status: record
owner: vendor
last_verified: 2026-12-07
sources: [this commit]
---

# Alerts that were not faults, error codes explained, the open audit entry compact

**Changed.** Three kinds of alert on the first portal were not faults, and every KIT-E code now
has a page. **Why.** The owner (7 Dec): "fix all alerts"; "no one knows more of our KIT-E
errors"; the open audit entry "so confusing visually".

| Alert | Cause | Now |
|---|---|---|
| "A sign-in was used from another browser" (critical, near daily) | the first request after a sign-in carried no browser name, so the next, named one counted as another browser | a nameless start takes the first named browser as its own; another country still alerts |
| KIT-E-1301 No key-encryption key | `oltrem live` on the owner's computer (the live database, no KEK on purpose) reported its errors into the live alerts | the copy's `ENVIRONMENT` is `live-copy`; its errors stay on its terminal |
| KIT-E-1408 "kind: forwarding has no email adapter" | the daily checkup probed ImprovMX through the email-only check | a probe answers for any kind; sending stays email only |

**Error codes.** `/docs/errors` lists every code (the registry, `listErrors`), searchable; each
code's page says what it means, what to do, who acts (its status in words) and where to look. A
problem's `type` already linked there; an alert naming a code and an audit entry link to it too.

**Audit log.** An open entry: the reason, what to do and the code as one tinted note in the
outcome's colour; the facts as small tiles, as many to a line as fit; `<module>.received` reads
"called a public address", never "receiveded".

**Saving permissions failed.** One Save of a person's permissions sent one call per permission,
and each wrote the person's KV record again; KV takes one write a second to one key, so the
second was a 429 and a 500 (daily writes were 30 of 1,000). Now `POST /overrides/many` saves the
whole Save and writes the record once; a refused write is tried once more a second later, then
the policy version moves instead; the request hook goes on without its write.

**Checked.** `pnpm verify` (see the commit). Sign-in, adapter, live, alerts, audit and error-code
tests; the pages at 390 and 1440 px, light and dark. Phone tests P1598-P1601. Not checked: the
live portal (old alerts stay until resolved there).

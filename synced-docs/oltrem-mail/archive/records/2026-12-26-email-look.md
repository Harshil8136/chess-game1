---
title: "One look for every email, and a signature that follows the company"
status: record
owner: vendor
last_verified: 2026-12-26
sources: [modules/email/src/signature.ts, modules/email/src/standing-line.ts, modules/email/src/look-page.tsx, modules/email/src/email/delivery.ts]
---

# One look for every email, and a signature that follows the company

**Changed.** Every email is signed from the company's own settings: logo, a standing line in its two
colours that a soft light runs down, name, number with its flag, address, website. One page, Email
look, shows a real email and holds the few choices. A signed-in Gmail kept as the backup no longer
sends for an address of another service, and one sender address is the default, not one a domain.
**Why.** The owner asked for signatures that always follow the client's brand, for one place to set
them, and for mail that never leaves from another address than the one picked.

| Part | Before | After |
|---|---|---|
| Signature | typed for each address | drawn from the company's settings; typed ones stay first |
| Choices | two switches in two places | one setting, `email.look`, on one page |
| Backup | a Gmail account sent as itself | passed over unless the domain has no other service |
| Default address | one for each domain | the one on the portal's own domain |

**Kept small.** No table and no key: one column (`card`) and one setting. The pictures are drawn on
request, the same for everyone, and kept by mail apps for good.
**Checked.** `pnpm verify`'s checks in parts, all green (1,172 module tests); the signature drawn for
five kinds of company, pictures on and off. Not checked: classic Outlook itself.

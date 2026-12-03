---
title: 'One copy of the helpers every package repeated'
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/core-crypto/src/bytes.ts, packages/core-ui/src/words.ts, modules/analytics/src/types.ts, modules/connect/src/types.ts, the owner's message of 2026-12-03]
---

# One copy of the helpers every package repeated

**Changed.** The first batch of the clean-up the owner asked for (compress, cut what is unused,
share what repeats). base64url, hex, SHA-256 and the HMAC check were written out in 14 places;
they are now `@oltrem/core-crypto/bytes`, and base64url loops instead of spreading, so a large
value cannot overflow the call stack. The month names and the country-name lookup live once in
`@oltrem/core-ui/words`. Analytics repeated 36 of Connect's website report shapes; it now reads
them from `@oltrem/connect/types` (`types.ts` 754 → 297 lines). Three exports nothing read are
gone (`KEY_HOURS`, `PROTECT_IDS`, `MappedEvent`).
**Why.** One copy cannot drift: a value one package encodes is read by another the same way.

**Measured.** About 120 lines of copies and 457 of repeated types removed; 2.2% of the kit's code
was repeated in blocks of 10 lines or more before this batch, the most in Quotes and Invoices,
which the next batch shares.

**Checked.** `pnpm verify` (summary in the commit), with a known-answer test of the new helpers.
Not checked: a live portal; the copies in the files other threads were editing (automations,
invoices payments, connect sign-in, the audit page) switch when those threads finish.

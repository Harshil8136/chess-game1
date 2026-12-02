---
title: "Audit log: the exact request, what was sent, error codes explained, pop-ups for seals and export"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [packages/core-http/src/app.ts, packages/core-audit/src/hooks.ts, packages/core-audit/src/module.ts, packages/screens/src/audit-log.tsx, packages/screens/src/screens.tsx]
---

# Audit log: the exact request, what was sent, error codes explained, pop-ups for seals and export

**Changed.** A public address's row now keeps the address actually reached, not only its pattern
(`/hooks/forms/post/…(18)`, not `/:secret`), every route part and query value cut to a few
letters and its length, since a hook's address can hold its secret; the query of a watched
request; the referring site (never its page, which can hold a share link), protocol and ray; region, city and network; and what was sent: its kind, size and field names, never the
values. A call to a `/hooks/` address that does not exist is now a row too ("tried a public
address that does not exist"), whole, or cut after the module under a real module's address, at
most five a minute per isolate, the rest counted. A refused
row says what its error code means and what to do (`KIT-E-0403`: Not allowed), from the error
registry, both in the Request line and under the reason. Export and Tamper check open pop-ups;
the seal is a dot and a word.

**Why.** The owner, 2 December: "GET /hooks/connect/calendar/:file · 404" did not say which
address was reached, by whom, or what was sent; and "403 KIT-E-0403" did not say what the code
means.

**Before → after.** A pattern and a bare code → the address, the sender's facts, the field names
and the code in words. Unknown addresses were not logged → logged, capped. Seals and export as
sections at the page foot → pop-ups from the summary line and the toolbar.

**Kept safe.** No body value, no credential query value, no cookie or header value is stored. No
new table, no new write path: the rows are the ones already written, with more details.

**Checked.** A security review found a share token kept whole in the referrer and in a near miss
of a real hook (a trailing slash, a wrong method); both are cut now. Tests for `hookPath`, `queryWords`, `sentFields`, the unknown share,
`explainErrors` and the screen; `pnpm verify`; screenshots at 390 and 1440 px, dark. Phone tests
P1262-P1265. Not checked: the live portal (after the push).

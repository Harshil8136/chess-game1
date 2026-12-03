---
title: 'One field check, one "who else decides", and the old phone tests archived'
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/core-module/src/fields.ts, modules/iam/src/deciders.ts, archive/phone-tests/, the owner's message of 2026-12-03]
---

# One field check, one "who else decides", and the old phone tests archived

**Changed.** The second batch of the clean-up. Records and Forms each checked a person's fields
and values in the same 90 lines; both call `@oltrem/core-module/fields` now, with their own limits
and error. Approvals, Time off and Expenses each kept the 40-line check of whether someone else
decides at a place before a person answers their own request (the owner's rule: the single
Vendor never waits on a second person); it is `someoneElseDecides` in `@oltrem/iam`, with
`mayAnswerOwn`. The phone tests of changes made before 2026-11-19 (106 groups) moved from the
living lists to `archive/phone-tests/`, each list linking its archive.
**Why.** One copy of a rule that guards who may answer cannot drift between modules; the living
documents were at their budget, so every new change had to trim another document first.

**Measured.** About 270 lines of code removed; the living documents went from 1,004,920 to
947,077 bytes, and the budget came down to 979,845 (`pnpm docs:lower`), so 32 KB is free.

**Checked.** `pnpm verify` (summary in the commit); `test/fields.test.ts` covers every kind; the
Approvals, Time off and Expenses tests of answering one's own request pass unchanged. Not
checked: a live portal.

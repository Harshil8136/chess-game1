---
title: "Someone leaves in one press"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [this commit; archive/proposals/2026-11-28-positioning.md]
---

# Someone leaves in one press

**Changed.** A person's Sessions page gains "When they leave": what they still hold, app by app,
and a "They left" button. One press turns the account off for good (every session ends) and ends
the file links they made. API keys they made and the outside services the company is connected to
are listed to close by hand, since the company may still need them. **Why.** The positioning's
third pick: offboarding is where small companies leak access, and a portal that does it in one
press is worth paying for.

**Before → after.**

| | Before | After |
|---|---|---|
| Someone leaves | Deactivate, then hunt for links and keys | One press; the rest listed with a link each |
| A module | nothing to say | `leaving`: list, and end when it can |

Parts: `leaving` in the module contract (core-module), files (links end; an Owner's list only, as
links reach every location), iam (keys, listed), providers (connections, listed), the people page
(screens).

**Checked.** `pnpm verify` (summary in the commit); phone tests P1143-P1144. Not checked on a live
portal yet.

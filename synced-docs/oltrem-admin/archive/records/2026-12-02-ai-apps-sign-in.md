---
title: "AI apps sign in without a key (2026-12-02)"
status: record
owner: vendor
last_verified: 2026-12-02
sources: [modules/iam/src/app-sign-in.ts; modules/iam/migrations/0107_iam_app_tokens.sql; modules/iam/src/keys.ts; packages/core-http/src/app.ts; packages/core-http/src/mcp.ts; packages/screens/src/access.tsx; packages/cli/src/door.ts]
---

# AI apps sign in without a key

**Changed.** Claude, ChatGPT, Gemini CLI and the editors connect to the AI door by its address
alone. The app sends the person to a new Allow page (`/access/keys/sign-in`, behind the door's
own sign-in): the app's logo, where it sends them back, a role and Read only or Read and change.
Allow makes a key for the app, as Make a key would, and the app trades a one-time code for a
sign-in. The API keys list shows the AI door's address to paste, and the key says "Signed in from
claude.ai". **Why.** The owner's yes on the decision card (2 Dec), and: "very solid made and
secured ... many companies got hacked".

**How it is kept safe.**

- The app never holds the key: an `oat_` sign-in for an hour, taken only at the AI door, and an
  `ort_` renewal that works once. Only SHA-256 hashes are stored, in one new table.
- A renewal or code sent twice (after a 30-second retry window) ends every sign-in of its key.
- PKCE with S256 only; a code lasts 5 minutes; the issuer comes back with it (RFC 9207).
- Codes go back only to the AI apps' own addresses, path and all, or to this computer, so a
  look-alike page cannot receive one. The Allow page names where the person goes back.
- The key's role, sections, levels, hours, daily cap (200 changes when it may change), pause and
  revoke all hold. Revoke, rotate or delete ends its sign-ins; allowing again replaces the earlier.

**Security review (before the push).** The review found the AI door took an escaped path
(`/api/tasks/%2e%2e/iam/keys`) that the address parser turned into another section, so an app
could change people or make itself a key. Fixed in three places: the door refuses escapes and dot
segments, the call must land in the section it names, and every call the door sends back is
refused at the key check if it targets the door, people or access, or deletes. Also: Google's
shared return address dropped (any Google project could take the code on); editor links with a
query refused; the "did you start this" notice shown for every app; renewals 12 an hour a key, so
a looping app cannot spend the daily writes; a renewal must name its app; a rotation during a
trade gives no sign-in. Each has a test.

**Before → after.**

```mermaid
flowchart LR
  A[Make a key, copy it into the app] --> B[Paste the address, sign in, Allow]
  C[Secret kept by the app for months] --> D[A sign-in for an hour, renewed once each]
```

**Impact.** IAM: migration `0107` (`iam_app_tokens`, `iam_api_keys.signed_in`), two hooks, two
routes. Core HTTP: `signIn` serves the `/.well-known` facts and the door's 401 points to them.
Deploy: the door leaves `/.well-known/*` open; a portal set up before needs `oltrem deploy` once.
No setting, secret or dependency.

**Checked.** IAM sign-in tests (addresses, facts, registration, the Allow request, the code once
with its proof, AI door only, renewal and copy, revoke and replace, tidy), screens Allow page test,
the security review, then `pnpm verify`. Phone tests P1270-P1274.

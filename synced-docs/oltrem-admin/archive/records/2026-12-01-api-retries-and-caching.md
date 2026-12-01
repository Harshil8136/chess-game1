---
title: "API: retries and caching explained, ETag on reads (2026-12-01)"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [packages/core-http/src/etag.ts; packages/core-http/src/app.ts; packages/screens/src/api-keys.tsx; packages/core-http/test/key-calls.test.ts; packages/screens/test/api-keys.test.ts]
---

# API: retries and caching explained, ETag on reads

> **In plain words.** The owner asked (1 December) every thread to start the next right work. The
> 26 November batch gave key calls Idempotency-Key and rate limit headers, but the API keys guide
> never told a developer they exist, and the OpenAPI file did not declare them. Now How to use has
> a Retries and caching part with a ready cURL call, the errors list names 409, and the OpenAPI file
> declares the headers. Reads also gained an ETag, so a program that checks for changes every few
> minutes gets a short "not changed" answer instead of the whole body again.

## What changed

| Before | Now |
|---|---|
| Idempotency-Key, RateLimit-Policy and webhook event ids worked but were not in the guide | How to use, **Retries and caching**: safe retries, rate limit, only what changed, webhook events; a cURL call with Idempotency-Key |
| Errors listed 401, 403, 404, 422, 429, 503 | 409 too (the same Idempotency-Key still running), and 422 names a reused key with another body |
| The OpenAPI file had no headers | `Idempotency-Key` on changes, `If-None-Match` on reads, `RateLimit-Policy` and `ETag` on answers, a 304 on reads |
| A GET always sent the whole body | A 200 JSON GET up to 1 MB carries an `ETag`; sent back in `If-None-Match`, an unchanged answer is a bodiless 304 |

```mermaid
flowchart LR
  P[Program polls GET] --> E{If-None-Match matches?}
  E -- yes --> N[304, no body]
  E -- no --> F[200 with a new ETag]
```

**Impact on each part.** Core HTTP: `src/etag.ts`, called on every key answer; it reads only a 200
JSON GET body and hashes it natively, with no D1, KV or outside request. Screens: the guide's new
part, a 409 row, OpenAPI headers. No table, setting, binding or dependency.

**Checked.** core-http key call tests (a 200 tagged, the tag back as 304 with no body and
`no-store`, a changed answer a new tag, a change never tagged), the screens API key test (the
guide's part, 409, the OpenAPI parameters, 304 and headers), then the full `pnpm verify`. Not
checked: his live portal, a real program polling with the tag.

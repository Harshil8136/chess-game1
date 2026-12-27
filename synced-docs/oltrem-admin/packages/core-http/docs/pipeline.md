---
title: "@oltrem/core-http: the pipeline"
status: living
owner: vendor
last_verified: 2026-12-06
sources: [packages/core-http/src/app.ts, idempotency.ts]
---

# @oltrem/core-http: the pipeline

> Part of [the @oltrem/core-http README](../README.md).

## The pipeline

```mermaid
flowchart LR
  R["request"] --> I["request id"] --> H["security headers"] --> Z{"/healthz?"}
  Z -- "yes" --> OK["200, the module ids; 503 when DB does not answer SELECT 1"]
  Z -- "no, /api/*" --> N["no-store, same-origin check (CSRF)"] --> D["identity from ctx.access"]
  D -- "no ctx.access, or incomplete" --> P401["problem 401"]
  D --> U["startup hook, once per isolate"] --> A{"route open to any identity?"}
  U -- "throws" --> PB
  A -- "yes" --> S
  A -- "no" --> SE["session hook, when one is given"]
  SE -- "throws" --> PS["problem with its code"]
  SE --> C{"authorize(identity, capability, env, session)"}
  C -- "no" --> P403["problem 403"]
  C -- "throws" --> PS
  C -- "yes" --> S["schema: body (JSON, ≤ 1 MiB) for POST/PUT/PATCH, query for GET/DELETE"]
  S -- "issues" --> P422["problem 422 with the fields"]
  S --> M["the module's handler"]
  M -- "throws" --> PB["problem with the error's code; 5xx reported"]
```

Routes mount at `/api/<module id><path>`. A mutation under `/api/*` or `/do/*` needs same-origin proof (`Origin` or
`Sec-Fetch-Site`), else `KIT-E-0440`. Every answer carries `x-request-id`,
`X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: same-origin` (a handler's own wins), `Permissions-Policy` and
`frame-ancestors 'self'`, added to a handler's policy (a download keeps its sandbox), else
`PORTAL_POLICY` (everything from itself; scripts never inline; images also https, data and blob; forms to itself or https); a page `private, no-store`. JSON nests ≤ 32 deep. Wrong method: 405 `KIT-E-0405`, `Allow`.

## What is told

| Option | What it hands over |
|---|---|
| `onChange` | Each POST, PUT, PATCH or DELETE that reached a route, and each GET marked `audited: true` (outside data read in), as a `RouteChange`: module, action (the route's `action`, else made from method and fixed segments, `create-lists-items`), route as declared, last parameter as target, status and outcome (`ok` under 400, `failed` from 500, `refused` between), code, `reason`, `fields`, `download` and `bytesOut`, time, identity, session, address, country, browser (`deviceName`). Session, capability and schema refusals are told; door refusals never reach a route; a same-origin refusal and a person’s 429 are told as `hourly` (`iam.cross-site-refused`, `iam.person-limited`). A key refused before a route is `iam.key-refused` (target the key's public id, `outside` when none). The template passes `createChangeAudit` |
| `noteRequest` | Before the route runs: address, country, region, city, network (`request.cf`), browser, user agent, and the key or sign-in, so a module's own rows say them too |

A hook that throws goes to `report`; the answer stays as it was.

## Idempotency-Key and a key's pace

With `idempotency`, a key's POST, PUT, PATCH or DELETE with `Idempotency-Key` (1 to 255 printable
characters) runs once (`src/idempotency.ts`), the answer kept (up to `IDEMPOTENCY_KEPT_BYTES`). For `IDEMPOTENCY_KEEP_MS` (ten minutes from the AI door) a repeat gets it with
`Idempotent-Replayed: true`; another body is 422; a repeat while the first runs, or of an answer too
big to keep, is 409 `KIT-E-0409` (a lost answer too: it may have run). A throw or 5xx frees the key; a failing store fails no call. A route that answers a one-time secret sets `secretOnce` (`@oltrem/core-module`): its body is never kept, a repeat is answered "already done" (`{ ok, replayed }`). A route that forgets it leaks nothing at rest: the store seals every answer (`modules/iam/src/idempotency.ts`). A person's change with `x-oltrem-held` (`src/held.ts`) runs once per id for a week: a repeat goes where the first led. With `limiter`, a key's answer carries `RateLimit-Policy: "key";q=<60 / weight>;w=60`, a 429
also `RateLimit`; refusals are one `iam.key-refused` row a minute per address and code (a proven key's per country), at most `REFUSED_ROWS_A_MINUTE` (20) in all (rest in `notLoggedBefore`). A 200 JSON GET up to
1 MB carries an `ETag` (`src/etag.ts`); sent back in `If-None-Match`, a bodiless 304.

A signed-in person's own requests are counted by their sign-in on eight keys of `keyLimiter`'s 120
(about 960 a minute in a location); past it 429 with `Retry-After: 60`, a page as a page. Calls made
inside a request, or not come over Cloudflare, are not counted; a failing limiter lets the request in.

## The inner call

The screens render a page by calling the API inside its request (Home: about 25). The app
exposes `INNER_CALL` (`Symbol.for('oltrem.core-http.inner-call')`), an `InnerCall(outer,
request)` the screens' `api` uses. It reuses the outer identity and parts off, makes a
fresh request id, and skips headers and the same-origin check (its answer stays in the Worker);
part off, session hook (`edge`: the browser's request, however deep the call), capability, schema,
handler and `onChange` run as on their own request.
It falls back to the whole pipeline with no identity, before startup ends, to another origin, or
outside `/api/`.

## The router

Hono's trie router takes routes as added at load; the default builds two routers on an isolate's
first request (about 10 ms of CPU).

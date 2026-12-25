---
title: "@oltrem/core-http: using it, hooks, API keys, identity, the local door, the handlers"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/core-http/src/app.ts, identity.ts, local-door.ts, reads.ts, worker.ts, test]
---

# @oltrem/core-http: using it, hooks, API keys, identity, the local door, the handlers

> Part of [the @oltrem/core-http README](../README.md).

## Using it

```ts
import { createApp, createWorker } from '@oltrem/core-http';

const iam = createIam({ bindings: (env) => ({ kv: env.CACHE, db: env.DB }) }); // @oltrem/iam
const modules = [iam.module, notes, settings];
const scheduler = createScheduler({ bindings: (env) => ({ db: env.DB }), modules }); // @oltrem/core-jobs

const app = createApp({
  modules,
  startup: iam.startup,
  session: iam.sessions.hook,
  authorize: iam.sessions.authorize,
  report: (error, requestId) => sentry(error, requestId),
});

export default createWorker({
  app,
  modules,
  tick: scheduler.tick,
  onHandled: (event, env) => outbox(env).complete(event.idempotencyKey),
  report: (error, context) => sentry(error, context),
});
```

- **`access: 'identity'`** routes skip the session hook and capability: the door's identity is
  enough (a person with no account yet); body and same-origin still checked; `ctx.session` is
  `undefined`.
- **`body: 'bytes'`** routes are not read as JSON: the schema checks the query, the handler streams
  `ctx.request`.
- **`publicRoutes(app)`** is mounted first, for routes before the door (the stylesheet).

## Public hooks

A module's `hooks` mount at `/hooks/<module><path>` (POST, or GET for a link a person opens)
before the identity is read; the client's Access needs a Bypass application on `/hooks/`
(`oltrem deploy` prints it). The body is read once as text up to `HOOK_BODY_MAX` (512 KiB) through
`readCapped`, unless the hook says `body: 'bytes'` and holds its own limit. No session, capability
or same-origin check runs: the handler checks the caller. Answers are `no-store`, except a
successful GET asking `immutable`; a thrown `KitError` is a problem.

| Option | What it does |
|---|---|
| `onHook` | Each call, and an unknown `/hooks/*` address, as a `HookCall` (its fields say what each holds; secrets cut, body values never kept); the template passes `createHookAudit` |
| `shed` | While it returns a reason (the template's `health.shed`), 503 `KIT-E-0503` with `Retry-After` to midnight UTC (60 s at least), before the body is read |
| `resting` | Draws a page's 503 for a browser (`screens.resting`): D1's day used up is said with the hour it opens again, and not reported |
| `limiter` | The `LIMITS` binding, 60 calls per module per address: past it 429 `KIT-E-0429`, `Retry-After: 60`; no address or a failing binding lets the call in |
| `metrics` | The `METRICS` Analytics Engine dataset (`oltrem_requests`): one point per answer, blobs route as declared (`other` when none), method, status; doubles time, status, 14 to 16 D1's ms, trips, overloads (`reads.ts`); index the path's first part; a key's call adds subject, address, place (the caller's, via the door). Failed writes ignored |

## API keys

With `keys` (`iam.keys.verify`), another system calls `/hooks/api/<module><path>` (`KEY_PATH`)
with `Authorization: Bearer okey_…`. The key's service account is the identity (`door: 'key'`) and
the call runs the route `/api/<module><path>` with session hook, capability, schema and audit; no
same-origin check. A missing, wrong, ended or revoked key is 401 `KIT-E-0401`; a part off or
unknown route 404; `shed` and `limiter` apply (per key, `api|<subject>`). `keys` gets the call
(`address`, `method`, `area`) and may answer a `weight` (one call counting as several), or throw a
`KitError` (a 403 with its detail). A module may not take the id `api` or `mcp`. `edgeKeysFor`
(`src/edge.ts`) keeps one custom rule, `oltrem_keys`, in the portal's zone blocking up to 40 keys'
calls before the Worker runs; the zone is oltrem_meta `edge`, written by the fleet.
`accessLoginsFor` (`src/access-log.ts`) reads the account's Access log (`readAccessLogins`: logins
to oltrem_meta `access_log`'s address only, one page of 500 with its `newest` entry, `full` when
more may follow; 10 s timeout) with the portal's key, for the IAM module's `iam.access-log`; null
until the fleet set it up. `cleanIp` keeps a network address only when it reads as one.

**The AI door** (`src/mcp.ts`): `POST /hooks/api/mcp` (`MCP_PATH`, also `/hooks/api`), by key or AI sign-in; a body past `JSON_BODY_MAX` or `JSON_DEPTH_MAX` is 413 before the key is read. Tools
`guide` (module `ai`, also as resources and prompts), `list_endpoints`, `read`, `change` (Edit or
Manage; never `MCP_NEVER_CHANGES`, `MCP_NEVER_PATHS`, `MCP_NEVER_ROUTES` or DELETE; Idempotency-Key from the message), `delete` alone where the key may,
and each guide action the key may call, as a tool. `mcp-tools.ts` gives titles, hints and field words. `keyListed` notes the list an app loaded, `keyTools` gives today's (`key-door.ts`). Only routes the key's role holds are offered (`roleHolds`). Errors keep `action`, `code`, `errors`, `whyNotForAi`; `once` (one key lookup); for an app `lean` drops a list's empty fields and `fitted` cuts at whole records within `MCP_APP_MAX`; `list_endpoints` takes `find`, and past `MCP_LIST_MAX` gives sections (`mcp-endpoints.ts`); the portal guide names actions and `/todo` sections; prompts `portal-daily-check`, `portal-catch-up`; 429 gives `Retry-After`; `asksWhen` lists `MCP_HELD_FIELDS`; `MCP_ASK_ROUTES` ask too. A `body: 'bytes'` change is listed with `file`
(`FILE_HINT`): its `rows` or `text` go as CSV (`asFile`), its other fields as the query.
`aiHold` (fields checked first) holds `ask` routes, `MCP_HELD_CHANGES`, `MCP_MONEY_CHANGES` and an `askFirst` key's changes for a yes (without it they only read); the yes sends it (`attach`, `HeldRun`), once with `approval`; else `ask`
needs `confirmed`. A route's `mails` holds a key's `mail` limits and asks (`route-mails.test.ts`); `keyMailed` counts its day; `keyRead` a `rows` key's records (`recordsIn`); `noFiles` too. Door change keys hold a 10-minute window; an approved change runs once (`final`). Key `powers` open `MCP_POWER_SECTIONS` (and deletes); `send` lifts holds; `delete` lists Manage sections' DELETEs held for a yes (never `MCP_NEVER_DELETES`); `run` lifts `MCP_RUN_SECTIONS`' asks; `MCP_HELD_FIELDS` body keys ask. Rows of door calls carry `tool`.
`chatgpt` adds `search`, `fetch`; `aiChanges`, `what_changed`. Calls go via `/hooks/api/` (`via: 'ai'`); `PERSONAL` masked
(refusals too) without `personal`, `MONEY` without `money`, on direct calls too with `maskApi` (JSON only); `strike` hears a proven key's refusals. Wrong keys count on the limiter (`badkey|<ip>`); past it the address waits 60 s, no lookup. A paused key's secret: refused from memory 60 s. `signIn`: metadata, CORS. `MCP_MODERN`: 2026-07-28.
`mcpClientOf`, `modelOf` give `keys` the app and model said; the model goes on each key row.

## Startup, session and identity

- **`startup`** runs once per isolate on the first request past the door, before its session hook
  (IAM registers capabilities there); requests before it ends each run it; a failure answers that one
  and the next runs it; `/healthz` and identity-less requests never start it. A hook's
  `prepare(modules)` runs at load, outside a request's CPU.
- **`session` and `authorize`** plug in the permission model: the session hook runs after the
  identity, gets the request's `executionCtx` (so a page's inner calls share what it read), and its
  answer reaches the authorizer as the fourth argument and the handler as `ctx.session`; the fifth
  is `company` for a `company: true` route. Either may throw a `KitError`. Without IAM, the
  own-account authorizer gives the one owner every capability.
- **The identity** comes only from the runtime's `ctx.access` (Access on the Worker, "Protect all
  Workers", or an Access application in front): `readAccessIdentity` makes email, `user_uuid` as
  `subject`, `iat` as `signedInAt`, `audience: [aud]`, `door: 'worker'`; a record without email,
  subject or time (a service token) is none. Headers, `cf-access-*` included, are never read.
  `ctx.access` does not cross a service binding or reach a Worker with static assets; a client's
  Worker has neither.

## The local door

On the owner's computer, `localDoor: { enabled(env), page? }` stands in for Access when
`enabled(env)` (the template passes `!env.ACCESS_AUD`) and the host is `localhost`, `127.0.0.1` or
`[::1]` and carries no `cf-ray` (one that does came through Cloudflare); elsewhere it answers 404
and its cookie is no identity.

| Route | What it does |
|---|---|
| `GET /local/sign-in?next=` | `page(state)`, or a plain page |
| `POST /local/sign-in` | Takes `email`, sets `oltrem_local` (HttpOnly, SameSite=Strict), 303 to `next` |
| `POST /local/sign-out` | Clears it, 303 to sign-in |

Its identity is `door: 'local'` with no audience, accepted only for this door. A page without an
identity goes to sign-in, an API call gets 401. Access's record, when present, wins.

## The three handlers

| Handler | What it does |
|---|---|
| `fetch` | The pipeline, reads grouped: reads, and a `batch` of only reads, wait one turn and go as one D1 `batch`, the same read once (`groupReads`, `src/reads.ts`). `raw()` and writes go straight; a write (or a mixed batch) first sends the reads held; after a failure each call runs alone. Calls a page sends side by side (`sendAll`) hold their writes too (`besideEnv`). Deployed, the template wraps it in `readNearest` (`src/replicas.ts`): GETs read a near replica |
| `scheduled` | The `tick` (`@oltrem/core-jobs`), then each module's `scheduled`; one error reported, the rest still run. Parts are read if a module has a `scheduled` |
| `queue` | Each envelope dispatched on `type`, then `onHandled` (outbox marks it done), ack; a throw or unknown type retries after `retryDelay` (30 s doubling, an hour at most), five tries span ~15 minutes, then the dead-letter queue |

With `off` (`@oltrem/core-config`), read once per request: a part's `/api/<id>/` and `/hooks/<id>/`
answer 404 `KIT-E-0404`, `/healthz` leaves it out, `partsOff` rides on the request for the screens,
its `scheduled` is skipped and its events are acknowledged without `onEvent` or `onHandled`, so the
outbox sends them again once it is back.

## Tests

Inside the Workers runtime with a sample module of every route shape and one echoing the session
hook: `test/app.test.ts` (the pipeline, hooks, shed, limiter, metrics),
`test/identity.test.ts`, `test/local-door.test.ts`, `test/key-calls.test.ts` (API keys, idempotency),
`test/worker.test.ts` (the handlers and retries), `test/parts.test.ts` (parts off), and
`test/inner.test.ts` (the inner call: one pass, same refusals, told to `onChange`, the fallbacks).
`test/replicas.test.ts` (sessions); `groupReads` is tested in the client template's
`test/worker.test.ts` and `side-by-side.test.ts`.

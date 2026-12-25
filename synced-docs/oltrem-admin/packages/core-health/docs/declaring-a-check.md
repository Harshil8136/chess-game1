---
title: "@oltrem/core-health: declaring and running checks, status pages, watched addresses, tables, tests"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/core-health/src/health.ts, watched.ts, test]
---

# @oltrem/core-health: declaring and running checks, status pages, watched addresses, tables, tests

> Part of [the @oltrem/core-health README](../README.md).

## Declaring a check

```ts
export const notes = defineModule({
  id: 'notes',
  version: '1.0.0',
  health: [
    {
      id: 'notes.store',
      lane: 'storage',
      summary: 'The notes table answers',
      run: async (env) => {
        await env.DB.prepare('SELECT 1 FROM notes LIMIT 1').first();
        return { status: 'ok' };
      },
    },
  ],
});
```

| Field | Rule |
|---|---|
| `id` | `<module>.<name>`, stable: the key of its row |
| `lane` | The group on the page (`storage`, `email`, `access`): lower-case letters, digits, dashes |
| `summary` | A few words for Status: each row's name, `/checks` hands it in as `summary` |
| `every` | Optional interval (`5m`, `1h`), else `CHECK_EVERY` (15m); a check that failed runs on every run until it passes |
| `run(env, ctx)` | `{ status: 'ok' \| 'warn' \| 'fail', message? }`; a throw, no answer in `DEFAULT_TIMEOUT_MS` (5 s) or another shape is a failure with the reason |

`@oltrem/core-module` refuses a bad id, lane, interval or summary when the module loads.

## Running the checks

```ts
const health = createHealth<Env>({ bindings: (env) => ({ db: env.DB }), modules, report });
modules.push(health.module);
```

The `health` module has the job `health.run` (`HEALTH_EVERY`, 5m) and routes under `/api/health`
behind `health.read` (bit plane 6): `GET /checks` (every listed row), `GET /budgets` (each budget
as `items`, the `plan`, its `limits`, the `queue` backlog, and `key` while a missing key
leaves them unmeasured), `GET /requests` and `GET /requests/key/:subject`
([request figures](cloudflare-plans-budgets.md#request-figures)). Home's Status card is a module
part (how many fail or need a look). The Status page reads a pass older than 30 minutes (`STALE_MS`) as
"Not run lately": grey, and counted apart from need a look in its hero card (ring, title), lanes and AI
report alike; a cause card says once that the timer stopped. Lanes are closed but the worst, and a
check's Turn off is in its lane's menu.

Each run takes checks waiting to confirm a failure, then checks never run, then the longest
overdue, at most `CHECKS_PER_RUN` (12); the rest come five minutes later. A run with nothing to
confirm answers `'idle'` and sleeps `HEALTH_IDLE` (30m); a first failure brings it back in five
minutes, so a problem opens within about 35. Run now checks at once.

Rows are written in one batch only when a check's status, message (first `MESSAGE_MAX`, 400
characters) or failure count changed, plus one row `STAMPS_ID` (`~checked`, never listed) holding
when each check last ran, with its failures; a run reads it, the open problems and the checks it takes. A pass or warning resets the count. On the second failure `onOpen(row, env)` is called once; on the next pass `onClose(row, env)`; a hook's failure
goes to `report(error, checkId)` and the run goes on.

`POST /checks/:id/run` (Check again) runs one check as the job does, so two
failures open its problem and a pass closes it; a check run in the last `CHECK_AGAIN_MS` (60 s) is
answered, not run (`ran: false`), and that minute is the lease: of two presses at once one runs. `POST /checks/run` with a `lane` runs all of its checks in one go. Unknown or switched-off ids are 404; `mayRun(ctx)` narrows it (the template: `alerts.manage`). `problemOf(row, how)` words the
alert: title is lane and first sentence of the message; `how` gives its fix (else Check again), what to do and the page (else Status).

`run(env, ctx)` runs every check at once and returns the ids by status, opened and closed.
`list(env)` returns rows by lane then id, leaving out undeclared checks, from KV `health:checks` (`CHECKS_KEPT_MS`; D1 on a miss). Given `off`
(`@oltrem/core-config`), a switched-off module's checks (or a check whose own id is off) are not run
or listed, and an open problem of theirs, or of an undeclared check, is closed through `onClose`.

## Service status

Given `statusPages` (`pages(env)`, and `fetch` for tests), the check `health.status-pages` (lane
`services`, `STATUS_PAGES_EVERY`, 30m) reads each page's `<page>/api/v2/status.json` side by side,
`STATUS_PAGE_MS` (3 s) each, at that address only, 16 KB at most. The template names Cloudflare's
page and those of the email services with a `status`. Only a major or critical outage warns; a
minor problem is OK in the page's words; a page that does not answer is said and stays OK. Outside
words are kept plain, 80 characters. It is an extra that starts off; off, no page is asked.

## Database changes applied

Given `migrations` (the files of `migrations/kit.json`), `health.migrations` (storage, 1h) fails
naming the first missing from `oltrem_migrations`. It never stops the portal.

## The databases look after themselves

Given `budgets`, `health.database` (storage, 1d; `src/care.ts`) fails naming the tables whose
records point at one that is gone, in each database. It also reads yesterday's 25 heaviest
statements from Cloudflare and, at most once a day, makes the index a plan shows is missing, named
`auto_…`: tables up to `TABLE_ROWS` (20,000) rows, `MOST_INDEXES` (10) a database, only while
under half of the day's writes are spent. One SQLite does not use goes at once; one that saves
under 30% of the rows, or that
another heavy read goes through, goes after a full day. What was tried is in KV `health:care` for 30 days. A
migration that drops a column drops the `auto_` index on it first, or it fails.

## Web addresses to watch

Given `watched` (`addresses(env)`, and `fetch` for tests), the check `health.addresses` (lane
`services`, `WATCHED_EVERY`, 15m) and the Owner's setting `health.watched_addresses`
(`WATCHED_SETTING`): up to `WATCHED_MAX` (10) lines, each `https://…`, optionally ` | ` and words
its page must hold (`https://shop.example.com | Add to cart`).

| Result | When |
|---|---|
| Fail (two runs open an alert) | Not 2xx, no answer in `WATCH_WAIT_MS` (4 s), unreachable (cause named), or the words not in the first `WATCH_BYTES_MAX` (64 KB, case ignored) |
| Warn | Slower than `WATCH_SLOW_MS` (2 s), or a 3xx (not followed; where it goes is named) |
| OK | Otherwise, or no lines |

Only public addresses (`publicAddress`, as the developer module's webhooks): `https://`, no user or
password, a dotted name, not a number or an inside name (`.local`, `.internal`, `.corp`). Messages
show host and path, never the query.

## Tables

| Migration | Table | Columns |
|---|---|---|
| `0009` | `oltrem_health` | `id`, `module_id`, `lane`, `status`, `message`, `checked_at`, `ms`, `failures`, `open_since`; written only by the job |
| `0014` | `oltrem_budgets` | `id`, `used`, `day`, `measured_at`, `tried_at`, `problem`; written only by `health.measure` |

## Tests

| File | What it proves |
|---|---|
| `test/health.test.ts` | Rows; a problem opens on the second failure, closes on a pass; throws and timeouts recorded; undeclared rows left out; the tick's job; the contract's refusals |
| `test/budgets.test.ts` | A stand-in for Cloudflare: every figure read, warn and fail lines, jobs paused and resumed, a missing key named with its fix, Workers Paid, the queue's backlog |
| `test/status-pages.test.ts` | Only with pages; minor OK, major warns; no answer or another shape said and OK |
| `test/watched.test.ts` | Each failure and warning; public addresses only; the query never shown |
| `test/parts.test.ts` | A switched-off module's checks not run or listed, its problem closed |
| `test/check-again.test.ts` | Check again: a minute's rest, 404 and 403, a pass closing; `problemOf` titles, fixes and What to do |

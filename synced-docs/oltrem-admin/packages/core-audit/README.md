# @oltrem/core-audit

The one audit log of a client Worker: who did what, to what, with what outcome. One writer, one
table (`oltrem_audit_log`, migration `0003`), written after the response, every row hashed so a
changed row is found, never a secret. A row has a `kind` (`kindOf`). The module adds the page's routes, the export, the 90-day archive and the optional daily seal.

## Recording

```ts
const audit = createAudit({ db: env.DB });

// in a route, after the work: the write runs under waitUntil (plan 11)
audit.after(ctx.waitUntil, {
  actor: identity.email,
  actorKind: 'person',
  action: 'settings.update',
  target: key,
  outcome: 'ok',
  details: { from, to },
  requestId: ctx.requestId,
}, report);
```

| Field | Rule |
|---|---|
| `actor` | An email for a person or the vendor, a job or module name for the system |
| `actorKind` | `person`, `system` or `vendor` |
| `action` | `<module>.<verb>`, lower case |
| `target` | What it was done to, as the module names it |
| `outcome` | `ok`, `refused` or `failed` |
| `details` | Short plain facts, `DETAILS_LIMIT` (4 KB); a field named like a credential (`password`, `token`, `apiKey`, `client_secret`) at any depth is `KIT-E-1102` |

A bad entry is `KIT-E-1101` in the request; only the write is deferred. `record(entry)` writes at
once, for jobs. A module row also carries `name` (the record's name then, shown under "To what"),
`changes` (`{ field: { from, to } }` from `changesOf(before, after, fields?, personal?)`), and
`placeName` or `person`. `changesOf` cuts each side to `FACT_LIMIT` (120), names at most
`CHANGES_LIMIT` (10) fields with the rest in `more`, drops credential-like fields, and keeps a
`personal` field as `{ hidden: true }`, since the log is kept for good and not erased by a privacy
request. `shortFact` cuts one value (a list to `LIST_LIMIT`, 40). `recorded` (`@oltrem/iam`) hands a
module's work `note(facts)`, written whatever the outcome.

## The automatic row

```ts
const app = createApp({
  // ...
  onChange: createChangeAudit({ db: (env) => env.DB, actorKind: (session) => 'person' }),
});
```

The pipeline's `onChange` (`@oltrem/core-http`) is written as a row after the response:

| Field | Value |
|---|---|
| `action`, `target` | The route's `action` (or method and fixed segments), its last parameter |
| `outcome` | `ok` under 400, `failed` from 500, `refused` between (permission and schema refusals too) |
| `actor` | The caller; `outside` (system) for a call refused before anyone was let in |
| `details` | `method`, `route`, `status`, `ms`, and when present `code`, `reason`, `fields`, `download`, `bytesOut`, `notLoggedBefore` |

Every row of a request, a module's own too, gets what the pipeline noted (a fact the module gave
wins; a job's row gets none): `ip`, `country`, `region`, `city` (never finer), `asn`, `network`,
`browser`, `agent` (160 characters), `via` and `key` (an API key's public id; `local` on the owner's
computer) and `session` (the IAM device id).

Rows are written for every change, a read refused outside a page's render, a read that handed a
file over, a read marked `audited` (connected data, `audit.read`, PCI DSS 10.2.1.3) and every API
key call. Reads and a known caller's refusals are held back so a stolen key cannot spend the daily
writes: the same one is quiet for `SAME_READ_QUIET_MS` (10 minutes), a caller writes
`READ_ROWS_A_MINUTE` (10) a minute per isolate, outside refusals share it per address then
`OUTSIDE_ROWS_A_MINUTE` (5) and `OUTSIDE_ROWS_A_DAY` (200, then hourly), and what waited is counted
as `notLoggedBefore` (`src/share.ts`). Changes made, downloads, faults and the key door's own rows
(`more`) never wait; a route marked `repeats` (upload parts) waits like a read. A module's own row for the request wins (`takeRecorded`, newest 512 ids).

## The public addresses

`createHookAudit` is the app's `onHook`: each hook call is a row by `outside` (system),
`<module>.received`, target what the handler noted, the `HookCall` facts (core-http) and the
handler's notes. At most `HOOK_ROWS_A_MINUTE` (30) a route per isolate, `HOOK_UNKNOWN_A_MINUTE` (5)
for an address that does not exist; the rest are counted on the next row.

## Reading and checking

`list({ actor, action, target, module, outcome, kind, q, count, since, until, before, limit })` pages
newest first (`kind` `people`, `automatic`, `keys` or `ai`, a key call through the AI door; `q` anywhere, `%` and `_` literal; `count` adds counts
across every page) with a `before` cursor. `range(since, until, limit)` gives a range oldest first.
`verify({ from, to })` recomputes each row's hash and names those that no longer match, returning the
stored hashes for the seal. The hash covers every field but the sequence; details are canonical
JSON. `changesAfter(db, { after, modules })`: changes after a seq (AI `what_changed`) through
`oltrem_audit_log_kind`, at most `FEED.scan` rows. Key and AI reads are counted per minute
(`oltrem_audit_reads`); refusals stay rows.
`actionPatterns(raw, most)` checks what a webhook or an automation listens for (`*`,
`<module>.*` or one action) and `matchesAction(patterns, action)` matches an action to them.

## The audit module

```ts
const audit = createAuditModule<Env>({
  db: (env) => env.DB,
  bucket: (env) => env.FILES,
  actorKind: (session) => (asSession(session).access.kind === 'vendor' ? 'vendor' : 'person'),
});
// audit.module goes in the client's module list, on bit plane 9
```

| Route | Needs | What it answers |
|---|---|---|
| `GET /entries` | `audit.read` at the company | Each reading is a row (`audit.read`). 50 newest first, narrowed by `outcome`, `module`, `actor`, `target` (indexed), `action`, `since`, `until`, `kind`, `ip`, `asn`, `key`, `session`, `signal` (`downloads`, `flagged`, `probes`, `sensitive`, `signins`: `SIGN_IN_ACTIONS`), `q` (100 characters); `count=1` adds `counts`, `signals`, `days` (reader's clock by `offset`, over `countSince`) and `reads`; `before` pages; `errors`, `byStatus`: codes in words |
| `GET /mine`, `/section?module=` | `audit.self` | As `/entries`: one's own rows; a managed section's |
| `GET /since?at=` | `audit.read` at the company | Home's What changed: others' changes that went through since `at` (a day back, `SINCE_DAYS` 7 at most), by action, the first `SINCE_KINDS` (6) with counts and the total; not the asker's, refusals, system or sign-ins; one grouped read; an extra that starts off (`audit.since`) |
| `GET /seals` | `audit.read` at the company | The newest 30 seals and whether each holds |
| `GET /export?since=&until=` | `audit.export` (admin) at the company | Whole UTC days as CSV, `EXPORT_MAX` (10,000) rows, through `csvFile`; recorded as `audit.export` |

Home's card (a module part): the last 24 hours' rows and the seal, nothing about the seal while
`sealing` answers false.

| Job | Pace | What it does |
|---|---|---|
| `audit.seal` | Daily | Closes yesterday (UTC): the previous seal's hash and each row's, in order (`chainHash`); an empty day too. Into `oltrem_audit_seals` (migration `0016`) and `logs/audit/<day>.json` |
| `audit.recheck` | 15 minutes, idle 6 hours | Rechecks the newest `RECHECK_SEALS` (7) not checked since midnight, oldest check first; a changed, removed or added row or a differing copy marks it broken. At most `RECHECK_ROWS` (200) rows a run; a larger seal is checked whole by the database (`group_concat ... ORDER BY seq`) then in parts, its place kept at `logs/audit/recheck.json`; about 2,700 rows a day keep up |
| `audit.archive` | Hourly, idle daily | Keeps `KEEP_DAYS` (90) in D1: older rows, oldest first, `ARCHIVE_ROWS` (1,000) a run, one UTC day at a time, written whole with hashes to `logs/audit/rows/<day>/<first seq>.json` (`ARCHIVE_PREFIX`) before removal, by the same bounds as the read |

The seal is an extra (`audit.seal`) that starts off; off, the seal, recheck and `audit.sealed`
stop and the log keeps every row. `audit.sealed` (lane `audit`) fails on a broken seal, warns before
the first and when the last is over two days old (its message points at Features). `audit.refused`
(extra `audit.watch`, off at first) fails on one address refused `REFUSED_ALERT` times in
`REFUSED_WINDOW_MS`; `audit.sensitive` (same extra) on a person's sensitive change in
`SENSITIVE_WINDOW_MS`. The export reads archive files for older days, at most `ARCHIVE_FILES` (40), and fails by name (`KIT-E-0500`) on a
missing or wrong file. Sign-in rows (`SIGN_IN_ACTIONS`) are taken out of the files after
`SIGN_IN_KEEP_DAYS` (365, the owner's 12 months) by the same job, `SIGN_IN_FILES_A_RUN` (5) files a
run from `SIGN_IN_PLACE`; a file that does not read fails the run by name. Other archived rows are personal data kept in the bucket until removed by hand;
the privacy search reads only the database's 90 days.

## Tests

Inside the Workers runtime on a local D1: `test/audit.test.ts` (rows, hashes, refusals of bad
entries, credential fields, filters, signals, paging), `test/changes.test.ts` (the automatic row,
held-back reads), `test/hooks.test.ts` (hook rows, their limit), `test/module.test.ts` (seals,
rechecks, What changed, entries, access, the archive, the export, the checks, Home).

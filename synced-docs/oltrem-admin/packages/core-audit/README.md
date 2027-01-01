# @oltrem/core-audit

The one audit log of a client Worker: who did what, to what, and how it ended. One writer, one
table (`oltrem_audit_log`, migration `0003`), written after the response, every row hashed, never a secret. A row has a `kind` (`kindOf`). The module adds the routes, export, archive and optional daily seal.

## Recording

```ts
const audit = createAudit({ db: env.DB });

// in a route, after the work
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
| `actor` | An email, or a job or module name for the system |
| `action`, `target` | `<module>.<verb>`; what it was done to |
| `details` | Short facts, `DETAILS_LIMIT` (4 KB); a credential-like field (`password`, `token`, `apiKey`) at any depth is `KIT-E-1102` |

A bad entry is `KIT-E-1101`. `record(entry)` writes at once. A module row
also carries `name`, `changes` (`{ field: { from, to } }` from `changesOf(before, after, fields?,
personal?)`: sides cut to `FACT_LIMIT` (120), at most `CHANGES_LIMIT` (10) fields, credential-like
fields dropped, a `personal` field kept as `{ hidden: true }`) and `placeName` or `person`.
`recorded` (`@oltrem/iam`) gives a module's work `note(facts)`.

## The automatic row

`createApp`'s `onChange: createChangeAudit({ db, actorKind })` writes a request's row after the response:

| Field | Value |
|---|---|
| `action`, `target` | The route's `action` (or method and fixed segments), its last parameter |
| `outcome` | `ok` under 400, `failed` from 500, `refused` between |
| `actor` | The caller; `outside` (system) for a call refused before anyone was let in |
| `details` | `method`, `route`, `status`, `ms`, and when present `code`, `cap`, `reason`, `fields`, `download`, `bytesOut`, `notLoggedBefore` |

A request's rows get what the pipeline noted (a module's own fact wins): `ip`, `country`, `region`, `city` (never finer), `asn`, `network`,
`browser`, `agent`, `via` and `key` (an API key's public id) and `session` (the IAM device id).

A request the same-origin check stops and a signed-in person's 429 (`hourly`) are one row a caller,
kind and hour, held by the row's id.
Rows are written for every change (not a call marked `asRead`: a preview), a refused read (in a
page's render only a record's, once a day), a file handed over, a read marked `audited` (PCI DSS 10.2.1.3) and every API key call.
A page of a section closed to a person is `<module>.open-page` (core-http `pageRefused`; `daily`: one row a person, page and UTC day,
held by its id, so no copy or retry adds one).
Reads and a known caller's refusals are held back so a stolen key cannot spend a day's writes (`src/share.ts`):
the same one is quiet for `SAME_READ_QUIET_MS` (10 minutes), a caller writes `READ_ROWS_A_MINUTE` (10)
an isolate, outside refusals `OUTSIDE_ROWS_A_MINUTE` (5) and `OUTSIDE_ROWS_A_DAY` (200, then hourly); waits count as `notLoggedBefore`. Changes, downloads, faults and the key door's
rows never wait. A module's own row for the request wins (`takeRecorded`). A person's form that missed something
(422) is a routine row, not under Needs a look (`src/asked.ts`).

## The public addresses

`createHookAudit` (`onHook`): a hook call (not a page's own `/ui/` file) is a row by `outside`, `<module>.received`, with the
`HookCall` facts and notes. At most `HOOK_ROWS_A_MINUTE` (30) a route per isolate, `HOOK_UNKNOWN_A_MINUTE` (5)
unknown; a day 2,500 in all (refused half; 1,000 a route), then one an hour; no refused GET; rest counted.

## Reading and checking

`list({ actor, action, target, module, outcome, kind, q, count, since, until, before, limit })` pages
newest first (`kind`: `people`, `vendor`, `automatic`, `portal`, `outside`, `keys`, `ai`; `q` anywhere, literal; `count` adds counts
across every page) with a `before` cursor. `range(since, until, limit)` is oldest first.
`verify({ from, to })` names the rows whose hash no longer matches: it covers all but the sequence, `kind` and `fold`; details are canonical JSON. `changesAfter(db, { after, modules })`: changes after a seq (AI `what_changed`), at most `FEED.scan` rows. Key and AI reads are counted per minute (`oltrem_audit_reads`); refusals stay rows.
`actionPatterns(raw, most)` checks what a webhook or an automation listens for (`*`,
`<module>.*` or one action) and `matchesAction(patterns, action)` matches an action to them.

## Folds and counts

Migration `0184`: a repeatable row carries `fold` (`foldKeyOf`: `p|actor|action|outcome|code` refusals and failures, `r|actor|action` routine reads, `s|actor|action` key, AI or relay sign-in refreshes; not hashed). A trigger upserts `oltrem_audit_fold` (per UTC day and key: count, first and last row, hours `h`) in the write's transaction: one extra write, the fold or the `oltrem_audit_log_single` partial index. A 403 row carries `details.cap`, the capability missing (`KitError.cap`).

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
| `GET /entries` | `audit.read` at the company | Each reading: a row. 50 newest first, narrowed by `outcome`, `module`, `actor` (an email, or its mark `actorMark`, as links carry it), `target` (indexed), `action`, `since`, `until`, `kind`, `ip`, `asn`, `key`, `session`, `signal` (`downloads`, `flagged`, `probes`, `sensitive`, `signins`: `SIGN_IN_ACTIONS`), `q` (100 characters); `count=1` adds `counts`, `signals`, `days` (by `offset`, over `countSince`), `reads`; `errors`, `byStatus` name codes. `group=1` (unfiltered) folds repeats: `items` mix rows and `{type:'group', key, day, n, cadence, spark, sample}`, with `counts`, `days` per class from `oltrem_audit_day` and `countedTo`; `range` 24h to 90d (7d); `fold=<key>&day=` lists a line's rows. A page: 2 queries, about 45 rows |
| `GET /map?since=&until=&step=` | `audit.read` at the company | Counts by actor, class and `step` minutes: 8 `lanes`, then `more`; folds by their hour; `tape=1`: by section too, by record for two days, and the last 90 `days` |
| `GET /entry?seq=` | `audit.read` at the company | One row, the sign-in's around it, `browser`'s days, `day` (their entries a minute), `record`'s others, `proof` |
| `GET /mine`, `/section?module=`, each `/entry` | `audit.self` | The same: one's own rows; a managed section's |
| `GET /since?at=` | `audit.read` at the company | Home's What changed: others' changes since `at` (`SINCE_DAYS` 7 back at most), by action, the first `SINCE_KINDS` (6) with counts and the total, of the newest `SINCE_LOOKED` (1,000) changes; `cut`: there are more; extra `audit.since`, off at first |
| `GET /newest` | `audit.self` | The random id of the newest change (not a reading, sign-in or own look; `all=1`: sign-ins too), for Home's ETag |
| `GET /seals` | `audit.read` at the company | The newest 30 seals and whether each holds |
| `GET /export?since=&until=` | `audit.export` ("Download the audit log") at the company | Whole UTC days, `EXPORT_MAX` (10,000) rows, `format=csv\|json`, `addresses=1` keeps each IP (off: dropped, network and place stay); streamed in batches of 500; one `audit.export` row; over `BIG_DOWNLOAD` (1,000) rows `audit.big-download` fails |

Home's card: the last day's rows and the seal.

| Job | Pace | What it does |
|---|---|---|
| `audit.count` | 15 minutes, idle 3 hours | Adds new rows (200 a run) to `oltrem_audit_day` by UTC day and `classOf` class; always on |
| `audit.seal` | Hourly, idle daily | Closes each finished UTC day after the last seal, at most `SEAL_DAYS_A_RUN` (7) a run: the previous seal's hash and each row's, in order (`chainHash`); an empty day too. Into `oltrem_audit_seals` and `logs/audit/<day>.json` |
| `audit.recheck` | 15 minutes, idle 6 hours | Rechecks the newest `RECHECK_SEALS` (7) not checked since midnight, and one older one a day; a seal that does not follow from the one before, a changed, removed or added row or a differing copy marks it broken. At most `RECHECK_ROWS` (200) rows a run; a larger seal is checked whole by the database, then in parts from `logs/audit/recheck.json` |
| `audit.archive` | Hourly, idle daily | Keeps `KEEP_DAYS` (90) in D1: older rows go, `ARCHIVE_ROWS` (1,000) a run and one UTC day at a time, to `logs/audit/rows/<day>/<first seq>.json`; its folds and day counts go too. Then the other logs, below |

Always on, no switch: the seal, its recheck, `audit.sealed` (fails on a broken seal, warns when none
was made for over two days), `audit.refused` (one address refused `REFUSED_ALERT` times in
`REFUSED_WINDOW_MS`) and `audit.big-download`. The extra `audit.watch` (off at first) holds
`audit.sensitive` (a person's sensitive change in `SENSITIVE_WINDOW_MS`) and `audit.new-problem` (a
refusal or failure key with a fold row today and none in the 7 days before, once the log is a week old). The export reads at most `ARCHIVE_FILES` (40) archive files and fails by name (`KIT-E-0500`) on a bad one. Sign-in rows (`SIGN_IN_ACTIONS`) leave the files after `SIGN_IN_KEEP_DAYS` (365), `SIGN_IN_FILES_A_RUN` (5)
files a run from `SIGN_IN_PLACE`.

## The log archive

A module declares its log tables under `logs` (`LogTable` of `@oltrem/core-module`) and never
deletes from them; a delete by hand runs `leaveLog` first, in its batch. `log-archive.ts` writes old rows to
`archive/logs/`, reads the file back, and removes them only on a match; `oltrem_log_files` lists
each file, its hash and people (privacy search). After 24 months (`LOG_KEEP_MONTHS`) a month waits:
`POST /archive/delete` (`audit.archive`, Vendor floor) approves it, audited, unless `settings.keep_logs` is on.

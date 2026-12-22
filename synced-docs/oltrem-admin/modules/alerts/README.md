# @oltrem/alerts

Platform alerts: a problem the portal finds, raised once by its key and emailed to the people the
settings name. Raised again while open, it counts up and is not emailed again. In the quiet hours a
warning is held and sent with the others when they end; a critical one goes at once. The check or
code that raised it resolves it; a manager may resolve any open one by hand (a check still failing
opens it again on its next run, emailed unless muted).

## Using it

```ts
const alerts = createAlerts<Env>({
  db: (env) => env.DB,
  config: settingsFor,
  send: async (env, message) => {
    /* hand { to, subject, text, key } to email; a throw keeps the alert for the next try */
  },
});
await alerts.raise(env, { key: 'health.backup.fresh', source: 'backup', severity: 'warning', title: 'No fresh backup' });
await alerts.resolve(env, 'health.backup.fresh');
```

Mount `alerts.module` beside IAM; it does not depend on email. The client template sends through
`@oltrem/email` with the plain `alerts.notice` template, and raises a warning for each System health
problem (a check failed twice in a row), resolved when it passes. Every email opens "Hello,", names
each alert with severity, detail and open time, and ends with the Alerts page's address (`address`,
else `PUBLIC_HOST`) and `mainInbox`.

## Server errors

`alerts.reportError(env, { error, area, ref })` keeps a server error as a warning, so none is lost
to Workers Logs' sampling; it never throws (a failure goes to the module's `report`, and the next
occurrence writes both).

| Part | What it does |
|---|---|
| Key | `error.<area>.<fingerprint>`: name and message without numbers, long ids and quoted values, hashed to 7 characters, so one failure counts up on one alert |
| Title | A kit error's definition title, else "An unexpected error", then the area in brackets |
| Detail | The message with its code, a kit error's action as "What to do", the reference, last seen, 15 lines of stack (`DETAIL_MAX` 2,000) |
| Pace | One write a key a minute per isolate (`ERROR_WRITE_EVERY_MS`, `ERROR_KEYS_MAX` 200 keys), the occurrences between added to the next |
| Ending | The release job resolves one not seen for a day (`ERROR_QUIET_MS`); `resolveErrors(env, area)` closes every open error of exactly that area at once |

A server error whose `status` is 400 to 499 is the caller's fault, not the portal's: `reportError` raises nothing for it (`clientFault`).

The client template's `report`, which every module and the pipeline call, prints the error and
hands it to `reportError` under `waitUntil`.

## The email and the job

| `notified` | Means |
|---|---|
| `sent` | Handed to email, which sends it or holds it until a provider is ready |
| `held` | A warning in the quiet hours, sent by the job when they end (never, if resolved first) |
| `failed` | Email refused it; the job tries again |
| `none` | Nobody in `alerts.recipients`, or email is not set up yet (`send` answers false): only listed |

`alerts.release` runs every 5 minutes while an alert waits, sending every open held or failed one as
one message out of quiet hours (a failed send fails the run); it sleeps otherwise (`'idle'`, 6 h),
woken in the write that leaves one waiting (`wakeJobsStatement`). It deletes resolved alerts after 90 days
(`KEEP_RESOLVED_MS`). Waiting and resolved alerts are read through partial indexes.

## The Alerts page

`packages/screens/src/alerts.tsx` and `alerts-inbox.tsx` (round 25, an incident inbox): a warning
band when nobody is emailed (**Choose who is emailed**), a Today card (Open, Critical, Warnings,
Assigned and 24 hour bars by severity, in the viewer's zone), one row of segments (Open, Mine,
Unassigned, Resolved, with counts), search, and a Filter menu (severity, kind). Alerts of one part,
kind and title fold into a group (×N); the picked group (`?g=`) fills a side panel, sticky on a
computer and below the list on a phone. **Resolve all N** and Assign to me post the group's ids
(at most 100) to `POST /bulk`: one query, the same `alerts.manage` check as one alert. Each alert
of the group keeps its own row below, opened in place (UTC only in the technical details).

| Part | What it does |
|---|---|
| Segments | View (Open, Mine, Unassigned, Resolved; `?show=critical` and `all` still read) and, in Filter, severity and kind (Checks, Errors, Account access); a search over title, detail, section, key, assignee and note |
| A row opened | Observed activity, Recommended response (for account access, what to do if it was them or not), the facts in one band, technical details folded (fingerprint with Copy, id, source, UTC times), an internal note |
| Actions (`alerts.manage`) | Assign to me or Unassign; Resolve incident, which asks why (`RESOLUTIONS`: Legitimate activity verified, Unauthorized activity contained, False positive, Duplicate, Problem fixed, Other with 200 characters), kept as `resolution`; Mute emails 1, 7 or 30 days or Unmute; Copy alert details |
| Ticked rows | A bar with the count and Clear selection: assign, resolve (Other for one alert only) or delete together |
| Delete (`alerts.delete`) | A resolved alert, through the kit's confirm dialog |
| The row above | Recipients, quiet hours, kept time and zone, **Edit notification settings** (recipients only for managers) |

A mute belongs to the key: a new alert under it is listed, not emailed, and a waiting one is
dropped; Unmute ends it for the key.

## Settings and routes

System settings an Owner changes on Settings, at once:

| Key | Default | What it holds |
|---|---|---|
| `alerts.recipients` | empty | Addresses, comma separated; while empty `oltrem deploy` writes the Vendor's (and a real Owner's), never changing a written list |
| `alerts.quiet_hours` | empty | `22-07`, may pass midnight; empty or the same hour twice is none |
| `alerts.time_zone` | empty | Quiet hours' zone; empty, the portal's |

Under `/api/alerts`; capabilities on bit plane 8: `alerts.read`, `alerts.manage`, `alerts.delete`
(every Owner role has it; any role can).

| Route | Needs | What it does |
|---|---|---|
| `GET /items` | `alerts.read` | Open alerts last seen first and the latest resolved (`limit` `RECENT` 30, at most 100; `before` pages; `more`), with `manage` and `remove`; `emailing` for managers |
| `POST /items/:id/acknowledge`, `/release` | `alerts.manage` | Take an open, untaken alert, or let one go; else 404 |
| `POST /items/:id/resolve` | `alerts.manage` | Resolve any open alert (`reason`, words), keeping `resolvedBy` (and as taker when nobody was) |
| `POST /items/:id/note` | `alerts.manage` | `{ note }`, `NOTE_MAX` 500, with who and when; empty clears |
| `POST /items/:id/mute` | `alerts.manage` | `{ days }` 1, 7, 30; 0 unmutes the key |
| `POST /items/:id/delete` | `alerts.delete` | A resolved alert for good; an open one is 404 |
| `POST /bulk` | `alerts.manage` | `{ action, ids }`: `acknowledge`, `resolve` or `delete` (resolved, `alerts.delete`), `BULK_MAX` 100; one audit entry; answers `done` |

Each is audited (`alerts.acknowledge`, `.release`, `.resolve`, `.note`, `.mute`, `.delete`). Module
parts: Home's card (open, critical), Needs you, Get started (done once someone is named), and
Reports' "Watched for you" (found, fixed, open; also emailed Mondays).
Needs you (`alerts.manage`) lists open alerts, at most `TODO_ALERTS` (5): untaken ones first,
critical first, then taken ones (noted "Taken by you" or "Taken by someone else", no Assign to me) until resolved;
each with its "What to do:" line and one press: its `fix` (an API route), else Assign to me. `FOLD_AT` (3) untaken of one kind fold into one row.

## The table

| Migration | Adds to `oltrem_alerts` |
|---|---|
| `0015` | One row an alert: key, source, severity, title, detail, state, `notified`, count, opened, last raised, emailed, acknowledged, resolved; a unique index keeps one open row per key, so a raise counts up in one statement |
| `0060` | A partial index of waiting alerts |
| `0064` | An index of resolved alerts, newest first |
| `0096` | `resolved_by`, `note`, `note_by`, `note_at`, `muted_until`, an index on key and mute |
| `0098` | `resolution` |
| `0104` | `fix`: the one press offered on Needs you, as JSON |

Not built: routes other than email; an alert emailed again while it stays open; snoozing.

## Tests

`test/alerts.test.ts`: quiet hours; the manifest; raised once, counted, resolved by key; held and critical in quiet hours, released after; refused emails retried; bad settings refused; the routes and acknowledge, audited; Get started; error fingerprints, one write a minute, errors resolved after a day or by area; resolve by hand, release, note, mute, delete, bulk; paging, `emailing`, the 90-day delete; the email's links; `reportError` never throwing.

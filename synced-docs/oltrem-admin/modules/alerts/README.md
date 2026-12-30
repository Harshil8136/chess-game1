# @oltrem/alerts

Platform alerts: a problem the portal finds, raised once by its key and emailed to the people the
settings name. Raised again while open, it counts up and is not emailed again. Warnings go together
at 8 AM (`alerts.warnings`); a critical one goes at once. What raised it resolves it;
a manager may resolve any open one (a check still failing opens it again).

## Using it

```ts
const alerts = createAlerts<Env>({
  db: (env) => env.DB,
  config: settingsFor,
  send: async (env, message) => {
    /* hand { to, subject, text, key } to email; a throw keeps the alert for the next try */
  },
});
await alerts.raise(env, {
  key: 'health.backup.fresh', source: 'backup', severity: 'warning', title: 'No fresh backup',
  detail: 'The newest backup is 3 days old.',
  todo: 'Open Backups and press Back up now.',
  page: { label: 'Open Backups', href: '/backups' },
});
await alerts.resolve(env, 'health.backup.fresh');
```

Mount `alerts.module` beside IAM. The client template sends through `@oltrem/email`
(`alerts.notice`) and raises a warning for each System health problem (a check failed twice in a
row), resolved when it passes. Every email ends with the Alerts page's address and `mainInbox`.

`detail` says what happened, `todo` what a person does, `page` where, and `fix` is a button that
posts one of the portal's `/api/` routes (never in the email). For each System health check the client
template keeps the cause in plain words (the title, on Status too; the raw answer stays in the
detail) and what to do in `src/check-advice.ts`; a test fails for a check with none.

## Server errors

`alerts.reportError(env, { error, area, ref })` keeps a server error as a warning; it never throws
(a failure goes to the module's `report`, and the next occurrence writes both).

| Part | What it does |
|---|---|
| Key | `error.<area>.<fingerprint>`: name and message without numbers, long ids and quoted values, hashed to 7 characters, so one failure counts up on one alert |
| Title | A kit error's definition title, else "An unexpected error", then the area in brackets |
| Detail | The message with its code, a kit error's action as "What to do", the reference, last seen, 15 lines of stack (`DETAIL_MAX` 2,000) |
| Pace | One write a key a minute per isolate (`ERROR_WRITE_EVERY_MS`, `ERROR_KEYS_MAX` 200 keys), the occurrences between added to the next |
| Ending | The release job resolves one not seen for a day, and other kinds that need nobody after `QUIET_AFTER` days; `resolveErrors(env, area)` closes every open error of exactly that area at once |

Nothing is raised (`noAlertFor`) for a `status` of 400 to 499, the caller's fault, nor for an error that carries `watched: true`, itself or its cause: a health check tells when it keeps happening.

## The email and the job

| `notified` | Means |
|---|---|
| `sent` | Handed to email, or everyone was emailed of it already (`told`) |
| `held` | For the 8 AM email or the end of the quiet hours; never sent if resolved first. Warnings (source `iam` waits for quiet hours only), and a critical one emailed under 3 hours ago (`FLAPS_MS`) |
| `failed` | Email refused it; the job tries again |
| `none` | Nobody in `alerts.recipients`, or email is not set up yet (`send` answers false): only listed |

`alerts.release` runs every 5 minutes while an alert waits, sending every open held or failed one as
one message, by the day once 8 AM (`alerts.time_zone`) has passed since the first opened; it sleeps otherwise (`'idle'`, 6 h),
woken with the new row and in the write that leaves one waiting. Resolved alerts go to the log archive
after 90 days (`ALERT_LOG`). Waiting and resolved alerts are read through partial indexes.

## The Alerts page

`packages/screens/src/alerts.tsx` (address, views), `alerts-inbox.tsx` (open rows),
`alerts-month.tsx` (sentence, 30 days, checks), `alerts-panel.tsx`. Alerts with one cause are one row
(`causesOf`, `partOf`; sign-ins together), critical first, then the newest.

| Part | What it does |
|---|---|
| The sentence | Causes that need you and right away, the oldest’s age, closed in 30 days |
| Open now | A row a cause: what to do, the `fix` (else its page) and **I’m on it**, people by name; one filled button. “N alerts” opens a cause in place (`?in=`), with **Resolve all N** (or Delete all N), at most 100 ids to `POST /bulk` |
| Filter | Search, the views (`?show=`), `?kind=`, warnings (`?sev=`) |
| The last 30 days | A line a part with alerts, open bars ending today; quiet parts in one line. A press opens the alert. More closed than listed: `/alerts/month` once |
| What is checked | The health checks of the parts the person may see (option `checks`), by a name of two to four words that opens the sentence, failing ones marked. **Check now** (`health.read` and manage) runs `health.run` |
| An alert (`?g=`) | A panel: what was seen, what to do, the times, note, the six reasons (`RESOLUTIONS`), mute 1, 7 or 30 days; under More the fingerprint, copy and Delete (`alerts.delete`) |

A mute belongs to the key: a new alert under it is listed, not emailed, and a waiting one is
dropped; Unmute ends it for the key.

## Settings and routes

An Owner changes these beside Alerts:

| Key | Default | What it holds |
|---|---|---|
| `alerts.recipients` | empty | Addresses, comma separated; while empty `oltrem deploy` writes the Vendor's (and a real Owner's), never changing a written list |
| `alerts.warnings` | `daily` | `daily`, one email at 8 AM; `now`, each as it comes |
| `alerts.quiet_hours` | empty | `22-07`, may pass midnight; empty is none |
| `alerts.time_zone` | empty | Their zone; empty, the portal's |

Under `/api/alerts`; capabilities on bit plane 8: `alerts.read`, `alerts.manage`, `alerts.delete`
(every Owner role has it; any role can). An alert only the Vendor can mend (vendors.ts: an error, or
a page of Status, Scheduled jobs or Deployments) is shown and mailed to the Vendor, and shown to who
holds `health.read`; one whose page is a server's, to who may open it.

| Route | Needs | What it does |
|---|---|---|
| `GET /items` | `alerts.read` | Open alerts last seen first and the latest resolved (`limit` `RECENT` 30, at most 100; `before` pages; `more`), with `manage` and `remove`; `emailing` for managers; `checks=1` adds `checks`, `checkNow` |
| `GET /month` | `alerts.read` | Open alerts and those closed in 30 days, at most `MONTH_MOST` 200 |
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
each with its "What to do:" line and one press: its `fix` (an API route), else Assign to me. `FOLD_AT` (2) untaken of one kind are one row with See alerts; one's own sign-ins stay a row with its answers.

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

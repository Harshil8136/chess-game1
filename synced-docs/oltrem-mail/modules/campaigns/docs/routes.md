---
title: "@oltrem/campaigns: routes, health, the warm-up, tables, settings"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/campaigns/src/module.ts, campaigns.ts, modules/campaigns/migrations]
---

# @oltrem/campaigns: routes, health, the warm-up, tables, settings

> Part of [the @oltrem/campaigns README](../README.md).

## The routes

Under `/api/campaigns`. `:id/` stands for `/campaigns/:id/`.

| Routes | Capability | What they do |
| --- | --- | --- |
| `GET /places` | `campaigns.write` | Where the person may start one |
| `GET /campaigns?status=&archived=`, `GET /campaigns/:id`, `GET :id/recipients?status=&page=` | `campaigns.read` | The list (name, stage, counters, `came`); one with counts, today, preview, `missing`, `files`; its people 100 a page (`more` if there is a next), by sending state or by what became of the message (`delivered`, `bounced`, `complained`, `unsubscribed`, `opened`, `clicked`, `notsent`) |
| `POST /campaigns`, `PATCH /campaigns/:id`, `DELETE /campaigns/:id`, `POST :id/test` | `campaigns.write` | A draft (`name`; or whole: `subject`, `body` or `design`, `listId` or a `group`'s people of now), its fields or `design`, sender (`campaigns.send` once sending), deleting (archives its design), a test |
| `POST :id/pictures` | `campaigns.write` | A letter's picture: JPEG, PNG or GIF, 1 MB, 30 each; public at `GET /hooks/campaigns/p/:campaign/:file`, gone with the draft |
| `POST :id/files?name=&mode=` (`everyone` or `each`), `DELETE :id/files/:fileId` | `campaigns.write` | A draft's files |
| `POST :id/use-list` (`listId`, `add`, `part`: a `field` and up to 20 `values`, '' being empty; kept as `listPart` for a copy or the same list again, null for all of it), `POST :id/remove-people` (`emails`), `GET :id/suggestions` | `campaigns.write` | A saved list, taking off waiting people, suggestions `{ items }` |
| `POST :id/fields` (`column`, `fallback` per field) | `campaigns.write` (`.send` while paused) | **Personalization** |
| `POST /campaigns/remove-blank`, `POST /campaigns/archive-finished`, `POST :id/archive`, `POST :id/unarchive` | `campaigns.write` | Tidying (answers `removed`, `archived`) |
| `POST :id/pace` (`perRun`, `dailyCap`, `hours`, `restDays`, `tracking`) | `campaigns.write` (`.send` once running) | Pace, hours, opens and clicks tracked (off unless `true`) |
| `GET /campaigns/stamp` | `campaigns.read` | Moves with what the page shows, audit row or not |
| `GET /campaigns/worth?kinds=` | `campaigns.write` | Worth writing about (`worth.ts`), from the portal's `worth`: finished jobs with pictures, open booking times, clients out of touch for 182 days; `quiet` on `POST /campaigns` takes those people |
| `GET /campaigns/by-list` | `campaigns.read` | Per saved list: when last mailed, and if one is sending or paused |
| `GET :id/live`, `GET /room`, `GET :id/report` | `campaigns.read` | Progress from one row; room today; by mailbox provider |
| `GET :id/results` | `campaigns.read` | The portal's average click rate; each side of a subject test; `replied`: people with an answer under its subject in a mailbox (null without Mail); `links` followed most; `sales` in the 30 days after; `clickers` (50 at most) and `called`, the rows with a call task |
| `POST :id/called` | `campaigns.write` | `{rows, undo?}`: marks who got a call task; nothing is sent |
| `POST :id/copy`, `POST :id/autosave`, `POST :id/ab` | `campaigns.write` | Duplicate, design as of now (`nonClickers`: who got it, no click, no answer); save a draft's name, subject, preview text, topic, letter (no audit; a change withdraws an ask); the A/B test |
| `GET :id/download` | `campaigns.send` | `<name>-results.csv`, audited |
| `POST :id/run` | `campaigns.run` | Answers `ran`, `busy` or `held` |
| `POST :id/start` (`at`), `/unschedule`, `/pause`, `/resume`, `/cancel`, `/decide` (`choice`) | `campaigns.send` | The stages; `start` answers `asked` or `approvedAlone` |
| `POST :id/approve` (`yes`, `note`) | `campaigns.approve` | Never one's own ask, unless nobody else may |
| `GET /suppressed?q=`, `POST /suppressed`, `POST /suppressed/remove` | `campaigns.send` (company) | The do-not-mail list |
| `GET /search?q=`, `GET /report?days=&to=` | `campaigns.read` | Search; the Reports tab |

`GET` and `POST /hooks/campaigns/u/:token` are the unsubscribe link; a broken, unknown or test link
answers a small page saying what to do. Audited: `campaigns.create`, `.update`, `.delete`, `.import`
(counts and columns, no address), `.attach`, `.detach`, `.use-list`, `.add-people`,
`.remove-people`, `.fields`, `.pace`, `.test`, `.start`, `.approve`, `.refuse`, `.decide`,
`.unschedule`, `.pause`, `.resume`, `.cancel`, `.download`, `.suppress`, `.unsuppress`, `.run-now`,
`.archive`, `.unarchive`; the system's `.run`, `.run-failed`, `.protect`, `.unsubscribe`,
`.resubscribe`, `.finish`.

## Health

All in the `email` lane.

| Check | What it says |
| --- | --- |
| `campaigns.reputation` (every 6 h) | Warns over `PAUSE_SPAM` 0.1% or `PAUSE_BOUNCES` 5% across seven days, once 100 were sent |
| `campaigns.timer` | Fails when a campaign has been due over `STALLED_MS` (20 minutes) with no run at all; a campaign waiting for a named reason is not counted |
| `campaigns.reports` | Warns when 20 or more were sent between two hours and `SILENT_MS` (30 minutes) ago with no report on any |

## The warm-up

A domain new to bulk mail sends `WARMUP` campaign messages a day: 50, 100, 150, 250, 400, 600,
900, 1,300, 1,800, 2,500, 3,500, 5,000, 7,000, 10,000, then only the other limits; every campaign
from it that UTC day counts. Day one is `email_domains.bulk_since`. A held campaign says which day
it is on. `campaigns.warmup` turns it off.

## Tables

| Migration | What it makes or adds |
| --- | --- |
| `0020` | `campaigns` (place, name, subject, message, merge fields, stage, start, portal address, link secret, who, when) and `campaigns_recipients` (row, address, name, fields, state, reason, key, when) |
| `0044` | Copies the old suppressions into `email_donotmail` |
| `0046` | `campaigns.sender_id` |
| `0049` | Template and version, saved list, pace and hours, version, approval, engine state, counters (people, sent, skipped, failed, unclear, today); a person's unclear time and version |
| `0050` | `started_by`, `rates_next`, `rates_over`, `n_bounced`, `n_complained`, `summary_at` |
| `1012` | `tally` and `run_log`; index `campaigns_recipients_row` |
| `1014` | `archived_at` |
| `1015` | `field_map` |
| `1020` | Drops `campaigns_suppressed` (widening the do-not-mail list once more); `campaigns_recipients_waiting` replaces the index by state |
| `1026` | `tracking` (0 by default: opens and clicks are not tracked unless the campaign says so) |
| `1038` | `topic` ('' by default: everyone; else only people with no topics chosen or this one) |
| `1040` | `welcome` (the rule as JSON, a form's or a date's, with how far people were taken); index `email_consent_signups` |
| `1043` | `list_part` |

Figures read `email_messages` by message key. Pages read the counters kept on the campaign;
providers' reports are kept in `tally` a minute while running, ten minutes after. A test holds the
rows read for 2,000 people (`test/campaigns.test.ts`, "rows read").

## Settings

All an Owner's.

| Key | Default |
| --- | --- |
| `campaigns.daily_limit` | 200 (1 to 100,000), under Brevo's free 300 |
| `campaigns.rest_days` | 0, off (to 30): skips who had another campaign since; `pace.restDays`: its own |
| `campaigns.chunk_size` | 25 every five minutes (1 to 1,000), capped by the plan's run |
| `campaigns.max_recipients` | 2,000 (1 to 50,000) |
| `campaigns.approval_over` | 1,000 (0 for none) |
| `campaigns.footer` | A line under the business details, which (`quotes.business_details`) are needed to start |
| `campaigns.warmup` | On |

`GET :id` also answers `gate` (the compliance items) and `audience` (`willGet`, `noConsent`; null on a long list).

# @oltrem/analytics

Reports (`/analytics`): the portal's activity in numbers and charts, read from the audit log, so
every module that audits is counted with no code of its own and a quiet day shows zero; the
company's website visitors from its connected analytics apps; and each module's own report section.

## Using it

```ts
import { createAnalytics } from '@oltrem/analytics';
import { pages as analyticsPages } from '@oltrem/analytics/pages';
import { withPages } from '@oltrem/core-module';

const analytics = createAnalytics<Env>({ bindings: (env) => ({ db: env.DB }) });
const modules = [iam.module, /* ... */ withPages(analytics.module, analyticsPages)];
```

`createAnalytics` returns the `store` and the module, on IAM and the audit log; no new binding, secret
or variable.

| Option | What it hands in |
|---|---|
| `timeZone` | The company's zone for the week of hours (UTC without it) |
| `web` | The website reports from the Apps page (`WebReport`, `src/types.ts`); the page's call hands in the company's clock and `waitUntil` |
| `webApps`, `webApp`, `webLive` | The apps with their logos; one app's full view (its report, its kind, the apps to move between) and its right now; null for an app that is not the company's |
| `webRecordings` | One PostHog app's recordings: the latest 50 visits, narrowed by a `show`, and one visit's steps; null for any other app |
| `webList` | One app's list (`of`): PostHog's errors, events, the latest 50 visitors never named, the answers in the website's privacy box; Cloudflare's security events and Workers; null for an app without it; `service` names its kind |
| `webReplay` | One PostHog recording for the player: its blocks, or a run of at most 20 streamed as sent; null for any other app |
| `modules` | The modules whose `report` sections are listed and whose money and steps the summaries read |
| `events` | More marks on the trend (the template: each day a version went live) |
| `alerts` | Where the morning check raises an unusual day |
| `send` | An email sender (template `analytics.message`); without it, no Monday summary or monthly report |
| `report` | Where a failure of `web`, `events` or a summary part goes |

`analytics.figures(env, period?, only?)` reads every module's (or `only` those named) `report` section as each company's first
Owner (this month so far by default), for Goals' job; never on a page view.

Two capabilities, bit plane `16`, held at the company itself: `analytics.read` and `analytics.export` (the Reports CSV; joins read).

## How it counts

`analytics.rollup` (hourly, every 3 hours when idle) adds the audit rows since its cursor
(`oltrem_meta` `analytics.seq`) to daily counts, `LIMITS.chunk` (5,000) rows a statement,
`chunksPerRun` (4) a run, each chunk read once and added up in the Worker, its three tables and the cursor in one batch, from the log's first row.

| Counted | By |
|---|---|
| Actions | Every row, by UTC day, action, outcome and kind of actor |
| Done automatically | Rows whose actor is the system |
| People active | Persons with a row that day, each once |
| Areas | The action's name before its first dot (`files.upload` is `files`) |
| Hours | Every row by UTC day, hour and kind of actor, on its own cursor (`analytics.hours_seq`), caught up a chunk at a time on an older portal; read on the company's clock |

`analytics.prune` removes counts past `keptDays` (455: a year and ninety days to compare). The log
is untouched; removing the cursors and rows rebuilds the counts.

## The Monday summary

An extra (`analytics.summary`) that starts off (migration `0074_parts_summary_off.sql` for saved
lists). The daily job counts the last full week (Monday to Sunday, UTC) against the week before and
emails each Owner (active, top role at the company, directly or by group, not blocked, `summaryTo` 5
at most) "Last week at" the company, as a letter (`summary.ts`) and as plain lines: what waits now
(the `todo` of each part in `SUMMARY_WAITS`: invoices overdue, quotes, bills, claims, time off, approvals, a bank
short, automations that stopped), what customers paid as the one big figure, the other money, the
steps from visit to payment, each website app's last 7 days, a line per `SUMMARY_LINES` work done
either week, people's changes and the people (the letter leaves out the steps and these two). All is read in-process once, as the first Owner,
after its route's check; a part that fails is reported and left out. It sends from Monday 01:00 UTC on the first run that finds the week unsent
(`analytics.summary_week`), keyed by week and Owner; a week with nothing sends nothing, and a
failed send fails the job and is made up the next day.

## The monthly report

An extra (`analytics.monthly`) that starts off (migration `0125_parts_monthly_off.sql` for saved
lists): the Monday summary's code for the last calendar month (UTC) against the month before,
"Last month at" the company, from the 1st at 01:00 UTC: same Owners, `send` and lines, without what waits, sections
read for the month's days against the calendar month before (the website: its last 30). Beside the alerts' "Watched
for you" it carries `backup`'s "Backed up" (copies made and failed, restore drills passed, days
since one passed) and `iam`'s "Who has access" (people who can sign in, added and switched off, API
keys in use). Marked in `analytics.summary_month`, keyed by month and Owner; a day not due costs
one read; an empty month is marked and sends nothing.

## Unusual days

An extra (`analytics.unusual`) that starts off (migration `0103_parts_unusual_off.sql`). With
`alerts`, the daily job compares yesterday's actions, and each website app's visitors (or page
views), with the same weekday's average over the four weeks before (`UNUSUAL.samples`, three at
least): a move of `share` (half) or more from a usual day of `least` (10) or more raises one
warning (`analytics.unusual`, "Tuesday 2026-12-08 had 75% fewer actions in the portal than a usual
Tuesday"); a usual day resolves it. The page shows it for the last full day.

## The page

| Path | Shows |
|---|---|
| `/analytics` | Tabs on the title's line: **Overview**, **Money**, **Website** when `web` is wired, **Portal use**, and under More **Customers**, **Work**, **Email**, **Services**, each where a module brings a section; an empty tab opens the Overview. `days=`, `from=`, `who=`, `metric=`, `area=` or `action=` without a tab is the activity view. A period row on every tab but the Overview and Portal use (`PERIODS` 7, 30, 90, and **Custom**: any 1 to 90 days of the last year against as many before, without audit links or website apps), **Earlier** and **Later** stepping by as many days (none on Website). Every trend is explorable ([the frame](../../packages/screens/docs/frame-3.md)). An area or action picked (`area=`, `action=`) narrows Activity to it under a **Showing** row (All areas, the area, the action) |
| Overview | A month (`month=2026-12`, a year back) against the same days of the one before, `src/overview.tsx`, its figures in `src/overview-data.ts`: money received adding up day by day with the goal (Goals, invoices' Paid; one line for each other currency, never added), or without invoices the first of bookings, quotes, forms, customers and tasks with anything counted; from visit to paid (two steps at least); what changed (four moves of a tenth or more, a count or share only with five behind it); who paid most; tasks done by person. Eight reads, ten queries at most; a part off or refused leaves no hole. Opened under 14 days ago with under five payments: `GET /firsts` and what the page can count |
| Portal use | A month: a square a day for each person, people's hours, what ran by itself, what was refused, from `GET /use` in one batch. "See every action" (`days=30`) is the activity view |
| Activity view | Whose work (`WHO`: everyone, people, automatic, vendor); six figures with moves, five switching the chart; **Each day**: one trend of that figure with the period before dashed, a day opening in the log, `MARKS` (campaigns out, invoices sent) and `events` as dotted lines, the days as a table; **What stands out** in sentences, with an unusual last day; **Who did the work** as bars; **When work happens** in shades; **By area** with trends, **Most frequent** in words, **People** (new, came back, busiest), **Work done**, **Refused or failed**, **Latest in the log** (10 rows, for a holder of `audit.read`, each opening its day). The panes stack in three columns (`PaneStacks`), in order on a phone. An area row opens that area's report, an action row its own, a refused row it on Refused, a part of Whose work that kind; in a focus the titles name it, Sign-ins goes when nil, New, Came back and the unusual day go, and people and hours are read from the log |
| Website | One app at a time, its board headed by its logo (`src/website.tsx`): figures and moves (events, goals, errors, stuck taps, recordings where counted, each linked to the app), "In plain words" sentences, a visitors trend, when visitors come (weekday by hour, on the company clock or the app's), right now, how visitors found the site, pages, where visitors are, what they use, how fast pages are (graded against Google's limits), where visitors got stuck, PostHog's funnel (steps picked in its Funnel steps pop-up, offered to a holder of `connect.analytics.manage`, saved through `POST /api/connect/analytics/:id/steps` and back to the same app), the recordings worth watching and the errors visitors met (each row opening it in PostHog), and events and goals, then Cloudflare's part for the domain (`src/edge.tsx`: requests, answers, cache, subdomains, countries with threats, security (never an address), bots, content, DNS, Email Routing, Turnstile, each opening Cloudflare, with "In plain words" sentences); a part shows only when the app counts it and opens the app's own page for it. **An app's view** (`?tab=website&app=`, the first app when none is picked): an Apps row of logos, each named on hover (apps sharing a logo are also said in words), the app's own pages (Overview; Settings, its connection's page with the key and Reconnect), the board read with every call of the request, its chart picked from Visitors or Page views, and right now read again every 30 seconds from `&live=1` (PostHog; nothing new answers 204, marked not current). **Recordings** (PostHog, `&part=recordings`): chips to narrow them (All visits, With errors, Stuck taps, Over a minute active, On a phone, and Left before the last step when a funnel has two steps), the latest 50 visits with a sentence each (device, country, pages, time active, errors, stuck taps, start and end), each watched in PostHog, and one visit (`&rec=`) as what happened in order (pages, taps, dead and repeated taps, forms, errors, events, where visitors left); **the visit plays in the page** (Play, or a time in the steps, fetches `/ui/replay.js`): Pause, a seek bar, 1× to 8×, quiet moments skipped. **Errors, Events, Visitors, Privacy choices** (PostHog, `&part=errors|events|visitors|choices`, `src/lists.tsx`): errors visitors met, most frequent first, each opening its issue in PostHog with its latest visit on Recordings; every event the site sent (PostHog's own in words) against the days before; the latest 50 visitors, never named, new and returning, each with their latest visit; the latest 50 answers in the website's privacy box (event `privacy_choice`: `choice` `accept` or `essential`, `seconds`), only accepted visits to watch. **Security, Workers** (Cloudflare, `&part=security|workers`): what its security stopped (30 days at most), counts by action and host, the latest 100 events, never an address or browser; each Worker's requests against the days before, CPU and errors, opening Cloudflare. **Protection** (Cloudflare, `&part=protection`): settings with Turn on (`POST /web/:id/protection`) and Cloudflare's scan. An address shows by path only. A kept copy says when it was read and why, with a link to the connection; a part the app did not give is named; a failed report says why, with a fix on Apps; with none connected, how to connect |
| Module tabs | The open tab's sections from `GET /api/<module>/report` as the person, side by side: figures with moves, a daily line with the period before, lists linking their pages, money in its currency; a 403 is left out, a failure said. Money opens on six months of money in, and out while Expenses is on in the same currency, the pressed month's payers, what brought them (each payer's CRM source), costs, and what is owed (`src/money-tab.tsx`) |
| `/analytics/csv` | The period's days: actions, automatic, vendor, people, sign-ins, refused, failed |

The charts are the kit's report charts (`@oltrem/core-ui`). Days are UTC; hours on the company's
clock. Whose work narrows actions, not people figures.

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /firsts`; `GET /use` (`month`) | `analytics.read`, company-wide | the first day counted and the firsts worth saying; the month of Portal use |
| `GET /activity` (`days` 1 to 90, default 30; `to` in the last year; `who`; `area` or `action`) | `analytics.read` | `range` with `to`, the marks, an unusual last day, both periods' totals and days, areas (`trended` 8) with moves and daily counts, the `top` (10) actions, the `problems` (6) refused or failed most, people (`busiest` 8), the week of hours, the named work, how far the counts reach and rows waiting; with `area` or `action` all narrowed (`focus`), and `log` (10 rows) for `audit.read` |
| `GET /web` (`days`) | `analytics.read` | `wired`, each app's report, `failed` |
| `GET /apps` | `analytics.read` | `wired`, each app with its name and logo (`logo`, its provider id), `failed`; no figures read |
| `GET /web/:id` (`days`) | `analytics.read` | One app's report, its `service`, the `apps` to move between and `manage` (the reader holds `connect.analytics.manage`); 404 for any other id |
| `GET /web/:id/live` | `analytics.read` | That app's right now (PostHog): visitors in 5 minutes, pages in 30, views a minute; 404 otherwise |
| `GET /web/:id/recordings` (`days`, `show`, `visit`) | `analytics.read` | That app's recordings (PostHog): 50 visits narrowed by `show`, and `visit`'s steps; a `show` it does not know or an id of another shape is 422; 404 for another app |
| `GET /web/:id/list` (`of`, `days`) | `analytics.read` | That app's errors, events, visitors or privacy choices (PostHog), security events or Workers (Cloudflare); an `of` it does not know is 422; 404 for an app without that list |
| `GET /web/:id/replay` (`visit`, `from`, `to`) | `analytics.read` | One recording for the player: its blocks (`key`, `start`, `end`), or with `from` and `to` (at most 20 blocks, else 422) that run as `application/x-ndjson`; a refusal is `{ok: false}` with the fix; 404 for another app |
| `GET /parts` | `analytics.read` | The modules' sections (module, title, tab), whether `web` is wired, and today (UTC) |

**AI (round 16, phase 2, with the AI add-on).** `GET /ai/state`, `POST /ai/explain` (`analytics.read`
and `ai.assistant.run` at the company). **Explain this chart** under each trend chart sends its
own numbers (at most 400 points), never rows, to the writer slot (feature `analytics`),
fenced; a card with its cost; nothing saved.

## Tables, errors

`0024_analytics.sql`: `analytics_daily` (day, action, outcome, kind, count) and `analytics_people`
(day, person id, count); `0097_analytics_hours.sql`: `analytics_hours` (day, hour, kind, count).
Counts and ids the log already holds, never what changed. No errors of its own: another period is
`KIT-E-0422`, the company check `KIT-E-0403`.

## Not built yet

- Website visitors without an analytics app (a website edition, with a privacy choice).
- Days in the company's zone (the hours already are).

## Tests

Under `test/`, each file's opening comment says what it proves; the template's screens test opens
the page before any count and after a tick, and downloads the CSV.

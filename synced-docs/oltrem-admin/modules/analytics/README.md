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
| `webRecordings` | One PostHog app's recordings: figures, the latest 50 visits, one visit's steps and whether it was recorded; null for another app |
| `webList` | One app's list (`of`); null for an app without it |
| `webPass` | Lets one visitor Cloudflare stopped through for a day, or stops it |
| `webReplay` | One PostHog recording for the player; null for any other app |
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

## The AI report

`/analytics/report` lists what to fix on the website by fixed rules (`src/report-rules.ts`), with no
AI key, as one Markdown file: totals only, words from outside cleaned and marked as data. A person
copies or downloads it; an AI app with `analytics.read` asks `GET /api/analytics/web?file=report`.
The last one is kept as task ids and figures in `oltrem_meta`, to compare with. A service with a read
that failed, or was left for the next press (`ROOM` in connect's `types.ts`: the outside calls one
request may make), is named, not compared, and keeps its kept tasks. "A new one each month" is off
until switched on; Home says when it is ready.

## Unusual days

An extra (`analytics.unusual`) that starts off (migration `0103_parts_unusual_off.sql`). With
`alerts`, the daily job compares yesterday's actions, and each website app's visitors (or page
views), with the same weekday's average over the four weeks before (`UNUSUAL.samples`, three at
least): a move of `share` (half) or more from a usual day of `least` (10) or more raises one
warning (`analytics.unusual`); a usual day resolves it. The page shows it for the last full day.

## The page

| Path | Shows |
|---|---|
| `/analytics` | Tabs on the title's line: **Overview**, **Money**, **Portal use**, and under More **Customers**, **Work**, **Email**, **Services**, each where a module brings a section; an empty tab opens the Overview. `days=`, `from=`, `who=`, `metric=`, `area=` or `action=` without a tab is the activity view. A period row on every tab but the Overview and Portal use (`PERIODS` 7, 30, 90, and **Custom**: any 1 to 90 days of the last year against as many before, without audit links), **Earlier** and **Later** stepping by as many days. An area or action picked (`area=`, `action=`) narrows Activity to it under a **Showing** row (All areas, the area, the action) |
| Overview | A month (`month=2026-12`, a year back) against the same days of the one before, `src/overview.tsx`, its figures in `src/overview-data.ts`: money received adding up day by day with the goal (Goals, invoices' Paid; one line for each other currency, never added), or without invoices the first of bookings, quotes, forms, customers and tasks with anything counted; from visit to paid (two steps at least); what changed (four moves of a tenth or more, a count or share only with five behind it); who paid most; tasks done by person. Ten queries at most. Opened under 14 days ago with under five payments: `GET /firsts` and what the page can count |
| Portal use | A month: a square a day for each person, people's hours, what ran by itself, what was refused, from `GET /use` in one batch. "See every action" (`days=30`) is the activity view |
| Activity view | Whose work (`WHO`: everyone, people, automatic, vendor); six figures with moves, five switching the chart; **Each day**: one trend of that figure with the period before dashed, a day opening in the log, `MARKS` (campaigns out, invoices sent) and `events` as dotted lines, the days as a table; **What stands out** in sentences, with an unusual last day; **Who did the work** as bars; **When work happens** in shades; **By area** with trends, **Most frequent** in words, **People** (new, came back, busiest), **Work done**, **Refused or failed**, **Latest in the log** (10 rows, for a holder of `audit.read`, each opening its day). An area row opens that area's report, an action row its own, a refused row it on Refused, a part of Whose work that kind; in a focus people and hours are read from the log |
| Module tabs | The open tab's sections from `GET /api/<module>/report` as the person, side by side: figures with moves, a daily line with the period before, lists linking their pages, money in its currency; a 403 is left out, a failure said. Money opens on six months of money in, and out while Expenses is on in the same currency, the pressed month's payers, what brought them (each payer's CRM source), costs, and what is owed (`src/money-tab.tsx`) |
| `/analytics/csv` | The period's days: actions, automatic, vendor, people, sign-ins, refused, failed |

Days are UTC; hours on the company's clock. Whose work narrows actions, not people figures.

## The Analytics section

The menu's own group: a row for each connected service, or one row
**Analytics** (`/analytics/services`: what can be connected) while none is.
`src/services.tsx` is the map, one entry a page; `src/service-page.tsx` answers, `src/service-body.tsx`
draws, with `src/visit-body.tsx` for the shared pages. Without Integrations (`connect` off): no row.

| Address | Tabs, and the pages in them |
|---|---|
| `/analytics/posthog` | Overview: Traffic, What changed, Pages, Campaigns, Dashboards. Behaviour: Goals, Funnels, Retention, Paths, Buttons and links, Events, Visitors, Privacy choices. Recordings: Recordings, Heatmaps. Health: Errors, Broken links, Speed, Alerts. Improve: Surveys, Feature flags, A/B tests |
| `/analytics/search-console` | Overview, What changed, Searches, Pages (web, images, videos, or but for Searches AI answers). On Google: Is my page there?, Sitemaps |
| `/analytics/google` | Overview, What changed. Sources, Campaigns. Pages, Broken links. Actions: Key actions, Funnel, Sales. Audience |
| `/analytics/plausible`, `umami`, `matomo`, `fathom` | The same without what a service lacks; Umami adds Retention, Fathom has Events |
| `/analytics/cloudflare` | Overview, What changed. Speed. Traffic: Requests, Workers. Security: Stopped, Protection. Domain: Address, Mail and forms |
| every service, `/settings` (head menu) | Whether it answers, Reconnect or Change the key, Disconnect; PostHog's permissions and month's use; a sign-in that left something out lands here |

- **A board** (`src/board*.tsx`, `/ui/anq.js`) draws one reading in many ways: Requests, Searches,
  Traffic, all services. Views, days and shorter periods are worked out in the browser. A new view is one function in `shape-views.js` or its shape's `anq-*.js`.
- A page is `<service>/<slug>`. `days=` 7, 30 or 90 (kept from page to page), `site=` picks one of
  two websites of the same service, `item=` opens one thing (an error or event with `entry=`, in the
  side panel; on Paths the first page, `end=` the last), `only=` keeps to some visits (a row of
  Traffic, `step:2`, `issue:`), `narrow=` a device, a month, images; `live=1` is right now
  (every 30 seconds, Google Analytics 60).
- A flag goes off at once, with an Undo; on asks first. A test is won only when PostHog says so.
- `/analytics?tab=website&app=<connection>` goes to that service, an unknown page to its first.
- **A change** (a flag, a note, funnel steps) needs `connect.analytics.manage`; others see no
  button.
- A page the service has not allowed names the permission, with the way to Settings for who may;
  any other failure is said with its fix, a kept copy with its age.
- A goal is the funnel's last step or, without steps, any event of the website's own; the funnel
  page then shows likely steps and says so. A set-up check is never counted.
- Visitors are never named and no address or email is shown. A visit plays in the page, and a
  heatmap's page is drawn from one on a press (`/ui/replay.js`).

## The routes

| Route | Needs | What it answers |
|---|---|---|
| `GET /firsts`; `GET /use` (`month`) | `analytics.read`, company-wide | the first day counted and the firsts worth saying; the month of Portal use |
| `GET /activity` (`days` 1 to 90, default 30; `to` in the last year; `who`; `area` or `action`) | `analytics.read` | `range` with `to`, the marks, an unusual last day, both periods' totals and days, areas (`trended` 8) with moves and daily counts, the `top` (10) actions, the `problems` (6) refused or failed most, people (`busiest` 8), the week of hours, the named work, how far the counts reach and rows waiting; with `area` or `action` all narrowed (`focus`), and `log` (10 rows) for `audit.read` |
| `GET /web` (`days`) | `analytics.read` | `wired`, each app's report, `failed` |
| `GET /apps` | `analytics.read` | `wired`, each app with its name and logo (`logo`, its provider id), `failed` |
| `GET /web/:id` (`days`, `only`) | `analytics.read` | One app's report, its `service`, the `apps` to move between and `manage` (the reader holds `connect.analytics.manage`); `only=device:Mobile` reads those visits alone (PostHog); else 404 |
| `GET /web/:id/live` | `analytics.read` | That app's right now (PostHog, Google Analytics): visitors in 5 minutes, pages in 30, views a minute; 404 otherwise |
| `GET /web/:id/recordings` (`days`, `show`, `visit`, `only`) | `analytics.read` | PostHog's recordings; unknown `show` or id 422; 404 for another app |
| `GET /web/:id/list` (`of`, `days`) | `analytics.read` | That app's events, visitors, privacy choices (PostHog; `records`: may open their consent records), protections (Cloudflare); 404 without that list |
| `GET /web/:id/replay` (`visit`, `from`, `to`) | `analytics.read` | One recording for the player: its blocks (`key`, `start`, `end`), or with `from` and `to` (at most 20, else 422) that run as `application/x-ndjson`; a refusal is `{ok: false}` with the fix; 404 for another app |
| `GET /web/:id/part` (`of`, `days`, `item`, `narrow`) | `analytics.read` | One page of the service's own ([which](../connect/docs/website-analytics.md)): figures and blocks, and `manage`; unknown `of` 422, 404 without it |
| `POST /web/:id/act` (`of`, `act`, `item`, `value`) | `analytics.read` and `connect.analytics.manage` | One change in the service: `{ok, done}` or why not |
| `POST /web/:id/pass` (`ray`), `DELETE /web/:id/pass/:ray` | the same, by a person, never an API key | That visitor let through, or no more: `{ok, zone, until}` or why not |
| `GET /parts` | `analytics.read` | The modules' sections (module, title, tab), whether `web` is wired, and today (UTC) |

**AI (with the AI add-on).** `GET /ai/state`, `POST /ai/explain` (`analytics.read`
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

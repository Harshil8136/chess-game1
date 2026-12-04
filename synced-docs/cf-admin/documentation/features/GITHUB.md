---
title: "GitHub page"
status: active
audience: [owner, operator, ai, technical]
last_verified: 2026-12-04
verified_against: [code, local-test]
owner: harshil
related_code: [src/pages/dashboard/github.astro, src/components/admin/github/RepoCard.astro, src/components/admin/github/Icon.astro, src/lib/github/display.ts, src/styles/pages/github.css, src/styles/components/console.css, src/lib/github/config.ts, src/lib/github/client.ts, src/lib/github/snapshot.ts, src/lib/github/cache.ts, src/lib/github/view.ts, src/lib/auth/surface-guards.ts, src/lib/auth/page-floors.ts, migrations/0066_github_page.sql]
related_docs: [../specs/2026-10-07-github-page-design.md, ../architecture/PERMISSIONS-SYSTEM.md, ../operations/OPERATIONS.md, ../security/RoPA.md, ../records/reports/2026-10-07-github-page.md, ../MAINTENANCE.md]
tags: [github, plac, operations, resource-usage]
---

# GitHub page

> **TL;DR (non-technical):** one page that shows, for each of the platform's code repositories,
> when it last changed, what the latest changes were and the notes written with them, the
> latest release, and whether GitHub's automatic checks passed. It only reads; it changes
> nothing on GitHub.

**Where:** `/dashboard/github`, titled **GitHub**, in the sidebar's Management section for anyone
who can open it.

## Who can open it

The owner and vendor support. Anyone else at admin or above needs it granted on their Access
page. Below admin nobody gets in, whatever a grant says. The page asks for its own key exactly
(`canViewGitHub` in `src/lib/auth/surface-guards.ts`), so a person whose access map predates
migration `0066` is refused until it refreshes (within an hour, or at once after signing in
again). The floor lives in `src/lib/auth/page-floors.ts`, which the sidebar reads too, so below
admin the link is greyed like any page a person cannot open.
[PERMISSIONS-SYSTEM.md](../architecture/PERMISSIONS-SYSTEM.md) §5 owns the model.

## What it shows

**How it looks** (rebuilt on 2026-10-10 on the console kit, `src/styles/components/console.css`,
in blue, with the page's own rules in `src/styles/pages/github.css`; the story is in the
change record (private)). Still
no island and no script: the icons are inline SVG drawn on the server
(`src/components/admin/github/Icon.astro`), and every badge's word, tone and icon comes from
`src/lib/github/display.ts`, so a state is always a word beside a colour. Under the header and
the tiles, a sideways row of links, one per repository with its health, jumps to that
repository's card. One column of cards on a phone, more side by side on a wide screen. The
four states (no access, not connected, GitHub unreadable, and the page itself) each have
their own panel.

**Overview strip:** repositories (and the newest push), commits in the last 7 days, how many
repositories have a failed workflow, open pull requests, and open Dependabot alerts.

**Per repository:**

- a health badge from each workflow's newest run: **Failing**, **Running**, **Healthy**, **Quiet**
  (no runs) or **Unknown** (GitHub did not answer);
- a **Deploy** badge from the Workers Builds check on the default branch's newest commit, and one
  badge per workflow with its newest result, each a link to that run;
- last push, commits in 7 days and on the default branch, branches, open pull requests, size;
- commits per day for 14 days (a bar chart; "+" when the fortnight held more than 100 commits);
- the main languages as one bar;
- the latest commit and its notes (the message body, trailers removed, up to 2,000 characters),
  and the 4 before it;
- open pull requests (up to 5), drafts marked;
- the latest release, or else the latest tag and how many tags there are;
- open Dependabot alerts;
- the last 10 GitHub Actions runs, each with its result, trigger, branch, age and duration.

**Page-wide:** **Newest first** or **Configured order**, when GitHub was last read, a **Refresh**
link, the token's expiry when it is within 14 days or past, which parts the token may not read,
and GitHub's remaining GraphQL allowance.

The repositories and their order are the `admin_portal_settings` row `github_repos` (a JSON
array, at most 12, seeded by `0066`). There is no editor yet: change the row with a D1 update. A
missing or broken row falls back to the five repositories in `src/lib/github/config.ts`.

## How it reads GitHub

One fine-grained token, `GITHUB_READ_TOKEN`, an optional Worker secret
([OPERATIONS.md](../operations/OPERATIONS.md)). It is made by the account that owns the
repositories, with read-only Actions, Contents, Issues and Pull requests. A token made by a
collaborator account cannot read them. Two parts are optional: **Dependabot alerts** needs the
"Dependabot alerts" read permission (the live token has it), and the **Deploy** badge needs the
commit's check results, which GitHub does not give to fine-grained tokens at all (confirmed on the
live page, 2026-10-07). The page footer says so once; everything else still shows.

A refresh is one GraphQL call for all repositories plus one Actions call for each. The result is
kept in KV (`SESSION`, key `github:snapshot:v1`, 7 days). It is served as it is for 10 minutes,
then served while a refresh runs after the response. A Refresh asked for within a minute of the
last read is ignored. Nobody looking means no calls at all. The
[design](../specs/2026-10-07-github-page-design.md) §5 has the cost table.

Deploy results would come from the commit's check summary in GraphQL (`statusCheckRollup`), but
GitHub refuses it to fine-grained tokens just as it refuses the Checks API, so the Deploy badge
appears only with a token GitHub lets read checks. Reading deploy status from Cloudflare instead is
MAINTENANCE.md (private) GH-1.

## When something is wrong

| You see | Meaning | Do |
|---|---|---|
| "GitHub is not connected" | No token on the Worker | Create the token and set `GITHUB_READ_TOKEN` |
| "GitHub refused the token" | Expired or revoked | Create a new token and set it again |
| A card: "GitHub did not return this repository: …" | Not in the token, renamed, deleted, or a permission is missing | Read GitHub's reason on the card; fix the token or `github_repos` |
| A card: "Actions history unavailable" | That repository's Actions call failed | Refresh later |
| "Showing what was read N ago" | GitHub failed; this is the last good read | Nothing; it tries again after 10 minutes, or tap Refresh after 1 minute. A failure is reported at most once an hour, and a GitHub that did not answer only when the refresh before it failed too |

## Verification log

| Date | Who | Checked | Not checked |
|---|---|---|---|
| 2026-12-04 | claude | 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written) | Behaviour on the live site, live data and counts not tied to a path, symbol or address |
| 2026-11-18 | claude | The failure row of the states table against `cache.ts` (`refresh`, `afterFailure`): a lone timeout is no longer reported (Sentry CF-ADMIN-2P, two 8-second timeouts on 26 October and 9 November); `test/github-cache-report.test.ts` and `test/github-cache.test.ts` pass | The rest of the document; the live page |
| 2026-10-17 | claude | "Who can open it", "How it reads GitHub" and the limits against `canViewGitHub`, `src/lib/github/config.ts` (`MAX_REPOS` 12, five defaults), `cache.ts` (`github:snapshot:v1`, 10 minutes fresh, kept 7 days), `snapshot.ts` (100 commits, 2,000-character notes) | No changes needed. The live token and page not checked |
| 2026-10-10 | claude | **Scope-limited to "What it shows".** The page after its rebuild on the console kit: `github.astro`, `RepoCard.astro`, `ActivityBars.astro`, `LanguageBar.astro`, `Icon.astro` and `display.ts` read against this section; `test/github-display.test.ts` (every badge, the tiles, a card's facts, the links) and the existing `test/github-*.test.ts` pass | "How it reads GitHub" and "When something is wrong", unchanged and not re-read; the page in a phone browser, which Harshil tests after the deploy |
| 2026-10-07 | claude | Unit and source-contract tests (`test/github-*.test.ts`, 99 cases), `astro check`, `npm run build` | Production render with the real token, CPU per view (recorded here once the token is set) |
| 2026-10-07 | claude | v2 (overview, health, deploy chip, activity, languages, pull requests, tags, Dependabot alerts, durations): the GraphQL query run against GitHub's live schema with a collaborator's classic token (no errors, cost 1 point, all five repositories); unit and source-contract tests (124 cases); `astro check`; `npm run build`; the live snapshot in KV after the token was set (five repositories, no errors) | Which optional parts the fine-grained token may read (confirmed on the first live refresh); CPU per view |
| 2026-10-07 | claude | Live, after the v2 deploy (`389f348`): the KV snapshot from the owner's first view (21:09:50 UTC) — five repositories, no errors, Dependabot alerts readable (0 open in each), `statusCheckRollup` refused for every repository; `wrangler tail` CPU per request — the view that read GitHub 116 ms CPU / 4.7 s wall, views served from KV 23–35 ms CPU / 67–120 ms wall (the server page 41 ms, the first inquiries load 175 ms, same window) | A Refresh on a warm isolate (none was tapped in the window) |

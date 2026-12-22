---
title: "Records: the index of dated records"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [the records in this folder]
---

# Records

> **In plain words.** The kit's history: one dated record per bigger change, frozen once written.
> It lives outside `docs/` so no agent loads it for a task; open it for what was done and when. Living documents say what is true now and link here at most once.

**Writing a new record** (at most 4 KB):

```markdown
---
title: "<what changed, in plain words>"
status: record
owner: vendor
last_verified: <date>
sources: [<commits>]
---

# <title>

**Changed.** One to three sentences. **Why.** One sentence.
**Before → after.** Two short lines, or one small table.
**Checked.** `pnpm verify` summary; phone tests P<n>-P<m>; what was not checked.
```

Detail goes in the document that owns it, not here. Add one row below.

Earlier months: [October 2026](2026-10.md), the 118 records from the first commit to 31 October;
[November 2026](2026-11.md), its records from the 1st to the 24th and the first of the 25th;
[December 2026](2026-12.md), the records of 1 to 9 December.

The later records of 25 November, and those since (from 10 December):

| Record | What it tells |
|---|---|
| [API keys made safer, retries without doubles, webhook replay](2026-11-26-api-keys-safer-retries-replay.md) | key roles, Idempotency-Key, RateLimit, webhook overlap; P995-P999 |
| [Scheduled jobs remade](2026-11-25-scheduled-jobs-remade.md) | Run now, pause; P880-P885 |
| [Scheduled jobs in panes](2026-11-26-scheduled-jobs-panes.md) | rows that open, pills; P960-P964 |
| [Scheduled jobs in a side panel](2026-11-26-scheduled-jobs-side-panel.md) | a job opens beside the list; P960, P961, P965 |
| [The jobs panel polished](2026-11-26-scheduled-jobs-panel-polish.md) | no sideways scroll, previous and next, sticky tabs; P966 |
| [Scheduled jobs: reasons, Pause all, countdowns](2026-11-26-scheduled-jobs-notes-and-pause-all.md) | a why with each change, pause or resume every job, live times; P967-P969 |
| [A sign-in used from another country or browser](2026-11-25-sign-in-used-elsewhere.md) | the person emailed and an alert raised once per other place; local times in sign-in emails; P644-P645 |
| [A real portal on this computer, and the rules for Antigravity](2026-11-25-live-portal-and-antigravity.md) | `npm run live` copies a client's live data into the local database, the live portal only read |
| [The start page for local testing, and connected to live](2026-11-25-start-page-local-and-connected.md) | no deploy there; data new, a copy of live, or live after a typed yes; `live-windows.cmd` |
| [Local or Production: no copy of live data on a computer](2026-11-26-local-or-production.md) | `npm run live` uses the live resources after a typed yes, never a copy; sign-in through Cloudflare Access |
| [The start page remade: run, retry, reconnect, log](2026-11-26-start-page-remade.md) | Run the portal first with Local or Production as two big choices; a crashed portal starts again by itself; a lost page reconnects |
| [The audit log, rich enough to trace a breach or a stolen key](2026-11-25-audit-log-for-investigations.md) | key calls and refusals, downloads, network on each row, settings before and after; pivots; P786-P791 |
| [The Audit log: a strip of days, unusual sign-ins, every action in words](2026-11-25-audit-log-days-and-words.md) | the range as a chart of days, a tap lists one day; sign-ins from an unusual country or new browser flagged |
| [Every dialog remade](2026-11-25-dialogs-remade.md) | head, body, foot |
| [Reports remade](2026-11-26-reports-remade.md) | one trend with the period before, six figures with their move, what stands out in words, who and when, every |
| [Reports: a tab for money, customers and work](2026-11-26-reports-every-part.md) | Activity, Website, Money, Customers and Work tabs, a section per module; P970-P974 |
| [Reports, Money: days to get paid, win rate, each currency](2026-11-26-reports-money.md) | Invoices' days from sent to paid, the quotes' win rate, every currency listed apart once there are two; P976-P978 |
| [Reports, Money: from visit to paid](2026-11-26-reports-funnel.md) | one funnel on the Money tab, visitors to invoices paid; P979-P980 |
| [Reports: an Email tab, from Email and Campaigns](2026-11-26-reports-email.md) | Email and Campaigns figures; P981-P983 |
| [Reports: a Services tab](2026-11-26-reports-services.md) | storage against its room, webhooks and chat apps, automations, each connection's last check and allowance; P984-P987 |
| [Reports: smarter readings](2026-11-26-reports-smarter.md) | the trend marks campaigns, invoices and new versions; an unusual day in words and, with the Unusual days extra, on Alerts |
| [Verification log, 25 and 26 November](2026-11-25-to-26-verification-log.md) | the log's last rows, moved when it was retired |
| [Where things stood, to 26 November](2026-11-26-status-history.md) | every phase's parts and every round since 27 October, each with its record |
| [Living documents trimmed](2026-11-26-living-docs-trimmed.md) | proposals, the verification log and done work out of the living set; phone-test sources once; wrong names fixed |
| [Big READMEs split into pages](2026-11-26-readmes-split.md) | 16 READMEs over 16 KB split into 67 pages beside them; dated asides stripped |
| [Website analytics apps on the Apps page](2026-11-26-website-analytics-apps.md) | PostHog, Plausible, Umami and Cloudflare Web Analytics connected with a read-only key under Apps, Analytics |
| [Google Analytics, Matomo and Fathom on the Apps page](2026-11-26-more-analytics-apps.md) | GA4, Matomo and Fathom added as website analytics apps; P917-P919 |
| [Sign in with PostHog and Google Analytics](2026-11-26-analytics-sign-in.md) | sign-in through the relay, key second; tokens renewed; daily check, "sign in again" on Home; P933-P939 |
| [Records moved out of docs/, and kept short](2026-11-26-records-out-of-docs.md) | records live in archive/records/, hidden from search; a new record is 4 KB at most, from a template |
| [The Apps page in colour, every Connect a pop-up, no fake login](2026-11-26-apps-pop-ups-and-no-fake-login.md) | logos on their own colour, every Connect a pop-up, a refused key reopens it |
| [A Checkup page that checks every connection daily](2026-11-26-vendor-checkup.md) | Status, Checkup: every outside connection with its last check, Check every connection now; an hourly job checks each daily |
| [The sign-in service linked to every portal by the fleet](2026-11-26-relay-linked-by-fleet.md) | each fleet run fills every portal's empty Sign-in service and the relay's portal list; P1008 |
| [Sign-ins fixed: outside calls Cloudflare Workers refused](2026-11-26-workers-redirect-mode.md) | `redirect: 'error'` throws in Workers; now `'manual'` with `res.ok`, and lint refuses the old mode |
| [Continue with PostHog fixed: projects read the way PostHog allows](2026-11-26-posthog-projects-by-scope.md) | a sign-in for chosen projects could not list them, so each failed; now each project by its own address in |
| [Continue with PostHog fixed again: its 7-day sign-in accepted, failures in the audit log](2026-11-26-posthog-week-long-sign-in.md) | its 7-day token was refused silently; now renewed, failed sign-ins audited; P1010 |
| [Website tab remade as a full board, PostHog read in full](2026-11-27-website-board.md) | each analytics app's report as a board of about 15 parts, each opening the app's own page; PostHog asked four questions |
| [The other six website apps fill the board too](2026-11-27-website-other-apps.md) | the other six website apps fill the board's parts where their APIs allow; P1017-P1020 |
| [PostHog on the Website board: recordings, errors and a funnel](2026-11-27-website-funnel.md) | the recordings and errors worth a look, each opening in PostHog, and a funnel from two to five steps picked in a pop-up |
| [Cloudflare's own figures for the website's domain](2026-11-27-cloudflare-domain.md) | requests, cache, threats, status codes, countries, security events and bots; P1025-P1030 |
| [Cloudflare's DNS, routed mail and Turnstile on the Website board](2026-11-27-cloudflare-dns-mail-turnstile.md) | DNS, Email Routing and Turnstile join the domain's part; P1031-P1033 |
| [An analytics app's full view on Reports](2026-11-27-website-full-view.md) | Each app's own view: Apps row, Settings, every call, a chart against the days before, PostHog's right now every 30 seconds; P1034-P1037 |
| [PostHog's recordings in an app's full view](2026-11-27-website-recordings.md) | 50 visits narrowed by chips, a sentence each, one visit's steps in order, each recording watched in PostHog; P1047-P1050 |
| [PostHog recordings played inside the portal](2026-11-27-website-replay.md) | Play, or a time in the steps, plays the visit in the page with Pause, seek and speed; the recording streamed through the portal; P1051-P1054 |
| [PostHog's errors, events and visitors in an app's full view](2026-11-27-website-lists.md) | Errors by how often with their latest visit, every event against the days before, visitors never named with new and returning; P1055-P1058 |
| [Needs you becomes a watcher](2026-11-28-needs-you-watcher.md) | each open alert one row with its fix; a broken connection is an alert, emailed once; P1080-P1083 |
| [Sidebar pins and brand buttons](2026-11-28-sidebar-pins-and-brand-buttons.md) | any page pinned under Home by an Owner; `BrandButton` connects in the app's colours, Data's sign-in on its own; P1084-P1086 |
| [Cloudflare's security events and Workers in an app's full view](2026-11-28-cloudflare-lists.md) | What its security stopped, the latest 100 first, with counts by action and host |
| [Reports' Website tab shows one analytics app at a time, each by its logo](2026-11-28-apps-apart.md) | No board of every app at once; the first app opens alone; an Apps row of logos, each named on hover; P1087-P1089 |
| [The master key moves into Cloudflare Secrets Store](2026-11-27-master-key-in-secrets-store.md) | the KEK in the account's Secrets Store, put there by npm run deploy and bound by every release; connector keys stay sealed in the database |
| [Reports: charts you can explore](2026-11-27-reports-explore.md) | read a chart day by day against the period before; a tap opens the day or zooms to its week; P1040-P1046 |
| [Reports: one pop-up, no blank room, a report for each kind of work](2026-11-27-reports-focus.md) | the browser titles off the chart; panes stacked in three columns; an area or action opens its own report |
| [The Apps page remade on the twenty UX laws](2026-11-28-apps-page-remade.md) | a find box, one-row cards with one pill, the app's colour on hover, connected cards marked, failing first; the laws in the design skill; P1120-P1122 |
| [Visual laws](2026-12-21-visual-laws.md) | laws.md, 16 page checks, 7 guards |
| [Access follow-ups](2026-12-10-access-follow-ups.md) | undo, Get started, places; calm remove dialogs; P1772-P1773 |
| [Own Allow and Deny on areas](2026-12-10-own-allow-deny-on-areas.md) | no Direct card; plain record head; P1774-P1776 |
| [Google sign-in](2026-12-10-google-sign-in-bridge.md) | relay as OIDC provider for each portal's Access door |
| [Approvals makeover](2026-12-10-approvals-makeover.md) | types, amounts, Needs info, rules |
| [Tidy root](2026-12-10-tidy-root.md) | config/, start/, change logs, new README |
| [Sign-in logging](2026-12-10-sign-in-logging.md) | refusals with reason and network; hourly Access copy; relay notes; 12 months |
| [The risks gate](2026-12-10-risks-gate.md) | 25 patterns of AI-written code refused before a push; three new safety tests |
| [The type check runs on TypeScript 7](2026-12-11-typescript-7-typecheck.md) | native compiler through scripts/typecheck.mjs, 123 s to 34 s, one route handler made async, templates stay on 5.9 |
| [Room guard](2026-12-11-room-guard-and-collator.md) | old rows to the bucket past 70% of the size limit; lighter first AI call |
| [Mail refresh: inbox placement and Inbox health](2026-12-11-inbox-placement-and-health.md) | campaigns untracked by default, Feedback-ID, more signs, 0.1% pause, Inbox health page, email AI actions |
| [Servers and Claude sessions](2026-12-11-servers-and-claude-sessions.md) | any Linux server by an agent that calls out; watched services; Claude Code sessions; no paid key |
| [Mail refresh: Sent's delivery story, Inbox chips, campaign People](2026-12-11-sent-story-and-inbox-chips.md) | delivery steps and bounce kinds, Inbox chips, campaign people by result, import Check first, reply reminders, invites |
| [Brand system](2026-12-11-brand-system.md) | logo CDN, Branding page |
| [Sales plan pieces](2026-12-11-sales-plan-kit-pieces.md) | first reply time on forms; public booking page; CRM email and drafted follow-ups |
| [Mail refresh: a private mailbox for each person](2026-12-12-people-mailboxes.md) | firstname@ mailbox per person, test message, leavers, catch-all, copy, daily repair, alerts |
| [Mail refresh: where a person's mail goes](2026-12-12-mail-delivery.md) | own email by default, portal inbox or both, kept until Cloudflare's link is pressed |
| [A calmer CRM record page](2026-12-12-crm-record-refine.md) | Overview, Activity and History; one facts strip; plain About; side panel tools; smaller edit fields |
| [Colour generator and agent models](2026-12-15-colour-generator-and-agent-models.md) | deriveTokens, contrast report, agent models, alignment reviewer |
| [Fewer reads, safer access](2026-12-15-fewer-reads-and-safer-access.md) | redesign phases 1-2 |
| [DB replicas](2026-12-15-d1-replicas-and-bundle-budget.md) | read replicas |
| [Theme, prefs](2026-12-15-theme-prefs-nav-looks.md) | redesign phases 3-5 |
| [Script errors](2026-12-15-browser-errors.md) | Alerts |
| [Lighter files, cheaper log](2026-12-16-lighter-pages-cheaper-log.md) | redesign phase 6 |
| [Brand CDN tab](2026-12-15-brand-cdn-tab.md) | upload, keys |
| [Weekly axe](2026-12-16-axe-weekly.md) | real browser |
| [Audit signals](2026-12-16-audit-signal-indexes.md) | 0183 |
| [Audit page](2026-12-16-audit-page.md) | UI |
| [Customers](2026-12-19-customers-and-record-panel.md) | 19 Dec |
| [API keys 14](2026-12-19-api-keys-round-14.md) | 19 Dec |
| [Flows A](2026-12-20-automations-flows-a.md) | 0192 |
| [Flows B](2026-12-20-automations-flows-b.md) | P2460+ |
| [Flows C](2026-12-20-automations-flows-c.md) | P2470+ |
| [AI A](2026-12-20-ai-foundations.md) | AI_DB |
| [AI B](2026-12-20-ai-face.md) | P2500+ |
| [AI C](2026-12-20-ai-features.md) | P2520+ |
| [AI D](2026-12-21-ai-phase-2.md) | P2540+ |
| [AI E](2026-12-21-ai-redesign.md) | P2550+ |
| [Release every 6 hours](2026-12-21-release-every-6-hours.md) | no build per push; Release now; P2640-P2644 |
| [Wiki](2026-12-21-wiki.md) | P2560-P2567 |
| [Stock](2026-12-21-stock.md) | P2580-P2587 |
| [Staff documents](2026-12-21-staffdocs.md) | P2590-P2595 |
| [Logos](2026-12-21-logos.md) | P2710-4 |
| [Logos](2026-12-21-logos.md) | P2710-7 |
| [Goals](2026-12-21-goals.md) | P2600-P2603 |
| [Survey](2026-12-21-survey.md) | one-tap ratings, CSAT; P2620-P2626 |
| [Time clock breaks](2026-12-21-timeclock-breaks.md) | breaks, overtime, billable; P2610-P2614 |
| [Email database](2026-12-21-email-database.md) | MAIL_DB |
| [Home round 17 v2](2026-12-21-home-round-17.md) | P2900-P2907 |
| [System round 25, Status](2026-12-21-system-round-25.md) | Status as a control room; P2952-P2957 |
| [Servers without sudo](2026-12-21-servers-install-kit.md) | no-sudo install, removal from either end, mode chip; P3041-P3044 |
| [Servers live link](2026-12-22-servers-live-link.md) | Go agent 2.0, signed live link (SERVER_LINK), pinned updates; P3132-P3134 |
| [Access round 26](2026-12-21-access-round-26.md) | access map, role head; P2968-P2974 |
| [Settings v2, round 22](2026-12-21-settings-v2.md) | search in the head row, Billing's two columns, Features sets; P2986-P2997 |
| [Integrations v2, round 23](2026-12-21-integrations-v2.md) | Connected as a live map, Connect steps; P2999-P3004 |
| [Motion kit, part A](2026-12-21-motion-kit-a.md) | To Sent, toast stack, delete collapse; P3005-P3008 |
| [Motion kit, part B](2026-12-21-motion-kit-b.md) | segments glide, odometer, icon morphs, magnet, spotlight; P3009-P3014 |
| [System pages' look faults](2026-12-21-system-look-fixes.md) | visual run 1 on Status, Jobs, Settings, Alerts; P3100-P3105 |
| [Look faults, run 1 B](2026-12-21-look-faults-run1-b.md) | Files, Integrations, Home, role page, Appearance; P3120-P3131 |
| [Time clock billing](2026-12-21-timeclock-invoice.md) | Bill hours to a draft; P2630-P2633 |
| [Onboarding checklist](2026-12-21-onboarding.md) | Staff documents, new-hire steps; P3060-P3065 |
| [Home and Settings, run 2](2026-12-21-visual-run-2-home.md) | Home, Settings hub, Billing, Features to the designs; short empty state; P3140-P3148 |
| [Look faults, run 2 B](2026-12-21-look-faults-run2-b.md) | Status, Alerts, Scheduled jobs, Browse, Integrations Settings; P3170-P3179 |
| [Look faults, run 3](2026-12-21-visual-run-3.md) | Reports, plan names, folds, Stock, Users, Home; P3200-P3206 |
| [Settings tiles, live](2026-12-21-settings-tiles-live.md) | Apps, Health and System tiles say real state; P3207-P3209 |
| [Look faults, run 5](2026-12-22-visual-run-5.md) | Home, folds, figure strips, Features, settings boxes; P3210-P3217 |
| [Look faults, run 6](2026-12-22-visual-run-6.md) | Bulk bar, Needs you, overtime words, headings, plan words; P3230-P3236 |
| [Stock transfers and counts](2026-12-22-stock-transfers.md) | P3140-P3143 |
| [Time clock projects](2026-12-22-time-projects.md) | P3150-P3152 |
| [Browser code safety](2026-12-22-browser-safety.md) | data per sign-in, posts once, typed forms kept; P3150-P3154 |
| [Client portals](2026-12-22-client-portals.md) | Every client in one place, with alerts; P3670-P3672 |

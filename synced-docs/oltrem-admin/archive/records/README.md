---
title: "Records: the index of dated records"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [the records in this folder]
---

# Records

> **In plain words.** The kit's history: one dated record per bigger change, frozen once written.
> It lives outside `docs/` so no agent loads it for a task; open it only to answer what was done
> and when. Living documents say what is true now and link here at most once.

**Writing a new record** (the docs gate holds one dated after 2026-11-26 to 4 KB):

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

Detail (routes, tables, numbers) goes in the document that owns it, not here. Add one row below.

Earlier months: [October 2026](2026-10.md), the 118 records from the first commit to 31 October;
[November 2026](2026-11.md), its records from the 1st to the 24th so far.

The records since 25 November:

| Record | What it tells |
|---|---|
| [One title, no wrapping, a lighter dark theme](2026-11-25-one-title-no-wrap-lighter-dark.md) | a view of a tab keeps the tab's head; words never wrap in a control; dark greys lifted, the section tile on a phone |
| [A solid sidebar, brighter colours, page menus inside the page](2026-11-25-solid-sidebar-and-page-menus.md) | the sidebar one solid colour with bare bright icons; Email's folders a row under its title; the group colours brighter |
| [Files: one title on every page, and colour in the lists](2026-11-25-files-one-title.md) | every Files page keeps the title Files at one size, its list or part named in a card with a coloured tile and count |
| [Files: the file page, the details panel and New made over](2026-11-25-files-file-page-makeover.md) | New opens under itself; no blank preview box (text files show their text, served as plain text) |
| [API keys: limits, rotation, a page per key](2026-11-25-api-keys-management.md) | read only, parts, addresses, pace, start and end; rotate with an overlap, change access, delete; every call and change logged; How to use |
| [Files: the whole page reviewed and fixed](2026-11-25-files-review.md) | nothing clipped; panel slides in below the phone bar; compact upload and trash boxes; P576-P586 |
| [Files: Type chips, Previous and Next](2026-11-25-files-type-and-steps.md) | Type chips with counts, panel steps by arrows or swipe, drop into a folder row; P592-P594 |
| [Files: room for files and Cloudflare use](2026-11-25-files-storage-management.md) | Room for all files, most per person, warning share, `files.limits.manage`; R2 Class A, B and storage on Files, Storage; P595-P599 |
| [Files: a Supabase project's storage](2026-11-25-files-supabase-storage.md) | Supabase Storage joined from a project under Data, ref filled in; P600-P601 |
| [The Alerts page remade](2026-11-25-alerts-page-remade.md) | sign-in alert emails no longer refused; chips, search, rows that open, mute, resolve, delete resolved, 90 days kept; incident words |
| [Files: menu in the page, trash, moving several](2026-11-25-files-menu-trash-move.md) | Menu row, Empty the trash, Move ticked, confirm ends, search all; P587-P591 |
| [API key pages made over](2026-11-25-api-key-pages-made-over.md) | How to use as coloured cards: Quick start in cURL, JS, Python, endpoints open to a ready call, errors with their fix, the checks in order; the list |
| [API reference with fields, an OpenAPI file, keys in Needs you](2026-11-25-api-reference-and-openapi.md) | each route's fields and an example body, one part at a time; an OpenAPI 3.1 file for the portal or a key |
| [API keys made safer, retries without doubles, webhook replay](2026-11-26-api-keys-safer-retries-replay.md) | a key's account takes a role only on its page; Idempotency-Key and RateLimit headers; webhook secret overlap and Resend missed events; P995-P999 |
| [API: retries and caching explained, ETag on reads](2026-12-01-api-retries-and-caching.md) | How to use explains Idempotency-Key, rate limit headers and ETag; 409 in Errors; the OpenAPI file declares the headers; a 304 for an unchanged GET; P1142 |
| [Scheduled jobs](2026-11-25-scheduled-jobs-page.md) | a page per job; P720-P725 |
| [Scheduled jobs remade](2026-11-25-scheduled-jobs-remade.md) | Run now, pause; P880-P885 |
| [Scheduled jobs in panes](2026-11-26-scheduled-jobs-panes.md) | rows that open, pills; P960-P964 |
| [Scheduled jobs in a side panel](2026-11-26-scheduled-jobs-side-panel.md) | a job opens beside the list; P960, P961, P965 |
| [The jobs panel polished](2026-11-26-scheduled-jobs-panel-polish.md) | no sideways scroll, previous and next, sticky tabs; P966 |
| [Scheduled jobs: reasons, Pause all, countdowns](2026-11-26-scheduled-jobs-notes-and-pause-all.md) | a why with each change, pause or resume every job, live times; P967-P969 |
| [A sign-in used from another country or browser](2026-11-25-sign-in-used-elsewhere.md) | the person emailed and an alert raised once per other place; local times in sign-in emails; P644-P645 |
| [A real portal on this computer, and the rules for Antigravity](2026-11-25-live-portal-and-antigravity.md) | `npm run live` copies a client's live data into the local database, the live portal only read; `.agents/` gives Antigravity the rule and the skills |
| [The start page for local testing, and connected to live](2026-11-25-start-page-local-and-connected.md) | no deploy on the start page; which data: new, a copy of the live portal, or connected to it after a typed yes; `live-windows.cmd` |
| [Local or Production: no copy of live data on a computer](2026-11-26-local-or-production.md) | `npm run live` uses the live resources after a typed yes, never a copy; sign-in through Cloudflare Access |
| [The start page remade: run, retry, reconnect, log](2026-11-26-start-page-remade.md) | Run the portal first with Local or Production as two big choices; a crashed portal starts again by itself; a lost page reconnects |
| [The audit log, rich enough to trace a breach or a stolen key](2026-11-25-audit-log-for-investigations.md) | key calls and refusals, downloads, network on each row, settings before and after; pivots; P786-P791 |
| [The Audit log: a strip of days, unusual sign-ins, every action in words](2026-11-25-audit-log-days-and-words.md) | the range as a chart of days, a tap lists one day; sign-ins from an unusual country or new browser flagged; every action written has a sentence |
| [Every dialog remade](2026-11-25-dialogs-remade.md) | head, body, foot |
| [Reports remade](2026-11-26-reports-remade.md) | one trend with the period before, six figures with their move, what stands out in words, who and when, every list with its trend and an audit log link, the website from connected apps; migration 0097; P900-P905 |
| [Reports: a tab for money, customers and work](2026-11-26-reports-every-part.md) | Activity, Website, Money, Customers and Work tabs; each module brings a section: figures against the period before, a line a day, lists; P970-P974 |
| [Reports, Money: days to get paid, win rate, each currency](2026-11-26-reports-money.md) | Invoices' days from sent to paid, the quotes' win rate, every currency listed apart once there are two; P976-P978 |
| [Reports, Money: from visit to paid](2026-11-26-reports-funnel.md) | one funnel across apps on the Money tab: visitors, form answers, quotes sent and accepted, invoices paid, each with its move and the share that carried on; P979-P980 |
| [Reports: an Email tab, from Email and Campaigns](2026-11-26-reports-email.md) | Email's sent, delivered, opened, bounced, refused, each integration and the addresses that bounce most; Campaigns' people mailed, opens, clicks and each campaign; P981-P983 |
| [Reports: a Services tab](2026-11-26-reports-services.md) | storage against its room, webhooks and chat apps, automations, each connection's last check and allowance; P984-P987 |
| [Reports: smarter readings](2026-11-26-reports-smarter.md) | the trend marks campaigns, invoices and new versions; an unusual day in words and, with the Unusual days extra, on Alerts |
| [Verification log, 25 and 26 November](2026-11-25-to-26-verification-log.md) | the log's last rows, moved when it was retired |
| [Where things stood, to 26 November](2026-11-26-status-history.md) | every phase's parts and every round since 27 October, each with its record |
| [Living documents trimmed](2026-11-26-living-docs-trimmed.md) | proposals, the verification log and done work out of the living set; phone-test sources once; wrong names fixed |
| [Big READMEs split into pages](2026-11-26-readmes-split.md) | 16 READMEs over 16 KB split into 67 pages beside them; dated asides stripped |
| [Website analytics apps on the Apps page](2026-11-26-website-analytics-apps.md) | PostHog, Plausible, Umami and Cloudflare Web Analytics connected with a read-only key under Apps, Analytics |
| [Google Analytics, Matomo and Fathom on the Apps page](2026-11-26-more-analytics-apps.md) | three more website analytics apps: a GA4 service account signed in the Worker, Matomo in one request, Fathom five calls at a time; P917-P919 |
| [Sign in with PostHog and Google Analytics](2026-11-26-analytics-sign-in.md) | sign-in through the relay, key second; tokens renewed; daily check, "sign in again" on Home; P933-P939 |
| [Records moved out of docs/, and kept short](2026-11-26-records-out-of-docs.md) | records live in archive/records/, hidden from search; a new record is 4 KB at most, from a template |
| [The Apps page in colour, every Connect a pop-up, no fake login](2026-11-26-apps-pop-ups-and-no-fake-login.md) | logos on their own colour, every Connect a pop-up, a refused key reopens it |
| [A Checkup page that checks every connection daily](2026-11-26-vendor-checkup.md) | Status, Checkup: every outside connection with its last check, Check every connection now; an hourly job checks each daily |
| [The sign-in service linked to every portal by the fleet](2026-11-26-relay-linked-by-fleet.md) | each fleet run finds the relay, fills every portal's empty Sign-in service setting and keeps the relay's list of portals; nobody pastes either; P1008 |
| [Sign-ins fixed: outside calls Cloudflare Workers refused](2026-11-26-workers-redirect-mode.md) | `redirect: 'error'` throws in Workers, so every one-step sign-in failed at its first outside call; now `'manual'` with the `res.ok` check, and lint refuses the old mode |
| [Continue with PostHog fixed: projects read the way PostHog allows](2026-11-26-posthog-projects-by-scope.md) | a sign-in for chosen projects could not list them, so each failed; now each project by its own address in PostHog's region; refusals logged; P1009 |
| [Continue with PostHog fixed again: its 7-day sign-in accepted, failures in the audit log](2026-11-26-posthog-week-long-sign-in.md) | its 7-day token was refused silently; now kept a day and renewed, failed sign-ins audited with their step; P1010 |
| [Website tab remade as a full board, PostHog read in full](2026-11-27-website-board.md) | each analytics app's report as a board of about 15 parts, each opening the app's own page; PostHog asked four questions |
| [The other six website apps fill the board too](2026-11-27-website-other-apps.md) | Plausible, Umami, Google Analytics, Matomo, Fathom and Cloudflare fill the board's parts where their APIs allow, sharing one request's calls; P1017-P1020 |
| [PostHog on the Website board: recordings, errors and a funnel](2026-11-27-website-funnel.md) | the recordings and errors worth a look, each opening in PostHog, and a funnel from two to five steps picked in a pop-up |
| [Cloudflare's own figures for the website's domain](2026-11-27-cloudflare-domain.md) | requests, cache, threats, status codes, countries, security events and bots; P1025-P1030 |
| [Cloudflare's DNS, routed mail and Turnstile on the Website board](2026-11-27-cloudflare-dns-mail-turnstile.md) | DNS lookups, mail through Email Routing and Turnstile join the domain's part, and its sentences join "In plain words"; P1031-P1033 |
| [An analytics app's full view on Reports](2026-11-27-website-full-view.md) | Each app's own view: Apps row, Settings, every call, a chart against the days before, PostHog's right now every 30 seconds; P1034-P1037 |
| [PostHog's recordings in an app's full view](2026-11-27-website-recordings.md) | 50 visits narrowed by chips, a sentence each, one visit's steps in order, each recording watched in PostHog; P1047-P1050 |
| [PostHog recordings played inside the portal](2026-11-27-website-replay.md) | Play, or a time in the steps, plays the visit in the page with Pause, seek and speed; the recording streamed through the portal; P1051-P1054 |
| [PostHog's errors, events and visitors in an app's full view](2026-11-27-website-lists.md) | Errors by how often with their latest visit, every event against the days before, visitors never named with new and returning; P1055-P1058 |
| [Needs you becomes a watcher](2026-11-28-needs-you-watcher.md) | each open alert one row with its fix (Check again, Back up now, Assign to me); a connection that stops working is an alert, emailed once, closed when it answers; P1080-P1083 |
| [Sidebar pins and brand buttons](2026-11-28-sidebar-pins-and-brand-buttons.md) | any page pinned under Home by an Owner; `BrandButton` connects in the app's colours, Data's sign-in on its own; P1084-P1086 |
| [Someone leaves in one press](2026-12-01-someone-leaves.md) | "They left" on a person's Sessions page: account off, file links end, keys and outside services listed to close by hand; P1143-P1144 |
| [Watched for you](2026-12-01-watched-for-you.md) | Reports' Services tab and the Monday email say what the portal found, fixed and still has open; P1133-P1134 |
| [Cloudflare's security events and Workers in an app's full view](2026-11-28-cloudflare-lists.md) | What its security stopped, the latest 100 first, with counts by action and host; each Worker's requests, errors and CPU against the days before; P1076-P1079 |
| [Reports' Website tab shows one analytics app at a time, each by its logo](2026-11-28-apps-apart.md) | No board of every app at once; the first app opens alone; an Apps row of logos, each named on hover; P1087-P1089 |
| [The Website tab: funnel steps for those who may change them, each board headed by its logo](2026-12-01-website-steps-and-logo.md) | Pick the steps only with `connect.analytics.manage`; a save returns to the same app; the app's logo heads its board; P1135-P1137 |
| [The master key moves into Cloudflare Secrets Store](2026-11-27-master-key-in-secrets-store.md) | the KEK in the account's Secrets Store, put there by npm run deploy and bound by every release; connector keys stay sealed in the database |
| [Reports: charts you can explore](2026-11-27-reports-explore.md) | a finger, the mouse or the keys read a chart day by day against the period before; a tap opens the day in the Audit log or zooms to its week; figures pick the chart; Earlier and Later; P1040-P1046 |
| [Reports: one pop-up, no blank room, a report for each kind of work](2026-11-27-reports-focus.md) | the browser titles off the chart; panes stacked in three columns; an area or action opens its own report under Showing; Latest in the log for audit.read; P1070-P1075 |
| [The Apps page remade on the twenty UX laws](2026-11-28-apps-page-remade.md) | a find box, one-row cards with one pill, the app's colour on hover, connected cards marked, failing first; the laws in the design skill; P1120-P1122 |
| [Files: a room filling up shows in Needs you](2026-12-01-files-room-in-needs-you.md) | own room and all files' room past the warning share on Home; P602-P603 |
| [Alerts: the tick box in the row's gutter](2026-12-01-alerts-tick-gutter.md) | the box inside the row's head, an open alert the full width on a phone, the edge the full height, Mute emails fits; P852-P853 |
| [Scheduled jobs: Late jobs and a stopped tick](2026-12-01-scheduled-jobs-late-and-stopped.md) | Late after 15 min; all late: Stopped; P1140-P1141 |
| [Integrations: sign-in first, and why it was hidden](2026-12-01-integrations-sign-in-first.md) | the Vendor told at the top which apps lack sign-in, checklist kept open; Cloudflare token form pre-ticked; every integration's quickest way; P1150-P1151 |
| [Install fixes itself](2026-12-01-install-fixes-itself.md) | known install faults fixed, then retried; deps gate checks packed files |
| [Sturdier and lighter](2026-12-01-sturdier-and-lighter.md) | switched-off parts never run on a guess; stalled storage gives up; outbox replay 12 a call; form page dark; P1170 |
| [The start page starts by itself](2026-12-01-start-by-itself.md) | Production with the Oltrem client portal the first time, then the run and portal picked last; sharing always pressed; P1171 |
| [The unused Zag.js widgets removed](2026-12-01-zag-widgets-removed.md) | Combobox, Menu and DateRange and their five packages; nothing visible changes |
| [The reads a page starts together go as one batch](2026-12-01-reads-grouped.md) | core-http groups same-turn SELECTs into one D1 batch; Home 35 queries → 6, every sidebar page 180 → 76; nothing visible changes |
| [AI assistants read the portal with an API key](2026-12-02-ai-door-read-only.md) | MCP at /hooks/api/mcp: list what the key can read, then read; GET only through the key checks; How to use, AI assistants; P1159-P1160 |
| [One look per job, starting with a person's page](2026-12-02-one-look-per-job.md) | Design rules as one look per job and a page grammar; owner-rules.md; design-a-screen skill; retired-looks test; a person's page rebuilt; P1172-P1177 |
| [API keys remade](2026-12-02-api-keys-remade.md) | levels per section, pause, daily cap, hours, AI on or off, note; one look per job; P1178-P1186 |
| [API keys for AI apps](2026-12-02-api-keys-for-ai-apps.md) | app picker with logos, setup steps, AI changes, History; P1230-P1234 |
| [API keys clearer](2026-12-02-api-keys-clearer.md) | a row a level, Used with, Set all shown to; P1235-P1237 |
| [AI apps sign in without a key](2026-12-02-ai-apps-sign-in.md) | paste the AI door, Allow page, hour-long sign-ins; migration 0107; P1270-P1274 |
| [The AI guide in the AI door](2026-12-02-ai-guide.md) | module guides, the key's limits, ask-first and never changes; P1275-P1277 |
| [API key pages tightened](2026-12-02-key-pages.md) | commands by the name, sidebar groups, brand logo rows; P1278-P1279 |
| [A way back and search for keys](2026-12-02-way-back-and-search.md) | ‹ tab on a record's title line; search opens API keys and groups; P1280 |
| [AI safety switches](2026-12-02-ai-safety-switches.md) | Personal details hidden from AI, Stop all AI, self-pausing keys, MCP 2026-07-28; P1281 |
| [AI changes wait for a yes](2026-12-02-ai-changes-wait-for-a-yes.md) | held under Approvals, Mail opened to AI, sign-in fixes; P1282 |
| [Key powers and AI guides](2026-12-02-key-powers-and-ai-guides.md) | people and keys locked until ticked on a key; mail, people and access guides; P1283 |
| [One look per job on every page](2026-12-02-one-look-everywhere.md) | record heads, one toolbar, dot-and-word states, one card, meter and save bar; P1190-P1197 |
| [Audit log: an opened entry in one order](2026-12-02-audit-entry-calmer.md) | why and what changed first, two lined-up fact lists with Show all beside each value, ids under Technical details; a run of reads is one row; keys by name; P1260-P1261 |
| [Audit log: the exact request and error codes explained](2026-12-02-audit-request-and-errors.md) | address with secrets cut, what was sent by field; unknown /hooks/ logged; code meanings; Export and Tamper check pop-ups; P1262-P1265 |
| [Audit log: everyone sees what they did](2026-12-02-audit-my-activity.md) | My access, What you did: one's own entries of 30 days, `GET /api/audit/mine` (`audit.self`); section managers wait on the owner's pick; P1266 |
| [Audit log: own entries for everyone, a section's for its managers](2026-12-02-audit-section-managers.md) | without `audit.read`: Only yours, and a managed section's rows (`/api/audit/section`, `manages`); never Access's; the owner's pick; P1266 |
| [Audit log: probes as a signal](2026-12-02-audit-probes.md) | Probes beside Refused, a tap to their rows; a run from one address is one row listing each address tried; P1263 reworded |
| [Audit log: an alert on repeated refusals](2026-12-02-audit-watch.md) | `audit.refused` every 5 minutes: one address refused 20 times in 15 minutes, twice in a row, opens an alert; extra Watch for refused calls, off at first, migration 0108; P1267 |
| [Audit log: History on every record's page](2026-12-02-record-history.md) | a History button on each `/x/:id` page, the log at `target=<id>` over 90 days, added by the frame; P1282 |
| [Audit log: a record's History tells its changes first](2026-12-02-record-timeline.md) | narrowed to one record: its name, each change by whom with before → after, then its rows; P1290 (was P1282) |
| [Audit log: sensitive changes as a signal and an alert](2026-12-02-audit-sensitive.md) | Sensitive signal (`SENSITIVE`, `signal=sensitive`); `audit.sensitive` in the extra, renamed Watch the Audit log; P1291 |
| [Audit log: people by their initials, the day in view on a phone](2026-12-02-audit-rows-look.md) | `Avatar` for a person's row, icons for the rest; sticky day under the phone bar; P1292 |
| [Audit log: one log table, in a developer console's style](2026-12-02-audit-log-table.md) | one hairline card, day bands, rows of time, status code and dot, initials, sentence; grey done bars; P1293 |
| [Every list in a developer console's look](2026-12-02-console-lists.md) | `Table`: grey head, `mono`; All jobs one list |
| [Automations: an integration hub](2026-12-03-automations-hub.md) | signed webhook URL in, chat and app actions out, builder, Replay; P1297–P1300 |
| [Lists by the keyboard, exact times](2026-12-03-keyboard-lists.md) | J, K, Enter, X, ? sheet; time tooltips; P1301–P1302 |
| [Invoices paid by card through Stripe](2026-12-03-card-payments.md) | `payments` kind; Pay by card; signed hook; P1303–P1305 |
| [Two-way Google Calendar](2026-12-03-google-calendar.md) | sign in; a portal calendar kept in step; busy blocks bookings; P1306–P1308 |
| [AI apps: ready-made actions](2026-12-03-ai-actions.md) | a tool per job; P1310 |
| [The size gate holds startup time and the real limit](2026-12-03-startup-gate.md) | startup ≤ 500 ms, ≤ 64 MiB; compressed size only printed |
| [Keys locked to their AI app; Cloudflare protection](2026-12-03-ai-app-lock-and-protection.md) | `seen`, `0112`; one press; P1320–P1322 |
| [Each portal is built with only the add-ons it has](2026-12-03-add-ons.md) | `src/addons.ts`, `oltrem addons`; Parts lists Not installed |
| [The framed look on every page](2026-12-03-framed-desktop.md) | head band, record cards, graphite dark, 1440 px cap; P1172 |
| [Section by section: Customers to Admin](2026-12-03-section-design-passes.md) | `RecordHead` in core-ui, page `lead`; every section; P1342–P1352 |
| [The Vendor picks add-ons on the portal](2026-12-03-add-ons-on-the-page.md) | Parts page, no command; the release builds them |
| [Audit log: its code trimmed and made harder to break](2026-12-03-audit-code-trim.md) | `facts()`, `readView()`, one limiter; bad filter, cookie, date safe; P1330 |
| [One copy of the helpers every package repeated](2026-12-03-shared-helpers.md) | `core-crypto/bytes`, `core-ui/words`, `connect/types` |
| [One field check, one who-else-decides, old phone tests archived](2026-12-03-shared-checks.md) | `core-module/fields`, `someoneElseDecides`; `archive/phone-tests/` |
| [Quote and invoice lines shared; three silent failures made loud](2026-12-03-priced-lines-and-louder-failures.md) | `pricedLines`, `PriceLines`; alerts, backup, providers |
| [One sign-in renewal, one key box, one field designer, one link look](2026-12-03-shared-integration-code.md) | `renewSignIn`, `envelopeOnce`, `companyOf`, `TextLink`; P1340–P1341 |
| [No row of its own for one small button](2026-12-04-no-row-for-one-button.md) | record commands on the title's line, head buttons wrap; P1353–P1356 |
| [A record's card on a phone](2026-12-04-record-card-on-a-phone.md) | even buttons, centred facts, `Fact.wide`, empty-day stubs; P1357–P1359 |
| [The portal's mark: bigger and finished](2026-12-04-bigger-portal-mark.md) | 40 px, one-hue fade, soft shadow; P1360 |
| [System pages in plain words, without commands](2026-12-04-status-in-plain-words.md) | check summaries, budget and job names, backup settings buttons; P1361-P1362 |
| [The API keys page: counts across the top](2026-12-04-api-keys-page.md) | count tiles, keys full width, AI card under them; P1363 |
| [Connect an AI app and Allow an AI app: no wide empty bands](2026-12-04-ai-steps-side-by-side.md) | `Steps` `row`, a column a step from 56rem; the Allow page one centred column; CSS 219 KiB; P1374-P1375 |
| [Connect an AI app: a tile an app, each opening its own window](2026-12-05-ai-connect-tiles.md) | `AiConnect` tiles and windows, `signInOf`, `?app=` on Make a key, N connected; P1524-P1525 |
| [Key Shield: catch, slow and stop a stolen API key](2026-12-06-key-shield.md) | checksum, wrong-key slowdown, new country, decoys, This key leaked, 90-day end; P1531-P1534 |
| [A key's head led by its app's logo; standard status words](2026-12-04-key-head-and-standard-words.md) | `AiAppLogo large`, key facts on tiles, Active/Pending/Healthy and the rest; P1378-P1379 |
| [No flicker on a stuck tabs row or a fixed background; one word per state](2026-12-04-flicker-and-one-word-per-state.md) | solid sticky tabs, Aurora and Sunrise on a fixed layer, Enabled/Healthy/Succeeded everywhere; P1380-P1381 |
| [CRM phase 0: room measured, a storage meter](2026-12-04-crm-phase-0-room.md) | startup 132 ms of 500, 454 idle job runs, size warning at 400 MB; P1390 |
| [CRM phase 1: the data core and the first Sales pages](2026-12-04-crm-data-core.md) | `@oltrem/crm`, migration 0114, plane 34, errors 4300; Deals, Contacts, Companies; P1391-P1395 |
| [CRM phase 2: the record page, its timeline, files, followers and custom fields](2026-12-04-crm-record-page.md) | Migration 0115; About, Activity, Related; side panel; `/crm/fields`; P1396-P1401 |
| [CRM phase 3: views, filters, the deal board, bulk changes and the calendar](2026-12-05-crm-views-board.md) | Board with Move to and drag, views, filters, columns, bulk with Undo, calendar; `ctx.all`; P1410-P1416 |
| [CRM safety pass: money, owner, bin and export rights, a 30-day bin, the write reserve](2026-12-05-crm-safety-pass.md) | Rights split with `joins`, `crm_bin`, CSV download, bulk 50 and the write reserve, capped counts; P1422-P1426 |
| [The fleet installs a new client's first portal; the backup key made on the portal](2026-12-04-fleet-installs-new-clients.md) | `OLTREM_FLEET_NEW`, the fleet key's three new rights, `POST /api/backup/key`, `optionalSecrets`; P1405-P1406 |
| [The free plan's daily allowances: fewer rows read and written](2026-12-05-free-plan-resource-cut.md) | live costs measured; migrations 0116-0117; switched-off jobs parked; Reports counts every 15 min; P1420-P1421 |
| [The Apps page remade](2026-12-05-apps-page-makeover.md) | kind cards, slim app rows, one Connected list; P1431-P1433 |
| [Clients get kit updates once a day; the test portal on every push](2026-12-05-clients-once-a-day.md) | `fleet_released_at`, 20 hours, `[release now]`; build minutes last past 20 clients |
| [New clients are found by the fleet](2026-12-05-new-clients-found-by-themselves.md) | empty accounts get a portal; R2 checked, Zero Trust made; unique names (`acme-2-portal`) |
| [API keys get safety guards](2026-12-05-ai-key-guards.md) | `guard` column (0120): ask first, no downloads, records a day, daily email; money asks; idle sign-ins pause; P1425-P1429 |
| [API keys: money hidden, delete with a yes, one clear card](2026-12-05-key-permissions-and-safeguards.md) | `guard` money/api, powers delete 8 and run 16, Permissions and safeguards; P1466-P1470 |
| [CRM pages rebuilt](2026-12-05-crm-pages-rebuild.md) | details, colour, add from a record; migration 0119; P1460-P1464 |
| [Section icons in four styles](2026-12-05-icon-styles.md) | Phosphor duotone default, Solid, Outline, Classic; look's third part; P1476-P1478 |
| [The fleet moves a lost master key](2026-12-05-fleet-moves-master-key.md) | new stored key; data keys rewrapped hourly; old secret then removed |
| [What you can't give is greyed out, with why](2026-12-05-greyed-out-roles.md) | `mine`, `denied`, `lacking`; checked where a role is given; P1483-P1485 |
| [Calmer colours](2026-12-05-calmer-tokens.md) | fields match the card, radius 6/8, lighter shadows, `.ui-pill`; P1479 |
| [Modern look](2026-12-05-modern-look.md) | quiet grey frame, colour on data; P1511 |
| [Home: next step first](2026-12-06-home-get-started-first.md) | open steps first, done folded; repeated alerts one row; P1530 |
| [Find box on its own line](2026-12-06-phone-find-box.md) | phone toolbar wraps, tiles 12rem, buttons off crowded tabs; P1552 |
| [Users and access reworked](2026-12-06-users-access-rework.md) | role search, refused reasons, More menu, role tally, one open review; P1553-P1559 |
| [Alerts, error codes, audit entry](2026-12-07-alerts-and-error-codes.md) | false alerts stopped; /docs/errors; compact open entry; P1598-P1600 |
| [Sections switched off](2026-12-07-sections-off.md) | CRM and others off for a role, group or person, Off wins; migration 0149; P1602-P1603 |
| [JSON view](2026-12-08-json-view.md) | one box with Check, exact errors, standard words; P1634-P1635 |
| [Deactivate, not delete](2026-12-09-deactivate-not-delete.md) | keys, roles, groups deactivated; P1712-P1714 |
| [Export and import rights](2026-12-09-export-import-permissions.md) | own permission per export, import, bulk; P1702-P1703 |
| [Look choices](2026-12-05-look-choices.md) | icon colour, density, text size per person; P1520, P1523 |
| [Needs you as a real watcher](2026-12-05-needs-you-watcher.md) | Check again route, plain health alerts, SPF/DMARC check; migration 0124; P1500-P1503 |
| [The owner's monthly report](2026-12-05-monthly-report.md) | optional email on the 1st; Backed up and Who has access sections; migration 0125; P1505-P1507 |
| [The visual QA loop](2026-12-06-visual-qa-loop.md) | page pictures, Haiku inspectors, Sonnet lead; readable times, CRM audit words, chosen chip in view; P1560-P1562 |
| [Every pop-up a card in the middle of the screen](2026-12-06-dialogs-centred.md) | dialogs and confirms centred on a phone too, growing in and out, side panels still slide; P854-P856 |
| [Quotes and invoices as full documents](2026-12-08-document-groundwork.md) | taxes, discounts, schedule, links; migrations 0150-0152 |
| [The quote builder with a live preview](2026-12-08-quote-builder.md) | one editor, live paper, products, settings; P1605-P1609 |
| [Quotes as PDF files](2026-12-08-quote-pdf.md) | `paperPdf`, a kept copy at send, Download PDF for staff and customers; P1610-P1612 |
| [Quotes and invoices as full documents](2026-12-08-document-groundwork.md) | taxes, discounts, schedule, links, one sums file; CRM products; migrations 0150-0152 |
| [The quote builder with a live preview](2026-12-08-quote-builder.md) | one editor, live totals and paper, products, settings, duplicate; P1605-P1609 |
| [The CRM made over](2026-12-08-crm-makeover.md) | facts once, About first, one-row heads, no red pop-ups, bookings time line; P1613-P1617 |
| [One baseline migration](2026-12-08-one-baseline-migration.md) | 129 kit files in one |
| [CRM sync](2026-12-08-crm-sync.md) | related by link, new quote or invoice from a record, timeline lines, accepted quote wins its deal; P1620-P1623 |
| [Quote follow-ups and part invoices](2026-12-09-quote-follow-ups.md) | follow-up emails by rule (quote, company, portal), an invoice for each payment part; P1664-P1666 |
| [Manufacturing as an add-on](2026-12-09-manufacturing-addon.md) | the Manufacturing line details leave the quotes for their own add-on; a module may offer line detail sets |
| [Shipping as an add-on](2026-12-09-shipping-addon.md) | packing slips and partial shipments of accepted quotes in their own add-on; P1667-P1669 |
| [Receiving as an add-on](2026-12-09-receiving-addon.md) | supplier orders and goods received with batch, inspection and certificate in their own add-on; P1670-P1672 |
| [Upload tray](2026-12-09-upload-tray.md) | tray on every page, parts past 100 MB, Trash meter; P1690-P1695 |

---
title: "Phone tests owed: the Apps page"
status: living
owner: vendor
last_verified: 2026-11-25
sources: [archive/records/2026-12-02-ai-apps-sign-in.md; archive/records/2026-11-22-apps-page-and-one-click-connect.md; archive/records/2026-11-26-analytics-sign-in.md; archive/records/2026-11-26-relay-linked-by-fleet.md; archive/records/2026-11-23-apps-logs-connected-look.md; archive/records/2026-11-24-everyones-links.md; modules/connect/README.md; modules/developer/README.md]
---

# Phone tests owed: the Apps page

> **In plain words.** Phone tests still owed on Admin, Integrations, Apps. A passed or failed
> line moves to [Phone tests owed](phone-tests.md) with the date.

Owed from before 2026-11-27 (chat alert, analytics apps and their sign-in): [the archived list](../archive/phone-tests/phone-tests-apps.md).

### API keys made safer, webhook replay, 26 November

From [record](../archive/records/2026-11-26-api-keys-safer-retries-replay.md):

| # | Open | You should see |
|---|---|---|
| P998 | Developer, a webhook, Rotate secret, 1 day | New secret once; old one signs until tomorrow |
| P999 | A webhook off after failures | Resend missed events: it is on, ten go every five minutes |

### Vendor checkup of every connection, 26 November

From [record](../archive/records/2026-11-26-vendor-checkup.md):

| # | Open | You should see |
|---|---|---|

From [record](../archive/records/2026-11-26-relay-linked-by-fleet.md):

| # | Open | You should see |
|---|---|---|

From [record](../archive/records/2026-11-26-posthog-projects-by-scope.md):

| # | Open | You should see |
|---|---|---|
| P1009 | Apps, PostHog, Continue with PostHog; pick a project, allow | Back on Connect, project picked, saved; a reload clears a failure |

From [record](../archive/records/2026-11-26-posthog-week-long-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P1010 | The same, allow | "Pick your PostHog project"; Connect saves it. A failure: an Audit log row naming the step |

### AI apps sign in without a key, 2 December

From [record](../archive/records/2026-12-02-ai-apps-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P1281 | Claude reads an email; Pause AI access | a•••@…; refused |
| P1320 | New key from Claude; its Audit row | App, model, Connection |
| P1321 | Same key from ChatGPT | Paused; Needs you |
| P1322 | Website, Cloudflare, Protection; Turn on | That row turns green |
| P1363 | API keys, Connect an AI app: tap Gemini, then Grok | A window each; the page never moves |
| P1364 | Connect an AI app, Le Chat; follow it | Allow page, chat.mistral.ai |
| P1366 | In Claude: "make a list Test with a@example.com and b@example.com, they asked for email" | Approvals asks; then the list has 2 |
| P1368 | In Claude: "email a@example.com hello"; Approve it; ask Claude to resend | Sent shows it once |
| P1369 | API keys, Claude's key, Limits | Recipients per email 200; Emails 5 a day, 0 sent today |
| P1370 | Change limits, Email sends 1 a day; in Claude send two emails, approving each | The second is refused: today's sends are used |
| P1371 | Connect Gemini: Open Gemini, paste, Allow | Back in Gemini, connected, no red notice |
| P1524 | Connect an AI app with Claude connected | Claude's tile: 1 connected |
| P1525 | Gemini's window: Make a key for Gemini | Make a key opens, Gemini picked |
| P1531 | Make a key | Access ends shows 90 days; the key shown ends in `_` and 8 letters |
| P1532 | API keys, Make a decoy, Make decoy | Its secret shows once; the list says Decoy |
| P1533 | A key, Permissions: tick Pause if used from a new country, Save | Overview, Safeguards: Pauses in a new country |
| P1534 | A key, This key leaked, Secure it | A new secret shows once; Status Paused; the old secret is refused |
| P1535 | A key, Permissions, Limits | Each label says per what; the choices are numbers |
| P1536 | API keys with keys | Keys beside the Connect an AI app list (under on a phone) |
| P1537 | Make a key: pick Your program | The tick sits right, clear of the name; step numbers centred on their titles |
| P1545 | API keys, Pause AI access | Striped band on top; keys say AI paused |
| P1546 | Band's Resume AI access | Band gone; keys Active |
| P1547 | Paused, non-Owner | Ask your Owner; no Resume |
| P1548 | A key paused by refused calls | Band says why; Denied requests: verdict, rule; networks open to addresses (Audit log links) |
| P1549 | A blocked or flagged key | Status Blocked or Flagged; flagged offers Secure the key, no Resume |
| P1550 | A key paused for too many calls in a day | Band: more than 5,000 calls today; Resume works |
| P1551 | In Claude: "what do you do when a call is refused?" | It waits or stops; it never resends the same call |
| P1563 | Make a key; its Permissions tab | "Narrow what this key can do" folded, open when narrowed; two columns on a computer |
| P1574 | A key used from Claude or ChatGPT; its page, Limits card | Model (as the AI said) and Tools used, such as read, find_contacts |
| P1575 | Ask Claude to add a CRM field or pipeline | It waits under Approvals; find_contacts and log_crm_activity work at once |
| P1624 | Viewer-role key, Email at Edit; its page | Limited by role band, Email read-only, Change role |
| P1625 | That key from Gemini: send an email | Not offered; a refusal names what the role lacks |
| P1626 | Allow an AI app, phone | Says what each role does; Read and change under Viewer stops |
| P1627 | In Claude: "what time off is waiting", "clock me in" | find_time_off, clock_in answer; no tool past the key's role |
| P1628 | Connect an AI app | Microsoft Copilot, Make, Power BI and Excel tiles, each with its steps |
| P1629 | Viewer Gemini key: ask it to send an email | It says why and what to do |
| P1650 | Open /access/keys/sign-in bare | No sign-in request, Connect an AI app |
| P1651 | Key, 2 changes a day: 1 refused, 2 good | Refused one not counted |
| P1720 | Ask an AI app for CRM reports | Pipeline by stage, win rate |
| P1790 | Ask an AI app for a client's product prices | Their prices, by product |
| P1830 | Ask an AI app what needs someone today | It checks each section's to-do list |
| P1831 | Ask it for open alerts, the last deploy, failed sign-ins | find_alerts, deploy_status, find_audit_entries answer |
| P1552 | A blocked key, called again | Cloudflare's 403 page; This key leaked lets the new secret in |
| P1367 | In Claude: make template Spring offer, send it to the Test list | Templates shows it; the AI shows the first copy and people, and asks |

### Automations as an integration hub, 3 December

From [record](../archive/records/2026-12-03-automations-hub.md):

| # | Do | See |
|---|---|---|
| P1297 | New automation: Another app calls it, Slack, Continue with Slack | Back on Details, channel chosen |
| P1298 | Its Webhook URL called from Zapier, then again | Slack gets it once |
| P1299 | Stripe signature check; a Stripe test event | Runs; unsigned refused |
| P1300 | Show data; Replay; New webhook URL | Wraps; a second run; old URL 404 |
| P1423 | Connect Gemini with a second Google account, Allow | Allow says you have a sign-in; list shows Gemini and Gemini 2 |
| P1424 | API keys list | One row of chips (Active, Paused, Never used, Open to AI and more) with counts; each filters |
| P1425 | Key: tick Require approval for every change; its AI app adds a task | Waits under Approvals; Approve adds it |
| P1426 | Ask an AI app to change an invoice, quote or expense | It waits under Approvals, even with Read and change |
| P1427 | Records read 100 a day; ask the AI to list many customers | After about 100 records it says today's records are read |
| P1428 | Block downloads; ask the AI for a CSV export | Refused: this key may not download files |
| P1429 | Email me its activity; the AI changes something | The next day, one email listing its changes |
| P1465 | Connect an AI app again, on the Allow page | A Name box filled in with "Gemini 2"; type Gemini (work), Allow: the list shows that name |
| P1466 | A key's page, Change | One card, Permissions and safeguards, four groups; two columns on a computer |
| P1467 | Ask an AI app for invoice totals or deal amounts | Amounts show as hidden; tick See money figures, Save, ask again: the amounts show |
| P1468 | Tick Also hide in API responses; read customers with the key from a program | Emails and amounts come back hidden, as for AI apps |
| P1469 | Tick Delete with approval; ask the AI to delete a contact | Waits under Approvals; Approve deletes it; the bin never erases |
| P1470 | Tick Run automations; ask the AI to run one | It runs at once; untick it and the run waits for a yes |
| P1486 | Ask an AI app to give a CRM deal to someone else, or move it to Won | It waits under Approvals; other changes to the deal go through |
| P1487 | Audit log, a row an AI app made, open it | "Came in" names the app and its tool, such as its change tool |
| P1732 | A file's page, Save to Google Drive; pick the Google account | Back on the file: "Saved to Google Drive."; a folder named for the company holds it |
| P1733 | An invoice or a quote, Save to Google Drive, twice in an hour | The PDF is in the same folder; the second goes with no Google sign-in |
| P1734 | A file over 20 MB, Save to Google Drive | "Over 20 MB", nothing sent; a folder or view-only file has no button |
| P1735 | Apps, Analytics, Search Console, Continue with Google | Allow, then pick your website; no key box anywhere |
| P1736 | Reports, Website, Search Console | "Clicks from Google", "Shown in Google", searches; never "Visitors" |
| P1910 | Tasks, Board; Move to on a card; Done | The card moves between columns |
| P1911 | Tasks, Calendar; Next month | Tasks on their due days; a list by day on a phone |
| P1912 | A task: add and tick a step; a weekly task, mark done | Steps count; next one a week on |
| P1915 | Settings, Support mailboxes: add an inbox address; mail it; open the case | A new case with the thread; a reply is its first answer |

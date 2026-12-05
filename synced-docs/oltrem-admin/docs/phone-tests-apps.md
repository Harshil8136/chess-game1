---
title: "Phone tests owed: the Apps page"
status: living
owner: vendor
last_verified: 2026-11-25
sources: [archive/records/2026-12-02-ai-apps-sign-in.md; archive/records/2026-11-22-apps-page-and-one-click-connect.md; archive/records/2026-11-26-analytics-sign-in.md; archive/records/2026-11-26-relay-linked-by-fleet.md; archive/records/2026-11-23-apps-logs-connected-look.md; archive/records/2026-11-24-everyones-links.md; modules/connect/README.md; modules/developer/README.md]
---

# Phone tests owed: the Apps page

> **In plain words.** The phone tests still owed on Admin, Integrations, Apps, moved here from
> [the flows list](phone-tests-flows.md) on 23 November so each list stays small enough to read
> whole. They run the same way, and a passed or failed line moves to
> [Phone tests owed](phone-tests.md)'s "Passed" or "Failed, to fix" with the date.

Owed from before 2026-11-26 (chat alert, analytics apps): [the archived list](../archive/phone-tests/phone-tests-apps.md).

### Sign in with PostHog and Google Analytics, 26 November

Before P934 and P935: the relay deployed again, and for Google its app's Analytics APIs and return
address set (the relay's README, Google).

From [record](../archive/records/2026-11-26-analytics-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P934 | Continue with PostHog, Authorize on PostHog's page | Back on the portal: "Signed in to PostHog." and your projects; Connect on one opens its page with the last 7 days, and no key was asked for |
| P935 | Apps, Analytics, Google Analytics, Continue with Google, pick your account, Allow | Your GA4 properties listed; Connect on one opens its page with the last 7 days |
| P936 | Continue with PostHog again, then Cancel on PostHog's page | Back on PostHog's Connect page: you cancelled, so nothing was connected |
| P937 | A signed-in connection's page | "Reconnect" and, closed, "Or use a key"; pasting a key there and saving keeps it working on the key |
| P938 | Remove the portal's access in PostHog; a day later, Home | Needs you: "PostHog stopped answering", opening Continue with PostHog; signing in clears it |

### The Apps page remade, 28 November

From [record](../archive/records/2026-11-28-apps-page-remade.md):

| # | Open | You should see |
|---|---|---|
| P1120 | Apps, on a phone and a computer | Find an app; tiles two across on a phone, each on its app's colour with a big logo and a pill; your connections as live cards on top |
| P1121 | Type "post", then "zzz" | Only PostHog; then "No app by that name here" with Connect any other app |
| P1122 | A failing and a working connection | Connected lists the failing first; the app's card has a red dot on its logo |
| P1130 | Tap Slack's name | A side panel: what it does, your connections, then Connect or Add another; each chip has a count |
| P1131 | Apps, Slack, with no Slack app on the sign-in service | The paste-a-link steps, no Continue with Slack |
| P1132 | Apps as the Vendor, at the foot | Optional: one-press sign-in, N of 7 ready, folded; each app not ready has steps |
| P1150 | Apps as the Vendor, with an app not set up | No warning at the top; that app's card keeps its key box |
| P1151 | Apps, Analytics, Cloudflare Web Analytics, Make the token | Cloudflare's token form with three read permissions ticked |
| P1153 | Email settings (Mail) | Continue with Resend (or Google), approve; back signed in; Connect passes with no key (Google: no address box, the test comes from your Gmail) |
| P1154 | Apps, Analytics, PostHog | A narrow window: title and close only, two tiles with a moving light, three facts; a press on one opens the three promises; Use a key instead at the foot's left, a solid Continue with PostHog on the right |
| P1155 | Apps, Analytics, PostHog, then Use a key instead | The key's window opens; Back to one-press sign-in returns to the first |
| P1156 | Apps, Analytics, Cloudflare Web Analytics | Continue with Cloudflare (card and window), then pick your site |
| P1157 | Continue with Cloudflare, allow on Cloudflare's page | Back on the portal, "Signed in to Cloudflare Web Analytics" and your sites listed; Connect: the first check passes with no token made |
| P1158 | Reports, Website, the Cloudflare connection made in P1157 | Visits and views show, the same as with a token |

### Every Connect a pop-up, in colour, no fake login, 26 November

From [record](../archive/records/2026-11-26-apps-pop-ups-and-no-fake-login.md):

| # | Open | You should see |
|---|---|---|
| P942 | Apps, Chat, Connect on Slack (or Discord) | A pop-up with numbered steps; with the sign-in service set, Continue with Slack |
| P943 | Apps, Analytics, Connect on Plausible | A pop-up over the Apps page, never a page of its own; Cancel or Escape leaves you on Apps |
| P944 | In that pop-up, a wrong key, then Connect | The pop-up opens again with what went wrong and what you typed, still on Apps |
| P945 | Apps, Analytics, Connect on PostHog | A pop-up: PostHog’s Continue button; Use a key instead opens its own window |
| P946 | Apps, Data, Connect on Supabase; then Any other database | Each a pop-up over Apps with its fields; the second takes pasted details and finds the database |
| P947 | Every Connect pop-up, and Customers and Files settings | No box shows the browser's password dots as a password field, and no button says "Sign in with" |

### API keys made safer, webhook replay, 26 November

From [record](../archive/records/2026-11-26-api-keys-safer-retries-replay.md):

| # | Open | You should see |
|---|---|---|
| P998 | Integrations, Developer, a webhook, Rotate secret, 1 day | The new secret once; the webhook reads The old secret also signs until tomorrow's time |
| P999 | A webhook switched off after failures, with events since | Resend missed events; after pressing, it is on and the notice says they go ten every five minutes |

### Vendor checkup of every connection, 26 November

From [record](../archive/records/2026-11-26-vendor-checkup.md):

| # | Open | You should see |
|---|---|---|
| P1003 | Status | A Checkup chip under the tabs; it opens Status, Checkup with Status still marked |
| P1004 | Status, Checkup | Every connected service, failing first: logo, last check and when, Open |
| P1005 | Check every connection now | "Checked every connection"; over six, "Press again for the rest" |
| P1006 | Checks in the audit log | A row a check; daily by providers.checkup |
| P1007 | Checkup on a phone | No sideways scroll; names wrap |

From [record](../archive/records/2026-11-26-relay-linked-by-fleet.md):

| # | Open | You should see |
|---|---|---|

From [record](../archive/records/2026-11-26-posthog-projects-by-scope.md):

| # | Open | You should see |
|---|---|---|
| P1009 | Apps, Analytics, PostHog, Continue with PostHog; pick your project, allow | Back on Connect with your project to pick; picked, it is saved. After a failure, a reload clears the notice |

From [record](../archive/records/2026-11-26-posthog-week-long-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P1010 | The same, allow | "Pick your PostHog project"; Connect saves it. A failure: an Audit log row naming the step |

### AI apps sign in without a key, 2 December

From [record](../archive/records/2026-12-02-ai-apps-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P1271 | Claude: add the AI address; Allow | It answers |
| P1277 | Ask Claude to invite a customer | Asks first |
| P1281 | Claude reads an email; Stop all AI | a•••@…; refused |
| P1282 | Claude edits a template; Approve | Waits; done once |
| P1283 | Tick Manage people; Claude invites; untick | Invited; locked |
| P1295 | Key Permissions: tick Manage people; Change | Unlocked; small tiles |
| P1310 | Claude: test a template | test_template |
| P1311 | Add a task; ask Claude what changed | The task, once |
| P1320 | New key from Claude; its Audit row | App, model, Connection |
| P1321 | Same key from ChatGPT | Paused; Needs you |
| P1323 | Say another model; Audit row | Changed: model |
| P1322 | Website, Cloudflare, Protection; Turn on | That row turns green |
| P1363 | API keys, Connect an AI app, Gemini | 3 steps, Address |
| P1364 | Connect an AI app, Le Chat; follow it | Allow page, chat.mistral.ai |
| P1365 | Connect an AI app, Gemini: press Copy and open Gemini | Gemini opens in a new tab; paste in Connect to an MCP server puts the address |
| P1366 | In Claude (portal connected): "make a list called Test with a@example.com and b@example.com, they asked for email" | Approvals asks; after Approve the list shows 2 people |
| P1368 | In Claude: "email a@example.com hello"; Approve it under Approvals; ask Claude to send it again | Sent shows it once, right after Approve |
| P1369 | API keys, Claude's key, Limits | Email: 200 people a send, 5 sends a day, made today |
| P1370 | Change limits, Email sends 1 a day; in Claude send two emails, approving each | The second is refused: today's sends are used |
| P1371 | Connect an AI app, Gemini: Copy and open, paste in Gemini, Allow | Gemini's devmode page opens; after Allow you land back in Gemini, connected, no red notice |
| P1367 | In Claude: "make a campaign template Spring offer: heading Our spring offer, words Ten percent off", then "send it to the Test list" | Templates shows Spring offer with no button; before starting, the AI shows the first copy, people and skipped and asks you |

### Automations as an integration hub, 3 December

From [record](../archive/records/2026-12-03-automations-hub.md):

| # | Do | See |
|---|---|---|
| P1297 | New automation: Another app calls it, Slack, Continue with Slack | Back on Details, channel chosen |
| P1298 | Its Webhook URL called from Zapier, then again | Slack gets it once |
| P1299 | Stripe signature check; a Stripe test event | Runs; unsigned refused |
| P1300 | Show data; Replay; New webhook URL | Wraps; a second run; old URL 404 |
| P1423 | API keys, Connect an AI app, Gemini: sign in with a second Google account, Allow | The Allow page says you already have a sign-in; after Allow the list shows Gemini and Gemini 2, both used, each with its own history |
| P1424 | API keys list | No big tiles: one row of chips (All, Active, Paused, Expiring soon, Never used, Open to AI, Revoked) with counts, only those above 0; each filters the list |
| P1425 | A key's page, Change: tick Ask before every change, Save; ask its AI app to add a task | It says the change waits under Approvals; approving it there adds the task |
| P1426 | Ask an AI app to change an invoice, quote or expense | It waits under Approvals, even with Read and change |
| P1427 | Records read 100 a day; ask the AI to list many customers | After about 100 records it says today's records are read |
| P1428 | Block downloads; ask the AI for a CSV export | Refused: this key may not download files |
| P1429 | Email me what it did; the AI changes something | The next day, one email listing its changes |
| P1465 | Connect an AI app again, on the Allow page | A Name box filled in with "Gemini 2"; type Gemini (work), Allow: the list shows that name |
| P1466 | A key's page, Change | One card, Permissions and safeguards, in four groups: AI access, Data visibility, Safeguards, Elevated permissions; two columns on a computer, one on a phone |
| P1467 | Ask an AI app for invoice totals or deal amounts | Amounts show as hidden; tick See money figures, Save, ask again: the amounts show |
| P1468 | Tick Hide them in API calls too; read customers with the key from a program | Emails and amounts come back hidden, as for AI apps |
| P1469 | Tick Delete with a yes; ask the AI to delete a contact | It waits under Approvals; approving deletes it. Erasing from the bin is always refused |
| P1470 | Tick Run automations; ask the AI to run one | It runs at once; untick it and the run waits for a yes |

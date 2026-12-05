---
title: "Phone tests owed: the Apps page: owed before 2026-11-25"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [docs/phone-tests-apps.md, which held these lines until 2026-12-05]
---

# Phone tests owed: the Apps page: owed before 2026-11-25

> **In plain words.** The phone tests of changes made before 2026-11-25, moved here from
> [the living list](../../docs/phone-tests-apps.md) on 2026-12-05 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

### The Apps page and one-click connect, 22 November

From [record](../records/2026-11-22-apps-page-and-one-click-connect.md):

| # | Open | You should see |
|---|---|---|
| P377 | Slack, after the relay is set up: Continue with Slack, pick a channel, Allow | Back on Apps, "Slack is connected. A test was sent"; the row is marked for a moment; the test line is in the channel |
| P378 | Discord the same way; then press Cancel on Discord's page instead of Authorize | First: connected, the test arrives. Then: "You cancelled on the app’s page, so nothing was connected" |
| P379 | Spreadsheets, Google Sheets, pick a list, Create the sheet in Google | Google asks for your account; a new Google Sheet opens with the list filling in; Connected lists it |
| P380 | Any other app; paste a Zapier, Make or n8n link (or a Slack Incoming Webhook) | Connected names the app it worked out (Zapier automation, Slack alerts); a Slack Workflow link is refused with what to paste instead |
| P381 | A row under Connected: Send test, Pause, Turn on, Delete | Each says what it did; Paused shows a grey dot; Delete asks first |
| P382 | Calendar, Outlook, Create my link; then Google Calendar | Outlook's panel offers Outlook.com and work or school; Google's link is a second one, and both rows are listed |
| P383 | As a person without the Developer permission | The chat and automation cards are greyed with "Ask an Owner"; Calendar still works |
| P385 | Any other app; paste the address of a Slack channel page (app.slack.com/…) | Refused: it says this is a Slack page and where the webhook link is |

### The Apps page: logos, what is running, logs, 23 November

From [record](../records/2026-11-23-apps-logs-connected-look.md):

| # | Open | You should see |
|---|---|---|
| P470 | With Airtable connected: the Airtable card | It shows Working (or Not answering) with the base's name, how fast it answered and when; tapping it opens that database's page, not Connect. "Add another" under it opens the Airtable connect page |
| P471 | Connected, at the top | One line such as "2 working, 1 needs a look"; the Airtable base is listed among the rows and opens its page |
| P473 | Open a calendar link in another app (or a browser), then System, Audit log | A row "connect.received" for that link: its name, whose it is, how many events, the address it came from; the link's own address is not in it |
| P474 | A connected database's page, open a table; then the Audit log | A row "data.read-connections-rows" naming the database, with no rows or search words in it |

### Everyone's links, 24 November

From [record](../records/2026-11-24-everyones-links.md):

| # | Open | You should see |
|---|---|---|
| P512 | As an Owner, Admin, Integrations, Apps, then "Links your team made" in the Calendar part | It opens Everyone's links: it lists every calendar and spreadsheet link, whose it is and when it was last used |
| P513 | Delete on someone else's link, then Delete link | It asks first, then says the link is deleted; the list no longer has it, and the Audit log has "connect.end" naming whose it was |
| P514 | As a person without that permission, Apps | No "Links your team made"; their own links still under Connected |

### A stopped chat alert on Home, 25 November

From [Developer](../../modules/developer/README.md):

| # | Open | You should see |
|---|---|---|
| P797 | A Slack or Discord alert; delete its channel; after the next change, Home | Needs you: "<name> is failing", opening the alert; after ten: "<name> stopped sending" |
| P798 | The same Home, as someone who cannot keep the webhooks | No such line |
| P895 | Admin, Developer, open a webhook that has deliveries | Above the deliveries: the share delivered, how many wait, the typical and slowest answer |
| P896 | The same, for a webhook whose last delivery failed (for example a wrong address) | A notice with when it failed, the answer, and what to do, such as checking the address in Settings |

### Website analytics apps, 26 November

From [record](../records/2026-11-26-website-analytics-apps.md):

| # | Open | You should see |
|---|---|---|
| P910 | As an Owner, Admin, Integrations, Apps, then the Analytics filter | PostHog, Plausible, Umami and Cloudflare Web Analytics, each with its logo and a line on what it reads |
| P911 | PostHog's card | The steps in PostHog with links to its pages, then Name, Region, Project ID and Personal API key; a key starting phc_ is refused with what to make instead |
| P912 | Fill them with a real key, then Connect PostHog | Its page: Connected, the last check Working, and the last 7 days: visitors, visits, page views, the share that left, the average visit, page views each day, top pages, sources and countries |
| P913 | On that page, Check now; then Open in PostHog | Checked; PostHog's web analytics opens in a new tab |
| P914 | Change the key with a wrong key, then Save and check | "Saved, but PostHog did not answer" with "PostHog refused the key"; Apps shows it under Connected as Not answering |
| P915 | Disconnect, then Disconnect again in the window; then as someone without the permission, Apps, Analytics | Disconnected, the card back to Connect; the other person sees the four cards greyed with "Ask an Owner" |
| P916 | Connect PostHog; Reports, Website; 7, 30, 90 days | Visitors, page views, top lists, Open in PostHog; a refused key: "could not be read" with a link |

From [record](../records/2026-11-26-more-analytics-apps.md):

| # | Open | You should see |
|---|---|---|
| P930 | Apps, Analytics, Google Analytics, Use a key instead; follow its four steps, paste the JSON key file and the property ID, then Connect | Its page with the last 7 days, the live count, and your own events without page_view; pasting a G- ID is refused with what to paste instead |
| P931 | Apps, Analytics, Matomo; your Matomo's address (with its folder, if any), the site ID and a token, then Connect | Its page with the last 7 days; with a wrong token, "Matomo refused the token" and a link back |
| P932 | Apps, Analytics, Fathom; the site ID and a read-only API key, then Connect | Its page with visitors, page views, countries and the live count |

P930 to P932 were first numbered P917 to P919, which the Data list took at the same time.

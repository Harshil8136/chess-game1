
| P1003 | Status | A Checkup chip under the tabs; it opens Status, Checkup with Status still marked |
| P1004 | Status, Checkup | Every connected service, failing first: logo, last check and when, Open |

### API keys made safer, webhook replay, 26 November (moved 20 December)

From [record](../records/2026-11-26-api-keys-safer-retries-replay.md):

| # | Open | You should see |
|---|---|---|
| P998 | Developer, a webhook, Rotate secret, 1 day | New secret once; old one signs until tomorrow |
| P999 | A webhook off after failures | Resend missed events: it is on, ten go every five minutes |

### Vendor checkup of every connection, 26 November (moved 20 December)

From [record](../records/2026-11-26-vendor-checkup.md):

| # | Open | You should see |
|---|---|---|

From [record](../records/2026-11-26-relay-linked-by-fleet.md):

| # | Open | You should see |
|---|---|---|

From [record](../records/2026-11-26-posthog-projects-by-scope.md):

| # | Open | You should see |
|---|---|---|
| P1009 | Apps, PostHog, Continue with PostHog; pick a project, allow | Back on Connect, project picked, saved; a reload clears a failure |

From [record](../records/2026-11-26-posthog-week-long-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P1010 | The same, allow | "Pick your PostHog project"; Connect saves it. A failure: an Audit log row naming the step |

### AI apps sign in, 2 December (moved 6 December)

| # | Open | You should see |
|---|---|---|
| P1271 | Claude: add the AI address; Allow | It answers |
| P1277 | Ask Claude to invite a customer | Asks first |
| P1282 | Claude edits a template; Approve | Waits; done once |
| P1323 | Say another model; Audit row | Changed: model |
| P1365 | Gemini: Open Gemini, paste | Address set |

### The Apps page remade, 28 November (moved 6 December)

| # | Open | You should see |
|---|---|---|
| P1153 | Email settings (Mail) | Continue with Resend (or Google), approve; back signed in; Connect passes with no key (Google: no address box, the test comes from your Gmail) |
| P1154 | Apps, Analytics, PostHog | A narrow window: title and close only, two tiles with a moving light, three facts; a press on one opens the three promises; Use a key instead at the foot's left, a solid Continue with PostHog on the right |
| P1155 | Apps, Analytics, PostHog, then Use a key instead | The key's window opens; Back to one-press sign-in returns to the first |
| P1156 | Apps, Analytics, Cloudflare Web Analytics | Continue with Cloudflare (card and window), then pick your site |
| P1157 | Continue with Cloudflare, allow on Cloudflare's page | Back on the portal, "Signed in to Cloudflare Web Analytics" and your sites listed; Connect: the first check passes with no token made |
| P1151 | Apps, Analytics, Cloudflare Web Analytics, Make the token | Cloudflare's token form with three read permissions ticked |
| P1158 | Reports, Website, the Cloudflare connection made in P1157 | Visits and views show, the same as with a token |
| P1120 | Apps, on a phone and a computer | Find an app; tiles two across on a phone, each on its app's colour with a big logo and a pill; your connections as live cards on top |
| P1121 | Type "post", then "zzz" | Only PostHog; then "No app by that name here" with Connect any other app |
| P1122 | A failing and a working connection | Connected lists the failing first; the app's card has a red dot on its logo |
| P1130 | Tap Slack's name | A side panel: what it does, your connections, then Connect or Add another; each chip has a count |
| P1131 | Apps, Slack, with no Slack app on the sign-in service | The paste-a-link steps, no Continue with Slack |
| P1132 | Apps as the Vendor, at the foot | Optional: one-press sign-in, N of 7 ready, folded; each app not ready has steps |
| P1150 | Apps as the Vendor, with an app not set up | No warning at the top; that app's card keeps its key box |

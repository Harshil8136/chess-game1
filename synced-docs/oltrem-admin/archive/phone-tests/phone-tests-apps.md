

### Sign in with PostHog and Google Analytics, 26 November

Before P934 and P935: the relay deployed again, and for Google its app's Analytics APIs and return
address set (the relay's README, Google).

From [record](../records/2026-11-26-analytics-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P934 | Continue with PostHog, Authorize on PostHog's page | Back on the portal: "Signed in to PostHog." and your projects; Connect on one opens its page with the last 7 days, and no key was asked for |
| P935 | Apps, Analytics, Google Analytics, Continue with Google, pick your account, Allow | Your GA4 properties listed; Connect on one opens its page with the last 7 days |
| P936 | Continue with PostHog again, then Cancel on PostHog's page | Back on PostHog's Connect page: you cancelled, so nothing was connected |
| P937 | A signed-in connection's page | "Reconnect" and, closed, "Or use a key"; pasting a key there and saving keeps it working on the key |
| P938 | Remove the portal's access in PostHog; a day later, Home | Needs you: "PostHog stopped answering", opening Continue with PostHog; signing in clears it |

### AI apps sign in without a key, 2 December (older rows)

From [record](../records/2026-12-02-ai-apps-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P1283 | Tick Manage people; Claude invites; untick | Invited; locked |
| P1295 | Key Permissions: tick Manage people; Change | Unlocked; small tiles |
| P1310 | Claude: test a template | test_template |
| P1311 | Add a task; ask Claude what changed | The task, once |
| P942 | Apps, Chat, Connect on Slack (or Discord) | A pop-up with numbered steps; with the sign-in service set, Continue with Slack |
| P943 | Apps, Analytics, Connect on Plausible | A pop-up over the Apps page, never a page of its own; Cancel or Escape leaves you on Apps |
| P944 | In that pop-up, a wrong key, then Connect | The pop-up opens again with what went wrong and what you typed, still on Apps |
| P945 | Apps, Analytics, Connect on PostHog | A pop-up: PostHog’s Continue button; Use a key instead opens its own window |
| P946 | Apps, Data, Connect on Supabase; then Any other database | Each a pop-up over Apps with its fields; the second takes pasted details and finds the database |
| P947 | Every Connect pop-up, and Customers and Files settings | No box shows the browser's password dots as a password field, and no button says "Sign in with" |
| P1005 | Check every connection now | "Checked every connection"; over six, "Press again for the rest" |
| P1006 | Checks in the audit log | A row a check; daily by providers.checkup |
| P1007 | Checkup on a phone | No sideways scroll; names wrap |

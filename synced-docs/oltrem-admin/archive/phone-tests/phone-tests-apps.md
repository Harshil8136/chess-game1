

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

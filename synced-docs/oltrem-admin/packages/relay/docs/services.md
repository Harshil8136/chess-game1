---
title: "@oltrem/relay: the services, its secrets, the seal key, setting it up"
status: living
owner: vendor
last_verified: 2026-12-01
sources: [packages/relay/src/index.ts, providers.ts, wrangler.jsonc, scripts]
---

# @oltrem/relay: the services, its secrets, the seal key, setting it up

> Part of [the @oltrem/relay README](../README.md).

## The services

Each is one data entry in `src/providers.ts`: sign-in page, token endpoint, smallest scopes, its
secrets' names, PKCE where offered, what the answer must hold, and the fields that go back, each
with the start it must have.

| Service | Scope and client | What goes back to the portal |
|---|---|---|
| Slack | `incoming-webhook` | The picked channel's webhook address, its name, the workspace's name (the token dropped) |
| Discord | `webhook.incoming` | The picked channel's webhook address (no bot joins) |
| Google | `openid email …/auth/drive.file`, online, PKCE | Only the new sheet's address (the relay creates it with the token, used once) and `who` |
| Supabase | None sent (the app has Projects and Secrets read), PKCE, id and secret as HTTP Basic | The project's address, name and `sb_secret_…` key, the Management API token (an hour), refresh token and lifetime; with several projects and none picked, the list (ref, name), no token |
| Airtable | `data.records:read schema.bases:read`, PKCE, id alone | Access token (an hour), refresh token (60 days, replaced on use), lifetime, the integration's id; self-renewing |
| PostHog | `project:read query:read session_recording:read` (the last, for the player, is optional: declining it never stops the sign-in), PKCE, client id `https://<relay>/client/posthog` | Tokens, lifetime, what was allowed (`scoped_teams` as `teams`, `scoped_organizations` as `orgs`), the issuing region (`posthog_region` as `region`) and the client id; self-renewing |
| Google Analytics | `…/auth/analytics.readonly`, offline, consent each time, PKCE, the Google app | Tokens, lifetime, `who`; renewed through `/renew/google-analytics` |
| Google Search Console | `…/auth/webmasters.readonly`, as Google Analytics | As above, through `/renew/google-search-console` |
| Google Calendar | `…/auth/calendar.app.created …/auth/calendar.freebusy`, as Google Analytics | As above, through `/renew/google-calendar` |
| Gmail | `openid email …/auth/gmail.send` (no assessment), as Google Analytics | As above, through `/renew/gmail` |
| Google Contacts | `openid email …/auth/contacts.readonly`, online | Token, lifetime, `who` |
| Google Drive | `openid email …/auth/drive.file`, online | Token, lifetime, `who` |
| Cloudflare | `offline_access user:read account:read account-analytics.read account-settings.read analytics.read zone.read`, PKCE, `resource=https://mcp.cloudflare.com/mcp`, client id `https://<relay>/client/cloudflare`, its MCP server (no app registered, nothing made public) | Access token, refresh token, lifetime and the client id; the portal asks through the MCP server and renews itself |
| Resend | `full_access` (the portal adds the domain and registers delivery reports, not only sends), PKCE, client id `https://<relay>/client/resend` | Access token (15 minutes), refresh token (replaced on use), lifetime and the client id; self-renewing |

A new service is one entry with its secrets (token registry rows), or none with a client document.

**The portal is named first** where the access sends or changes something (`may` in the entry):
`/start/<id>` shows a page (`src/ask.ts`) with the portal's address, what it will be able to do,
Continue and Cancel. Continue leaves a cookie for that trip, and `/back/<id>` exchanges no code
without it. The others go straight on.

On the way back, only `error=access_denied` is the person saying no (`e=refused`, "You
cancelled"). Any other `error`, or no code, is the service refusing the request: `e=failed`, and the
relay logs the error and up to 200 characters of `error_description`, never the code or the state.

| Flag or case | What it does |
|---|---|
| `cimd` (PostHog, Resend, Cloudflare) | A Client ID Metadata Document at `https://<relay>/client/<id>`: the id, the name "Oltrem", the one way back `https://<relay>/back/<id>`, `token_endpoint_auth_method: none`, the scopes under `com.posthog`, kept an hour; nothing set up at PostHog |
| `relayRenews` (Supabase, the Google apps) | `POST /renew/<id>` with a form `refresh_token`: exchanged with the app's id and secret, answered `{token, refresh, expires}`, nothing kept. Only `invalid_grant` is `400 {error: 'refused'}` (the sign-in ended), no secrets 503, else 502; a GET or another service is refused. Reading stops at 12 KB, as at `/oidc/token` |
| `keepsRefresh` (Google Analytics) | Google answers a renewal without a refresh token, so the one given is handed back; for Supabase, which spends it, that is a failure |
| No `clientSecret` (Airtable) | The code exchanged with the id and PKCE verifier, no Basic header; the verifier made from the seal key, so it is kept nowhere |
| The sheet (Google) | The portal seals the link's address and title to the relay's key in the state; the relay writes only `=IMPORTDATA("<portal>/hooks/connect/sheet/<32 letters>.csv")` into the new sheet and seals back only its `https://docs.google.com/` address. A state without it is refused before sign-in: no Google token reaches a portal |
| The project (Supabase) | Lists the account's projects (`GET /v1/projects`); reads a sealed `{project}` only when it is one of them, else the only one, else sends the list; the key is the first `secret` from `GET /v1/projects/<ref>/api-keys?reveal=true`; none sends address and name alone. Three calls |

Who renews is unchecked: a refresh token issued to the Vendor's app renews here for anyone
holding it. Portals keep theirs sealed; a signature per portal would close the rest (not built).

## Its secrets

Fifteen Worker secrets (three past the cap, approved), required in `wrangler.jsonc`, by name (token registry rows):

| Secret | Holds |
|---|---|
| `RELAY_PORTALS` | The portal addresses it may return to, spaces or commas between; past 4.8 KB also `RELAY_PORTALS_2`, `_3` |
| `RELAY_SEAL_KEY` | Its own key pair, from `scripts/seal-key.mjs` |
| `RELAY_SIGNIN_KEY` | The P-256 key that signs Sign in with Google's id_tokens (made in Cloudflare's API) |
| `RELAY_SIGNIN_KEY_2` | Its spare, made by the fleet and published beside it; the older one signs. To replace a key, delete its secret: the other signs at once, the next fleet run makes a new spare |
| `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `SUPABASE_CLIENT_ID`, `SUPABASE_CLIENT_SECRET`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | Each app's |
| `AIRTABLE_CLIENT_ID` | The integration's public id (it has no secret) |

A service with empty secrets, no seal key, or one this relay does not know (a newer portal)
answers "not set up" to a listed portal, which offers the other way; otherwise "No such service."
and no redirect.

`/ready` names the apps it can sign in to (a portal offers only those) and its list pieces (the fleet splits only then).

## Sign in with Google or GitHub for portal staff

`src/oidc.ts`: an OpenID Connect provider for each portal's Access door, its team listed by the fleet
in `RELAY_PORTALS`; Google redirects to `/oidc/back`, GitHub (an OAuth app) to `/oidc/github/back`
(oltrem-docs records/2026-12-10-google-sign-in-bridge.md).
A trip finishes only in the browser that started it: `/oidc/authorize` sets a 15 minute `__Host-trip-`
cookie (one a trip, so tabs do not clash) and `/back` without it shows the start-again page.
Each answer for a listed team (signed in, with the GitHub account's number; refused at the provider,
by its claims, or at the token door) is POSTed after the answer to `https://<host>/hooks/iam/relay-note` for
`note:<team>:<host>`, signed `x-oltrem-note` = HMAC-SHA256 of `NOTE_PREFIX` + body under the team's
SHA-256 (sign-in logging); at the code step at most one a minute a team; a failed note never stops
the sign-in.

## The seal key

Every answer is sealed with the relay's key, whose public half is at `https://<relay>/key`; the
portal reads it each time and opens only what it sealed. A trip's state travels in addresses others
can see, so without it anyone could seal an answer of their own. The first deploy makes it; to
replace it, straight into the secret:

```sh
node packages/relay/scripts/seal-key.mjs | pnpm --filter @oltrem/relay exec wrangler secret put RELAY_SEAL_KEY
```

A trip under way then fails; the person presses again.

## Setting it up (once, by the Vendor)

`<relay>` is the relay's custom domain (`oltrem fleet` moves portals to it), else its workers.dev address.

1. **Deploy it** to the Vendor's Cloudflare account: `pnpm --filter @oltrem/relay run deploy`
   (`scripts/deploy.mjs`). wrangler refuses `secret put` before the Worker exists, so the first
   deploy asks for every secret not set yet: the portals' addresses, then each app's client ID and
   secret (typed unseen; Enter skips a service, which then answers "not set up"). It makes the
   seal key, hands them all to wrangler in a file deleted straight after, and deploys. Later
   deploys are the fleet's (docs/reference/fleet.md, step 8); a skipped secret is set with
   `pnpm --filter @oltrem/relay exec wrangler secret put <NAME>` or in the dashboard.
2. **Slack.** At api.slack.com/apps press Create New App, From scratch, name it, pick any
   workspace. In OAuth & Permissions add the redirect URL `https://<relay>/back/slack` and the bot
   scope `incoming-webhook`. Under Manage Distribution, activate public distribution. Copy the
   Client ID and Secret from Basic Information.
3. **Discord.** At discord.com/developers/applications press New Application. Under OAuth2 add the
   redirect `https://<relay>/back/discord` and copy the Client ID and Client Secret.
4. **Google.** In console.cloud.google.com make a project, enable the Google Sheets API. Under
   Google Auth Platform: Branding, Audience External and Publish app,
   Data access with `openid`, `email` and `.../auth/drive.file` (non-sensitive), then Clients,
   Create client, Web application, redirect URI `https://<relay>/back/google`. Copy its Client ID
   and secret. For each other Google service, in the same project enable its API, add its scope
   under Data access and its redirect URI `https://<relay>/back/<service>` to the same client.
   Analytics: the Data and Admin APIs, `.../auth/analytics.readonly`. Search Console: its API,
   `.../auth/webmasters.readonly`. Calendar: its API and two scopes. Gmail and Contacts: the Gmail
   and People APIs, `.../auth/gmail.send`, `.../auth/contacts.readonly`, `/back/gmail` and
   `/back/google-contacts`. Drive: its API, `/back/google-drive`. Staff sign-in: `/oidc/back`.
5. **Supabase.** In supabase.com/dashboard open the organization's settings, OAuth Apps, Add
   application: a name, the redirect URL `https://<relay>/back/supabase`, and under permissions
   Projects and Secrets Read, and Database, Edge Functions, Analytics, Auth and Organizations Read
   where listed; never Write. Copy its Client ID and secret.
6. **Airtable.** At airtable.com/create/oauth press Register new OAuth integration: a name, the
   redirect URL `https://<relay>/back/airtable`, and under Scopes only `data.records:read` and
   `schema.bases:read`. Never make a client secret: it would stop every
   portal's renewals, which use the id alone. Copy its Client ID into `AIRTABLE_CLIENT_ID`.
7. **PostHog and Resend.** Nothing to do.
8. **Each portal.** The fleet does it (fleet.md, step 8). A portal outside the fleet: add its address to
   `RELAY_PORTALS`, and as the Vendor set Settings, System, "Sign-in service for Slack, Discord,
   Google, Supabase, Airtable and PostHog" to `https://<relay>`; the one-step buttons then show.

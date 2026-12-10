---
title: "Sign in with Google for portal staff, through the relay"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [this commit]
---

# Sign in with Google for portal staff, through the relay

**Changed.** Every portal's Cloudflare Access door gets a third login, "Google", beside the
emailed code and Cloudflare. It points at the Vendor's relay, which now acts as a small OpenID
Connect provider in front of Google (`packages/relay/src/oidc.ts`). The fleet sets it all up
on each portal at the daily release: the login in the client's Access, a fresh secret per team,
and the team listed in the relay's `RELAY_PORTALS` as `oidc:<team>:<sha256>`. A new relay secret,
`RELAY_SIGNIN_KEY` (P-256), signs the id_tokens. It was generated inside Cloudflare's API and
written straight to the secret, so its value was never shown.
**Why.** The owner picked "relay bridges Google sign-in" (9 Dec). Google's own login in Access
would need each client team's callback in his Google app, one by hand per client. Through the
relay, Google sees one redirect address (`/oidc/back`) for every client.

| | Before | After |
|---|---|---|
| Staff sign-in | emailed code, or Cloudflare for account members | the same, plus Google (Gmail or Workspace) |
| Google redirects in his app | one per Continue-with service | one more, `/oidc/back`, for every client |
| Relay state | none | still none: the trip and the code are sealed, the code lives a minute |
| New portal | two logins | Google from the next fleet run |

```mermaid
sequenceDiagram
  participant A as Client's Access
  participant R as Relay
  participant G as Google
  A->>R: /oidc/authorize (team listed, PKCE S256)
  R->>G: sign-in, relay's own redirect and PKCE, trip sealed in state
  G->>R: /oidc/back with Google's code
  R->>G: code exchange; verified email only
  R->>A: team's callback with a sealed code (1 minute)
  A->>R: /oidc/token (team secret, PKCE verifier)
  R->>A: id_token, ES256, checked against /oidc/jwks
```

**Safety.** Nothing is sent anywhere until the team is listed and the callback is exactly its own.
The code is bound to the team, its callback and its PKCE challenge, so only that team's Access can
redeem it. The secret is compared by its SHA-256. Only a Gmail address, or one in the account's own
Workspace domain (`hd`), passes: another address on a Google account was verified once, not owned
today. The fleet reads each team from the account's own Zero Trust organization, never from the
portal's database, and a team claimed twice is told for neither. The portal still decides who is
a member: Access only proves the email. `RELAY_SIGNIN_KEY` can vouch for any email at every
portal, so it is a fleet-wide trust root, like the Vendor's Cloudflare sign-in.

**Checked.** See the commit message for `pnpm verify`. The relay tests cover the full trip,
signature checked against the JWKS, refusals (unknown team, another callback, no PKCE, wrong
secret, verifier or team, an expired code, a trip state used as a code, Google refusing, an
unverified email, another app's token). The fleet and door tests cover the exact Access config,
reuse, rotation and the `RELAY_PORTALS` entries. Not checked: a real sign-in against Cloudflare
Access and Google. That waits for the owner's Google step (the `/oidc/back` redirect).

**Later the same day.** Access's state runs past 512 characters (now 4096). A portal with no address
of its own was not listed; every portal counts now. GitHub joined (Apple dropped as paid): an OAuth
app at `/oidc/github/...`, its primary verified email (never `noreply`), a code redeemed only at its
own provider's door; the fleet adds it once the relay has `GITHUB_CLIENT_ID` and `_SECRET`.

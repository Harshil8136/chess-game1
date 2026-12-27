---
title: "@oltrem/customers: using it, signing in, sign-in services, who may do what, the pages"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/customers/src/door.ts, customers.ts, services.ts, module.ts, pages.tsx]
---

# @oltrem/customers: using it, signing in, sign-in services, who may do what, the pages

> Part of [the @oltrem/customers README](../README.md).

## Using it

`templates/client/src/index.ts` wires it: `createCustomers`, with email and the KEK, on
IAM and the audit log returns the `store`, `services`, module and `door` (`/account`): four
tables, nothing to bind or set. A module with `customer` adds a section there.

## The door and Cloudflare Access

Staff come through Access; customers do not (it counts 50 people). A self-hosted application on the
path `account` with a Bypass policy lets them past, as for `/hooks` (`oltrem deploy` prints it);
until then they meet the Access sign-in. The door answers before any Access identity is read:

- the door reads only its own cookie, and every other path needs Access: neither sign-in opens the
  other's pages;
- its forms need the portal's own `Origin` or `Sec-Fetch-Site: same-origin`; answers are
  `no-store`;
- with a bot check connected, no pass is no write;
- a form body is read to 4 KB; a badly encoded path leads back to the account.

## Signing in

```mermaid
sequenceDiagram
  participant C as Customer's browser
  participant D as Door at /account
  participant DB as D1
  participant E as Email
  C->>D: POST /account/sign-in (address)
  D->>DB: count this hour's requests; a customer who is on?
  D->>DB: store the code's hash, ten minutes
  D->>E: the code, only to a customer's address
  D-->>C: 303 to /account/code (the same for any address)
  C->>D: POST /account/code (8 digits)
  D->>DB: right, unused, in time? mark used; a new sign-in
  D-->>C: 303 to /account with the sign-in cookie
```

| Rule (`LIMITS`) | Why |
|---|---|
| The same answer for any address | Nobody learns who is a customer |
| Only addresses staff added, and on, get a code | The company decides its customers |
| Eight digits drawn evenly, kept as the SHA-256 of its row id and itself | A database copy shows no code |
| `codeMinutes` (10), once; a right one ends all; tried only in the browser that asked, each try counted before it is compared; `tries` (5) wrong end it (`customers.code-burned`); `wrongANetwork` (20) an hour | No guessing |
| `perAddress` (6) codes an hour, 4 by one network; `perNetwork` (30) an hour by the network's hash (IPv6 by /64); `perMinute` (10) rows for no-code requests, in memory | No flooded mailbox, no sweeping. A stranger on two networks can use up an address's six codes, so no new one is sent to it for up to an hour; a code already sent still works, and a signed-in browser stays in |
| 32 bytes in `__Host-oltrem_customer` (`Secure`, `HttpOnly`, `SameSite=Lax`, `sessionDays` 30, 7 unused), kept as its SHA-256, marked used at most hourly; signing in again in a browser ends the sign-in it had | No script reads it, a copy opens nothing |
| Ends after 30 days, on sign out, sign out of other devices, switched off, or staff ending sign-ins | A lost phone is closed from either side |

Each sign-in is audited `customers.sign-in` by `customers.door`.

## Sign-in services

A company whose customers have an account elsewhere (its app on Auth0 or Supabase, Google
Workspace, Okta, Keycloak) can offer "Continue with" it beside the code, which always stays.
`customers.services` connects one on `/customers/sign-in` with the issuer, a client id and secret;
the service's application gets the return address `https://<portal>/account/return`.

```mermaid
sequenceDiagram
  participant C as Customer's browser
  participant D as Door at /account
  participant S as Sign-in service
  C->>D: GET /account/with/<service>
  D-->>C: 303 to the service with state, nonce, PKCE challenge (kept in a cookie)
  C->>S: signs in
  S-->>C: 303 to /account/return with a code and the state
  C->>D: GET /account/return
  D->>S: code, verifier, client id and secret (server to server)
  S-->>D: an ID token
  D->>D: issuer, client, nonce, time, verified address; a customer who is on?
  D-->>C: 303 to /account with the sign-in cookie
```

| Rule (`SERVICE_LIMITS`) | Why |
|---|---|
| Connecting reads `<issuer>/.well-known/openid-configuration` (kept `discoveryMinutes`, 60): the issuer typed, HTTPS only | A typo or look-alike is refused |
| The secret is sealed under the KEK with its own data key, bound to its row, never shown again | A database copy shows no secret |
| `state`, `nonce` and PKCE `S256` in `__Host-oltrem_customer_with` for `returnMinutes` (10) | No finishing another browser's sign-in, replay or stolen code |
| The ID token is signed RS256 or ES256 by a key at the service's `jwks_uri` (kept up to an hour); issuer, audience (and `azp`), nonce and times (`skewSeconds`, 60) checked | It answers this sign-in only |
| A return that names its sender (`iss`, RFC 9207) must name this issuer; a service that says it names itself must do so | One service's answer is not taken for another's |
| `email_verified` and an added customer who is on | A service proves an address; the company decides |
| The same sign-in as the code's, marked with the service | Ending, switching off and signing out work alike |
| Each call gives up after `callSeconds` (10) | A hanging service fails with a reason |

Any OpenID provider that publishes its details and sends `email_verified` fits: Auth0, Okta,
Keycloak, Google, and Supabase's OAuth 2.1 server (issuer `/auth/v1`, asymmetric signing keys).
Microsoft Entra ID sends no `email_verified`, so its sign-ins are refused. At most `count` (10)
services; one switched off leaves the door, its sign-ins stay.

## Who may do what

Bit plane `26`, across the company. A customer holds none: the door is all they reach.

| Capability | Lets them |
|---|---|
| `customers.view` | See and search customers and their sign-ins; see the services, never secrets |
| `customers.manage` | Add, change name and note, switch off and on, end sign-ins, email the link |
| `customers.import.edit` | Import from a spreadsheet |
| `customers.services` (admin, fresh sign-in) | Connect, switch and remove sign-in services |

## The pages

| Path | Shows |
|---|---|
| `/customers` | Where customers sign in, counts ("200+"), a search, the list by name with state, address, last sign-in if any (**In Contacts**: the customer's page), **Next 200**; for managers **Add a customer** (address, name, a staff-only note, "Email them the link", ticked; an existing address links to that customer) and **Import from a spreadsheet** (`customers.import.edit`) (a CSV with Email and Name, Note optional; added and skipped counted, nobody emailed) |
| `/customers/sign-in` | The emailed code always; services with state, issuer, last use; **Connect a service** (button name, issuer, id, secret), **Stop offering** or **Offer again**, **Remove** (confirmed); the return address |
| `/customers/:id` | State, address, who added them, last sign-in; **Make a quote for them** and **Make an invoice** (for whoever makes them, while on, address filled); for managers Email the link, Change, End their sign-ins (n), Switch on or off (confirmed); the note; the newest five quotes and invoices (through those modules' APIs); sign-ins newest first. After an add or link, a notice that the email is queued, or a link to Email settings when no service took it |
| `/account/sign-in` | Address and **Send me a code**, and **Continue with** each service that is on |
| `/account/code` | Eight boxes (one field), sent when full; a wrong code says the tries left; a link for a new one |
| `/account` | Name, address, Sign out; a section per module (the newest 20 with state, date and replies; "Nothing yet"; an unreadable section said, the rest shown); an item's first button posts at once, others (Decline) ask "Are you sure? Your answer is final." first, without a script; devices (this one marked) and **Sign out on the other devices** |
| `/account/open/<module>/<id>` | One item (a file to download); the module checks it is theirs, else back with "That is no longer open to you" |
| `/account/act/<module>/<id>/<action>` | A button posted by the customer; the module checks again, then "Thank you: we have your answer", or "That is no longer open to you"; a module that failed, "That did not work just now"; `{ go }` sends them on to an `https://` page outside, as an invoice's card payment, which comes back to `?done=paying` |

The door's pages use the portal's look without the staff sidebar; the mark leads to `/account`.

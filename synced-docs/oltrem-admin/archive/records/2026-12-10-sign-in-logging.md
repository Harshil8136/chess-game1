---
title: "Sign-in logging: every refusal, how each sign-in came, and Access's own log"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [this commit]
---

# Sign-in logging: every refusal, how each sign-in came, and Access's own log

**Changed.** The owner asked to see who signs in to every portal, allowed and refused, how,
when and from where (10 Dec). The plan he approved, all phases:

1. **The door.** A refused sign-in is now recorded for every reason, not only "no account":
   deactivated, blocked, and a sign-in that was ended and came back. Each sign-in row, allowed or
   refused, keeps how the person signed in (`idp`: emailed code, Google or GitHub through the
   relay, Cloudflare), the network address, the network's number and name. The Audit log has a
   **Sign-ins** filter.
2. **Access's own log.** Cloudflare Access keeps every login for 24 hours on the free plan,
   including people who proved who they are and never reached the portal. The fleet gives each
   portal's own key Access: Audit Logs Read and writes where to look; the hourly `iam.access-sign-in`
   job copies the logins the door did not record, with what the address's account is here.
3. **The relay's notes.** The connect relay tells the team's portal of each Google or GitHub
   sign-in, refused ones too (cancelled, an address not verified or not owned, a wrong secret), in a note
   signed with HMAC under the hash both hold; the fleet lists `note:<team>:<host>`.
4. **Alerts.** "Unusual sign-ins" (off by default) now fails within the hour on a deactivated or
   blocked account trying again, or one address refused for 5 accounts; a wrong relay secret warns.
5. **12 months.** The archive job takes sign-in rows out of the bucket's files after 365 days.

| | Before | After |
|---|---|---|
| Refusals kept | no account only | no account, deactivated, blocked, sign-in ended |
| How they signed in | not kept | `idp` on each row |
| Address and network | country only | address, network number and name |
| Logins that never reached the portal | lost after 24 hours at Cloudflare | `iam.access-sign-in` rows |
| Portal key's rights | D1, Analytics, Zone WAF | the same, plus Access: Audit Logs Read |

```mermaid
flowchart LR
  P[Person] --> A[Cloudflare Access]
  A -->|proved| D[Portal door]
  D -->|signed in or refused, with reason, idp, network| L[(Audit log)]
  A -.24 h log.-> J[iam.access-log, hourly]
  J -->|not seen by the door, folded, at most 200| L
```

**Safety and cost.** The copy reads one page of 1,000 logins an hour with the portal's own key
(500 entries, 10 s timeout); logins under 10 minutes old wait, so the door's own row lands first.
Rows fold by address, network address, login and answer, with `times`. A flood writes 50 rows and
one more counting the rest. Relay notes fold too, and the open code step sends one a minute. Refusals at the door still fold to one row an address an
hour (20 an hour at most). No new table, binding, secret or migration. The tick's day of runs
goes from 381 to 406 (the pin in the template's worker test).

**Checked.** See the commit message for `pnpm verify`. Tests cover each refusal reason and its
facts, the Sign-ins filter and the opened row's words, the reader (logouts and other apps left
out, plain words only, a full page, Cloudflare's 403), the copy (door rows skipped, account words,
fold, wait, cursor, flood) and the fleet (right added, kept, made by hand, workers.dev address).
Not checked: a real hour of a portal's Access log after the release.

**Left.** The edge view (Cloudflare's blocks at the portal's zone): API traffic, not sign-ins, and
one more key right, so not built. A sign-in through Access's own page that Access refuses before
the portal is not seen by the door; the hourly copy keeps it.

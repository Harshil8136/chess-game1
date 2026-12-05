---
title: "The fleet moves a portal's master key nobody holds to a new key in Secrets Store"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [packages/cli/src/kek-store.ts, packages/cli/src/fleet.ts, modules/providers/src/registry.ts]
---

# The fleet moves a portal's master key nobody holds to a new key in Secrets Store

**Changed.** A portal still on the `KEK` Worker secret moves to a new key in the account's Secrets
Store on the next fleet run, with nobody holding the old key (the owner's pick, 2026-12-05, for a
portal whose keys file was lost). The run makes the key, stores it with its id in the secret's
comment and releases the portal bound to it. The Worker then holds the new key first and the old
secret beside it (`masterKey`), so everything sealed opens; the providers module's hourly
checkup first wraps every company's data key again by the new key (`rewrapDue`, audited as
`providers.rewrap`), and reads nothing with one key. A later run removes the old secret only when no wrapped data
key in the database (`KEK_IDS_SQL`, now all six places) names another key.

**Why.** Cloudflare never shows a Worker secret back, so the deploy's move needs the key in hand;
without it, the only way into Secrets Store is a new key, without losing a stored credential.

**Before → after.**

```mermaid
flowchart LR
  A[Keys file lost] --> B[Key stays a Worker secret for good]
```

```mermaid
flowchart LR
  A[Run: new key stored, released bound] --> B[Worker: new key seals, old opens]
  B --> C[Hourly: data keys wrapped by the new key] --> D{Run: any data key on the old?}
  D -- yes --> C
  D -- no --> E[Old KEK secret removed]
```

**Seen, not silent.** A store the Worker cannot read is reported (`master key: Secrets Store`), and
the rewrap uses an envelope made from the keys it just read.

**Safe by default.** Nothing is made when the ids cannot be read or name two keys already; nothing
is removed while the store's key is unbound, its id unrecorded or one data key names the old key.

**Checked.** `pnpm verify` green before the push; tests cover each step of `fleetKek`, the ids in compounds D1 takes (five terms at most), the release
past the day's wait, and `rewrapDue` with one key and two. Not checked: the live run on the portal.

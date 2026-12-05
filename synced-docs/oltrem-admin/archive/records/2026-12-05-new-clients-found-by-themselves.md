---
title: "New clients are found by the fleet: the account is checked, set up and given a portal"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [packages/cli/src/fleet-install.ts, packages/cli/src/fleet.ts, packages/cli/src/main.ts]
---

# New clients are found by the fleet: the account is checked, set up and given a portal

**Changed.** The fleet run gives a portal to every account its key reaches that has no portal and
runs no other Worker (the owner's pick, 2026-12-05: "every new account, minus a skip list"). The
portal is named after the account (`acme-portal`; a name another portal has gets a number,
`acme-2-portal`), and the Vendor is the one of the portals already there. An account that runs
other Workers (the Vendor's own, another client's systems) is only said in the log;
`account id | skip` in `OLTREM_FLEET_NEW` leaves any account alone, and a full line still names a
portal by hand. Before anything is made, the account is checked: R2 must be on (else the run says
"add a card" and installs nothing), and a Zero Trust organization is made when it has none.

**Why.** The owner wants onboarding to be: the client adds him as Super Administrator, and the
system does the rest, with relevant, unique names for every client's resources.

**Before → after.**

```mermaid
flowchart LR
  A[Client adds Vendor] --> B[Vendor writes a build variable line] --> C[Run installs]
```

```mermaid
flowchart LR
  A[Client adds Vendor and a card] --> B[Run finds the empty account] --> C{R2 on? Zero Trust?}
  C -- R2 off --> D[Says: add a card; nothing made]
  C -- ready, or Zero Trust made --> E[Installs the named portal]
```

**Checked.** `pnpm verify` green before the push; tests cover the names from account names, the
numbered name, R2 off, Zero Trust found or made (with Cloudflare's own name when taken), an account
with other Workers, a skipped account, no Vendor to sign in and Workers that cannot be listed. Not
checked: a live run on a new client's account (the next push shows it).

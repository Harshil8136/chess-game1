---
title: "Client portals: every client in one place"
status: record
owner: vendor
last_verified: 2026-12-22
sources: [packages/cli/src/fleet-view.ts, modules/github/src/clients.ts, packages/screens/src/client-portals.tsx, the owner's pick of 2026-12-22]
---

# Client portals: every client in one place

**Changed.** The Vendor's test portal has a page, Client portals (`/portals`): one line a client, the
worst first, with why it needs a look, version, last release, last backup, email, fullest limit and
30 days; a line opens to its failing checks and every limit. It emails the Vendor when a portal does
not answer, a client's email stops sending or an update fails.

**Why.** The owner's pick; it replaces "no fleet view" of 1 November. A client's broken email was
only seen by opening that client's own Status.

**Before → after.** A failure was in the build log and in each portal → one page and one alert each.

```mermaid
flowchart LR
  F[Fleet run, every 6 hours] -- one read-only query --> C[(Each client's database)]
  F -- counts and states --> T[(Test portal, oltrem_meta)]
  J[github.clients, every 15 minutes] -- healthz --> P[Client portals]
  J --> T
  T --> V[Client portals page, Vendor only]
  J -- once a problem --> A[Alerts, email]
```

**Limits.** No migration, credential or Cloudflare resource is new. No answer is known within about
30 minutes; email and updates as of the last run, so up to 6 hours. Sooner would need a key each
client's portal accepts. A client's customers, addresses and records never leave its
portal; its own name, the names of its checks, counts and dates do. The shared limit bar also sat 4 px off its track in Chrome; fixed.

**Checked.** The query on the owner's own portal, read only: 332 rows read, 3.4 ms. New tests: 9 for the
run, 17 for the job and alerts, 6 for the page. Pictures at 390, 820 and 1440 px, light and dark.
Not proven: a real run over every client, and the email of a real failure. Phone tests P3670-P3672.

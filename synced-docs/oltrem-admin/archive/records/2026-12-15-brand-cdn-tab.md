---
title: "Branding gets a CDN tab: deploys, logo upload, the CDN's keys"
status: record
owner: vendor
last_verified: 2026-12-15
sources: [this commit]
---

# Branding gets a CDN tab: deploys, logo upload, the CDN's keys

**Changed.** The Branding area has a fifth tab, CDN (`/branding/cdn`, `brand.kit.manage`). It
shows the newest commits of the CDN's repository and which one is live (Live, Waiting to go live,
Up to date). Upload sends a logo concept's files from the phone: the page's own script
(`/ui/brand-upload.js`, 3 KiB, loaded by that page alone, so app.js does not grow) reads them,
sends them in parts of at most 40 files under the 1 MB API cap to `POST /api/settings/brand/files`
(the CDN checks every file and keeps nothing when one is wrong), then
`POST /api/settings/brand/commit` makes one commit, which deploys itself. For `brand.key.manage`
(Vendor floor, fresh sign-in): the CDN's GitHub key, tested by the CDN and kept only there, and
Rotate, which makes a new signing key at the CDN and in this portal in one step (the old one works
one hour more). Audited `brand.upload`, `brand.github`, `brand.rotate`.
**Why.** The owner's ask of 2026-12-15: a module in his own portal to manage the CDN, and his
"go" on the plan (upload from the phone, deploy status, rotate in one press).

```mermaid
flowchart LR
  A[Before: new logos by hand in the CDN repository] --> B[No view of what is live]
  C[After: CDN tab, Upload] --> D[CDN checks, commits; the push deploys; tab shows Live]
```

**Checked.** Route tests with a stub CDN (signing, refusals, audits, rotation signs the next call
with the new key), page and form tests, route inventory, `pnpm verify`.
**Later the same night.** The tab shows the CDN Worker's use today (requests against the free
100,000, errors, CPU per request) through core-health `readWorkerUsage` and the portal's own
analytics key; History lists logo uploads (`brand.upload`). Cache share needs a zone key the portal
does not hold, so it is not shown.

---

title: "Staff Managed Storage"
status: active
audience: [non-technical, ai, technical, operator]
last_verified: 2026-12-04
verified_against: [code, infra]
owner: harshil
related_code:
- src/pages/dashboard/storage/
- src/components/admin/storage/
- src/pages/api/storage/
- src/pages/api/storage/request/
- src/pages/api/storage/requests/
- src/lib/storage/
- src/lib/dal/StorageFileRepository.ts
- src/lib/dal/StorageFileRequestRepository.ts
- src/lib/dal/PortalSettingsRepository.ts
- src/workers/scheduled-asset-cleanup.ts
related_docs:
- ../architecture/ARCHITECTURE.md
- ../architecture/plac-and-audit.md
- USER-MANAGEMENT.md
- ../operations/OPERATIONS.md
- ../security/SECURITY.md
- ../runbooks/public-share-links-domain-isolation.md
- ../reference/coding-standards.md
- ../records/reviews/2026-08-06-data-infrastructure-audit-and-reuse-policy.md
- SEARCH-CONSOLE-SYNC.md
- CRON-CONTROL.md
tags: [feature, storage, r2, presigned-urls, plac, rbac, sharing, file-requests, business-value, market-comparison]

---

# Staff Managed Storage

> **TL;DR (non-technical):** A private file drive at `/dashboard/storage`, built into the admin portal, where staff keep documents, medical records, contracts, and media that don't belong on the public website. Everyone gets their own storage allowance sized to their role. Files stay private by default; a staff member can generate a time-limited, optionally passcode-protected link to share one file with an outside party (a vet clinic, a vendor) and can email that link directly from the app. The reverse direction also exists: a staff member can send a locked upload link asking an outside party to submit files *into* the drive (see [File Request Links](#6a-file-request-links-inbound)). Nothing here costs anything extra — it runs entirely on Cloudflare's free tier.

> **Status:** Production Active (shipped 2026-08-05; File Request Links sub-feature added 2026-08-09)
> **Surface:** `/dashboard/storage` (drive — includes both outbound share links and inbound file requests), `/dashboard/storage/inspect` (cross-user view), `/dashboard/storage/config` (defaults & overrides)
> **Role floor:** Staff or higher can use their own drive; higher tiers unlock cross-user and admin capability — see [Roles & Quotas](#3-roles--quotas) below.
> **Re-verified 2026-09-19** against the **live `storage_config` row**, not just code and migrations — see §13. The 2026-09-14 pass checked the code and missed that production's reconciliation policy, allow-list and global pool cap all differ from the shipped defaults this document described.

---

## 1. What This Is, In Plain Language

Before this existed, staff had no sanctioned place to keep working documents — waivers, vaccination records, grooming photo sets, internal SOPs, vendor invoices — other than email attachments or personal devices. That's a compliance and security risk with no audit trail.

Staff Managed Storage gives every staff member a private drive inside the admin portal they already use. Upload a file, it's yours — nobody else can see it unless you explicitly share it or a manager/admin uses their cross-user inspection right to look. Storage space is capped per role so nobody can accidentally fill the account's free-tier allowance; an owner or admin can raise an individual's limit with a documented reason if they have a real need for more.

When a file needs to leave the building — a vet needs a pet's records, a vendor needs a signed contract — a staff member with the right permission generates a link. That link works without the recipient ever logging into the portal, expires automatically, can require a passcode, and can be emailed directly from the same screen. Every time someone uses that link, it's logged, so staff can see whether the vet actually opened the file yet.

## 2. How It Works, Step By Step

1. A staff member opens `/dashboard/storage` and drags a file in (or clicks to browse).
2. The system checks the file's extension against an allowed list and confirms the staff member still has room in their storage allowance.
3. The file is normally uploaded **directly from the browser to Cloudflare's storage** via a presigned URL — it does not pass through the admin portal's own servers. If that direct path fails (a CORS or network problem), the browser falls back to `POST /api/storage/upload`, which streams the file through the Worker instead. This matters for large files: video and big PDFs can be uploaded without hitting server-side size limits that would otherwise apply.
4. Once the upload lands, the system double-checks that the file's actual content matches what was claimed (so a renamed `.exe` pretending to be a `.pdf` gets rejected, not silently accepted), then records it in the drive.
5. The file now shows up in the staff member's "My Files" list with its size, and their quota gauge updates.
6. To share externally: open the file's share panel, pick how long the link should stay valid, optionally set a passcode, and either copy the link or type in an email address to have it sent automatically.
7. Once a week, a background job quietly checks that everything the drive thinks exists in storage actually does (and vice versa), and reports anything unusual to an admin — see [Weekly Reconciliation](#7-weekly-reconciliation).

## 3. Roles & Quotas

Every staff member gets a default storage allowance based on their role. These are the shipped defaults (an Admin or higher can change them portal-wide from the Configuration screen, or grant one specific person more room):

| Role | Storage allowance | File count | Can share files externally? | Max link lifetime |
|---|---|---|---|---|
| **Staff** | 1 GB | 500 files | No | — |
| **Manager** | 5 GB | 2,000 files | Yes | 24 hours |
| **Admin** | 25 GB | 5,000 files | Yes | 7 days |
| **Owner** | Unlimited | Unlimited | Yes | 30 days |
| **Vendor Support** (platform engineers) | Unlimited | Unlimited | Yes | 30 days |
| **Viewer** (read-only tier) | 0 (no drive) | — | No | — |

These numbers, plus the list of file types allowed to be uploaded, live in one shared settings record that an Admin+ can edit from `/dashboard/storage/config` — nobody needs a code change to raise a limit or add a new allowed file type.

**Individual exceptions.** If one person genuinely needs more room, or needs to upload a file type that's normally blocked (say, a `.svg` for a print vendor), an Admin+ can grant that specific person an override from the same Configuration screen. Every override requires a written reason and records who granted it — visible to any other Admin+ reviewing the list.

## 4. Where Files Live & Why That's Safe

Files are stored in their own dedicated Cloudflare storage bucket, completely separate from the bucket that serves the public website's images. This is a deliberate security decision: the public-facing bucket is wired up to a public web address so marketing images load fast for website visitors — but that same wiring means *anything* placed in that bucket becomes reachable by anyone who guesses or finds its address, forever. Staff documents include payroll records and pet medical files, so they live in a bucket with **no public web address at all**. The only way in or out is through the admin portal's own access checks, or a deliberately time-limited share link.

## 5. Keeping Bad Files Out

Two independent checks run on every upload:

- **Is this file type allowed?** The portal keeps an allow-list of extensions. The **live list**, read from `storage_config` on 2026-09-19, is: `.pdf .png .jpg .jpeg .webp .docx .xlsx .csv .mp4 .mkv .mp3 .zip .md .js .ts .json`. *Corrected 2026-09-19: this said "documents, images, common video/audio, spreadsheets, zip archives" — the shipped seed in `src/lib/storage/config.ts`, which is those twelve. An admin has since added `.md`, `.js`, `.ts` and `.json`; allowing executable script sources into a staff drive is worth a deliberate review.* If Admin+ has granted a specific person an exception for something outside that list, that check runs too. If a file's extension isn't on either list, the upload is refused before anything is stored.
- **Does the file's content actually match what it claims to be?** A file's declared type (what the browser or the uploader says it is) can be spoofed — someone could rename a script to look like an image. The system reads the first few bytes of every uploaded file and checks them against the real, known byte signature for that file type (the same technique used for years for the website's image uploads, extended to documents, video and audio). A mismatch gets the upload rejected and the file deleted, not stored "just in case."
  **This check only binds formats that have a fixed signature.** `src/lib/storage/fileSignatures.ts` returns `true` for every text/code/markup format (`.csv .json .md .js .ts .svg .xml`…) because they have no magic bytes, and `true` for any extension it does not recognise. So for four of the sixteen live allowed extensions the only real controls are the allow-list itself, the size cap and the non-executable check. *Added 2026-09-19.*

## 6. External Sharing

This is the feature most likely to touch someone outside the company, so it's worth walking through in full.

**Creating a link.** From a file's share panel, pick a lifetime (options are capped by the sharer's role — see the table in [§3](#3-roles--quotas)) and, optionally, a passcode the recipient will need to type in before they can download. Generating a link — or regenerating one — always replaces any previous link for that file; a file has at most one active share link at a time, so there's never ambiguity about which link is "the real one."

**Sending it.** Instead of copying the link and pasting it into a separate email, the share panel has a "email the link" box: type in the recipient's address and the portal sends a short, branded email with a download button, directly from the hotel's own email sending service. If a link is already active, this **resends the same link** rather than generating a new one — so a staff member can nudge a vendor who missed the first email without invalidating a link the vendor may have already bookmarked.

**Revoking.** A link can be killed immediately, before its natural expiry, from the same panel — useful if it was sent to the wrong address or the sharing need has passed.

**Seeing who's used it.** The share panel shows how many times the link has been opened and when it was last accessed, so staff aren't left wondering whether the recipient has actually seen the file.

**Who can do this.** Sharing (create/recreate/resend/revoke) requires Manager or higher — Staff can use their own drive but cannot generate external links, matching the judgment that link creation is a slightly more sensitive action than simply storing a file. Manager and Admin get shorter maximum link lifetimes than Owner by default, on the theory that longer-lived links sitting in someone's inbox are a bigger risk the higher they go unreviewed. An Owner can also grant one specific person permission to create longer-lived links than their role would normally allow, the same way any other individual permission is granted in this portal — without changing that person's role.

**Resolved 2026-08-06.** The admin portal requires staff to authenticate via Cloudflare Zero Trust Access for administrative areas (`/dashboard/*`). Public vendor share links (`/api/storage/share/[token]`) and RFC 8058 unsubscribe links are made accessible to external recipients on the single primary domain `secure.madagascarhotelags.com` via a dedicated Cloudflare Access Path-Based Bypass Policy. See [`runbooks/public-share-links-domain-isolation.md`](../runbooks/public-share-links-domain-isolation.md) for full configuration details.

## 6a. File Request Links (Inbound)

> Added 2026-08-09. This is the mirror image of §6: instead of a staff member sending a file *out*, this lets a staff member ask someone *outside* the company to send a file *in* — a vendor's signed W-9, a client's vaccination record, a contractor's invoice — without ever creating that person a portal account.

**Creating a request.** A Manager or higher (PLAC `#request-create`) opens the "File Requests" panel on their drive and fills in: who it's for (name + email), a title/note explaining what's needed, how many files are allowed (default 1), a per-file size ceiling, which file extensions are accepted, an expiry, and optionally a passcode. The system generates a locked upload link and can email it directly, the same way a share link can.

**Listing requests.** The list marks every lapsed request expired in one statement (`StorageFileRequestRepository.markExpired`, 2026-11-13), where it used to read and update each one by itself; the nightly quota warning reads every person's override in one query (`listStorageUserOverrides`). Record (private).

**What the recipient sees.** The link opens an unauthenticated upload page — no CF Access login, no portal account. They see the title/note, drag in a file (or files, up to the allowed count), and submit. Every upload is checked against the request's own extension allowlist and size ceiling (not the requester's personal drive settings), and the file's actual bytes are verified against its claimed extension exactly like a normal upload (§5) — a mismatch is rejected and nothing is stored.

**Where received files land.** Confirmed uploads are written straight into the *requesting staff member's* drive, in the folder the request specified (`/Requests` by default), tagged internally as coming from that request. They count against the staff member's own quota, not a separate pool.

**Fulfillment & limits.** A request tracks how many files it has received against its cap; once the cap is hit it flips to `fulfilled` and the link stops accepting uploads. Requests also expire on a schedule the creator sets, and can be revoked early the same way a share link can.

**Who can see what.** A Manager+ sees and manages the requests *they* created. Admin or higher (PLAC `#request-manage`) can view and revoke every file request link created across the organization — the same oversight pattern as `#admin-inspect` for the drive itself.

**Security model.** Deliberately built on the exact same primitives as vendor share links (§6), not a parallel mechanism: the same HMAC-signed, self-expiring token format (`src/lib/storage/share-token.ts`), the same magic-byte content verification on confirm, the same `storage_share_access_logs` telemetry table, and the same Worker-level `isPublicApiRoute()` treatment. **Cloudflare Access bypass: resolved 2026-08-15.** The "Public Vendor Share Links" application carries both public hostnames — `/api/storage/share/*` and `/api/storage/request/*` — and an unauthenticated probe of each from outside the tenant returned the Worker's own `404`, not an Access redirect. See [`runbooks/public-share-links-domain-isolation.md`](../runbooks/public-share-links-domain-isolation.md). *Corrected 2026-09-19: this was flagged here as "unverified as of 2026-08-12".*

**What this added, infrastructure-wise (RULE #0.6/#0.8/#0.9 compliance):** zero new environment variables (reuses the existing `R2_ACCESS_KEY_ID`/`R2_SECRET_ACCESS_KEY`/`IP_HASH_SECRET` secrets already provisioned for §6's share links), and exactly **one** new D1 table (`storage_file_requests`, migration `0042`) — everything else (quota checks, extension allowlists, audit logging) reuses tables and repositories this feature already had. Two new PLAC rows (`#request-create`, `#request-manage`) were added to the existing `admin_pages` registry, not a new permission system.

## 7. Weekly Reconciliation

Every Sunday at 2 AM, alongside a cleanup job that already existed for the website's image library, a companion check runs over the staff storage bucket. It compares what's actually sitting in storage against what the drive's records say should be there, and looks for two kinds of drift:

- **A file exists in storage but the drive doesn't know about it** — usually because an upload started but was never confirmed (the browser closed, the connection dropped).
- **The drive has a record for a file that no longer actually exists in storage** — usually because someone deleted it directly through Cloudflare's own dashboard, bypassing the portal.

An Owner decides, from the Configuration screen, how the system should react when it finds either of these:

| Policy | What happens |
|---|---|
| **Log only** (the *shipped* default) | Nothing is deleted or changed. A report is generated for an Admin+ to review. |
| **Require review** | Same as log only today — the report is generated and flagged for manual attention; there is not yet a one-click "approve this cleanup" button, so acting on the report is still a manual step via the cross-user Inspect screen. |
| **Auto-delete** — **this is what production is set to** | The system cleans up both kinds of drift automatically, no human involved: orphaned objects are deleted from storage in batches, and dangling records are marked deleted. |

> ### ⚠️ Production runs Auto-delete, and this bucket has no backup
>
> *Verified against the live `storage_config` on 2026-09-19:
> `reconciliationPolicy: "auto_delete"`. Earlier versions of this table showed
> "Log only (default)" with no indication that the live setting differs — the
> document presented the safe policy while production ran the destructive one.*
>
> The consequence is worth stating plainly, because §4 does not: an object the
> weekly job deletes at the storage level **cannot be recovered**. There is no R2
> versioning, no bucket lock and no working backup for `madagascar-staff-storage`
> (see [`../runbooks/disaster-recovery.md`](../runbooks/disaster-recovery.md) and
> **S-2** in `../MAINTENANCE.md` (private)). The application-level Trash
> covers in-app deletes only; it does not cover this job. The category at risk is
> "uploaded to storage but never confirmed in the drive" — normally a dropped
> browser connection, but also anything the confirm step missed.

Whichever policy is active, **two** things happen regardless:

1. If a file's recorded size doesn't match its actual size in storage, that's
   corrected automatically every week. That correction only ever fixes a display
   number and never deletes a file.
2. **Share and file-request access telemetry older than 180 days is deleted**
   — an unconditional `DELETE FROM storage_share_access_logs`, independent of the
   policy, because the table is fed by public unauthenticated endpoints and a
   low-and-slow probing flood could otherwise grow it without bound.
   *Added 2026-09-19: this was never documented, and the previous wording ("never
   deletes anything") was wrong about the job as a whole. Note it also sits
   awkwardly beside the "retention is manual by policy" stance quoted in
   `migrations/0053_storage_notification_partial_indexes.sql`; that stance is
   about file rows and share tokens, not this telemetry table.*

The latest run's results — how many issues of each kind were found, and what (if anything) was done about them — are visible to Admin+ on the Configuration screen.

## 8. Admin Capabilities

Beyond their own drive, higher roles get three additional screens:

- **Inspect** (`/dashboard/storage/inspect`, Manager+) — a read-only tree of every active drive (`InspectExplorerTree`, fed by `GET /api/storage/admin/inspect`), expandable per user. Used for oversight, not day-to-day file management.
- **Configuration** (`/dashboard/storage/config`, Admin+) — edit the portal-wide storage defaults (allowances, allowed file types, link lifetimes), grant or remove individual overrides, see per-user usage in one table (`StorageProfilesTable`), see who holds storage PLAC grants (`StorageAccessGrantsPanel`), and (Owner only) set the weekly reconciliation policy.
- **Reconciliation report** — the weekly run's results, described above.

Every one of these is gated by the portal's existing permission system, the same one used everywhere else in the admin portal — nothing here invented a separate set of rules.

## 9. What Changed From the Original Plan

This feature was originally scoped as a much heavier build. During implementation, a deep review against the live codebase found the original plan didn't actually fit this project — it assumed a database and upload architecture the portal doesn't use, and one piece of it (a dedicated weekly cleanup schedule) was believed at the time to be impossible because Cloudflare's free plan allowed only three scheduled jobs and all were spoken for. *(Corrected 2026-09-02/2026-09-14: the limit is 5 cron triggers per account and the Worker now uses 2; the reconciliation rides the Sunday tick.)* The team's own standing instruction was also to stop creating new database tables for every feature and reuse what already exists wherever possible. The version that shipped reflects all of that:

| | Originally planned | What actually shipped |
|---|---|---|
| New database tables | 6 | **1** — everything else reuses tables the portal already had |
| Upload method | A general-purpose cloud toolkit, unused anywhere else in this codebase | A ~6-kilobyte (minified) library built specifically for this exact job, matching what Cloudflare's own documentation recommends |
| Weekly cleanup | A brand-new scheduled job | Folded into the cleanup job that already runs every Sunday |
| Storage location | Unspecified | A brand-new, private storage bucket, kept deliberately separate from the bucket that serves the public website |

None of this changed what staff actually experience — the feature works exactly as originally envisioned. It changed how much new infrastructure had to exist to deliver it.

## 9a. Business Value & Market Comparison

*(Added 2026-08-13. Researched against current, sourced 2026 vendor pricing — every figure below links to where it came from, and confidence is flagged honestly where a vendor doesn't publish self-serve pricing.)*

### Is this actually useful?

Yes, and concretely: before this existed, staff had no sanctioned place for working documents at all — the honest alternative was email attachments or personal devices, which is both a real compliance gap (no audit trail for who has a pet's medical record, or when a signed contract went to which vendor) and a real security gap (no expiry, no revocation, no idea who's downloaded what). For a business handling client pet medical records, staff payroll documents, and vendor contracts, "we emailed it" is not a defensible answer if something goes wrong. This isn't a hypothetical productivity nice-to-have — it closes a real, pre-existing risk.

The specific things that make it worth having, not just any file-storage tool:

- **Per-role quotas prevent the free-tier ceiling from being an accident waiting to happen** — nobody can fill the account's storage by surprise.
- **The share-link and file-request systems are the same primitive**, not two different mechanisms bolted together (see §6a) — one HMAC-signed, self-expiring token format, one content-verification path, one audit table. Less surface area to get wrong, and it shows in how cleanly file-request inherited the share-link security model.
- **Weekly reconciliation catches drift automatically** — a file someone deleted directly through Cloudflare's own dashboard, bypassing the portal, gets caught within a week instead of silently corrupting what the drive thinks it has.
- **Zero ongoing cost.** Every capability below that a commercial vendor charges $7-122/user/month for costs nothing extra here — it runs on Cloudflare's storage free tier.

### What the equivalent would cost bought off-the-shelf

Checked against a specific capability list this feature actually has: per-role storage quotas, RBAC, time-limited external share links, native inbound file-request (a locked upload link for an outside party to submit a file back, no account needed), and audit logs. For a 5-20 staff business, the tier that includes **all** of that, not just storage:

| Tool | Price (the tier meeting the full checklist) | Native file-request? | Confidence |
|---|---|---|---|
| **Dropbox Business** (Advanced) | $24/user/mo — Standard ($15) lacks audit logs and custom link expiration | Yes | Official pricing + help docs |
| **Google Workspace** (Business Standard) | $14/user/mo — **but has no native file-request at all**, a platform gap, not a tier limit; needs a $10-50/mo third-party add-on | No — confirmed platform gap | Official pricing; gap confirmed via vendor help content |
| **Box** (Business) | $15/user/mo | Yes | Pricing convergent across trackers (official page is JS-rendered) |
| **Microsoft 365** (Business Premium, for real RBAC/Conditional Access) | $22/user/mo — Basic ($7) already has native file-request but lacks enforced RBAC | Yes | Official pricing + docs |
| **Egnyte** (Business) | $22/user/mo, annual-only, 10TB pooled | Yes (basic tier; advanced workflows cost more) | Official help docs |
| **Citrix/Progress ShareFile** (Premium) | $122/mo flat for 5 seats — file-request is withheld from the two cheaper tiers despite being the product's original identity | Yes, **Premium tier only** | Official docs + pricing tracker |
| **Nextcloud** (self-hosted) | $0 license + ~$10-40/mo hosting, but real IT setup/maintenance time, and the granular-permissions add-on's price is undocumented | Yes, free built-in feature (moderate confidence — confirmed via community sources, not an official release note) | Mixed — license/hosting confirmed, RBAC-addon cost unconfirmed |
| **WeTransfer Teams** | $25/user/mo, but **no true RBAC, no per-role quotas** — not actually a substitute for a permissioned drive despite being the most expensive option here | Yes, but weakest match to the actual requirement | Official pricing |

**For a mid-point 15-person staff, the cheapest complete commercial match (Box Business) runs ~$225/month — roughly $2,700/year — and that's before any of them integrate with this portal's existing login and role system at all**, which none of them can do out of the box; every one would run as a disconnected second system staff have to remember to use, with its own separate login. Microsoft 365 Business Premium, the more fully-featured match, runs ~$330/month (~$3,960/year). Google Workspace looks cheapest on paper (~$210/mo for 15 seats) but is *functionally incomplete* for this feature's own requirements without an add-on, since it has no native way for an outside party to send a file back in at all.

**Self-hosting (Nextcloud) is the one path that could beat this in raw cash cost** — but it trades that for real, ongoing IT labor (one hosting-cost analysis put ongoing maintenance at 2-4 hours/month even before initial setup), and its granular per-folder permission system is a third-party add-on whose price isn't published. The managed version of the same software (Nextcloud One, ~€15/user/mo) lands right back in commercial SaaS pricing territory once someone else is paid to run it.

### Custom-build cost, if this had been outsourced

Using the same freelance/agency rate data as the Search Console Sync comparison (see [`SEARCH-CONSOLE-SYNC.md` §9](SEARCH-CONSOLE-SYNC.md#9-business-value--market-comparison) for sourcing) — this feature is larger in scope than that one: direct-to-cloud upload architecture, magic-byte content verification, two related-but-distinct token-based sharing systems, weekly reconciliation, and full integration with an existing RBAC/PLAC system. That's realistically **4-8 weeks** of one developer's time at typical mid-to-senior integration rates ($73-128/hr), putting an outsourced build in the rough range of **$12,000-$25,000 one-time**, plus whichever commercial tool from the table above still needed to be paid for afterward since a custom build of this scope is unusual for a business this size to commission from scratch. What actually shipped cost the Cloudflare storage free tier and nothing else.

## 10. Known Limitations (as of 2026-08-12)

Written down honestly rather than left to be discovered:

- **One active share link per file at a time.** Creating a new link replaces the old one. If a file genuinely needs to go to multiple external recipients with independent, individually-revocable links, that's not supported yet.
- **No resumable/chunked upload.** A single file upload is a single continuous transfer, capped at 5 GB. This comfortably covers documents, photos, and most video, but there's no support for pausing and resuming a very large transfer.
- **Folders are lightweight.** Creating an empty folder with nothing in it yet won't survive a page refresh — folders exist as a property of the files inside them, not as their own stored thing.
- **"Require review" doesn't yet have a one-click action.** As described in §7, it currently behaves the same as "log only" — an Admin+ has to act on the weekly report manually via Inspect rather than clicking an "approve cleanup" button.
- ~~**External sharing needs one more manual setup step.**~~ Resolved 2026-08-06 — see [`runbooks/public-share-links-domain-isolation.md`](../runbooks/public-share-links-domain-isolation.md). *(Corrected 2026-09-19: this line said 2026-08-05 while §6 said 2026-08-06 for the same item; §6's date is the one the runbook supports.)*
- ~~**File Request Links' Cloudflare Access bypass status is unverified (flagged 2026-08-12).**~~ **Resolved 2026-08-15**, verified against the live edge rather than the config alone: the Access application lists both `/api/storage/share/*` and `/api/storage/request/*`, and unauthenticated probes of both reached the Worker (HTTP 404, not a 302 to the Access login). The scope is correctly narrow — it is not `/api/storage/*`, so `/api/storage/admin/*` keeps its edge layer. See [`runbooks/public-share-links-domain-isolation.md`](../runbooks/public-share-links-domain-isolation.md). `MAINTENANCE.md` **S-1** was closed to match on 2026-10-17.
- ~~**File Request Links have no passcode option.**~~ Factually wrong as originally written here — the feature has always supported an optional passcode (`storageFileRequestCreateSchema.passcode`, the "Optional Passcode Protection" field in the create-request modal, `passcode_hash` column). The real bug (resolved 2026-08-12): the passcode was collected and enforced on the landing page's initial render, but the actual upload endpoints (`presign`/`confirm`) never re-checked it — so anyone holding the raw token could bypass a configured passcode entirely via a direct API call. Both endpoints now re-verify the passcode server-side before honoring the request.

## 11. Where Things Live (for engineers / AI agents)

No database schema here by design — see the migration files themselves (`migrations/0037`–`0039`, `0041`–`0042`, `0045`–`0046`, and `0053`, which adds the partial indexes the notifications job reads) for exact table structure. This section is a map, not a reference. *Migration list corrected 2026-09-19.*

- **Pages:** `src/pages/dashboard/storage/` (drive, inspect, config — File Request Links have no dedicated page, they're a panel inside the drive page itself)
- **UI components:** `src/components/admin/storage/` — File Request Links: `CreateFileRequestModal.tsx`, `FileRequestsTable.tsx`, `RequestDetailsModal.tsx`; also `TrashPanel.tsx`, `BulkActionBar.tsx`, `ImageLightboxModal.tsx`, `InspectExplorerTree.tsx`, `StorageProfilesTable.tsx`, `StorageAccessGrantsPanel.tsx`
- **API routes:** `src/pages/api/storage/` (presign/confirm/list/download, `upload` (Worker-streamed fallback), `[id]` PATCH rename / DELETE soft-delete, `trash` + `[id]/restore` (30-day Trash window, `TRASH_RETENTION_DAYS`), `[id]/share/*`, `share/[token]` for the public share link, `admin/*` for inspect/config/overrides/profiles/grants/reconciliation) — File Request Links: `request/[token]/{index,presign,confirm}.ts` (public, recipient-facing) and `requests/{index,[id]}.ts` (authenticated, staff-facing create/list/revoke)
- **Shared logic:** `src/lib/storage/` (config resolution, magic-byte signatures, share-token signing — reused as-is for request tokens, share email)
- **Data access:** `src/lib/dal/StorageFileRepository.ts`, `src/lib/dal/StorageFileRequestRepository.ts` (the one new table this sub-feature needed), and the scoped-config methods added to `src/lib/dal/PortalSettingsRepository.ts`
- **Weekly job:** `src/workers/scheduled-asset-cleanup.ts` (`reconcileStaffStorage`), registered as the job id `staff-storage-reconcile` in `SUNDAY_JOBS` (`src/lib/jobs/registry.ts`) and dispatched by `dispatchCronJobs`, in its own invocation, from the Sunday branch of `src/workers/cf-entry.ts`. Its tier is **`deferrable`**, so it can be shed automatically under D1 pressure or paused by hand from `/dashboard/cron` — see [`CRON-CONTROL.md`](CRON-CONTROL.md). *Added 2026-09-20:* it also declares `leaseSeconds: 900`, one of only two jobs that do. A manual **Run now** bypasses the control document by design, and this job reconciles the bucket against D1 — two of it walking the same bucket at once is the overlap worth one D1 write a week to prevent. *Corrected 2026-09-19: "wired into the Sunday branch" understated this; it is a registry job like any other and can be switched off.*
- **Notifications job:** `src/workers/scheduled-storage-notifications.ts` + `src/lib/storage/notify.ts` — quota ≥ 90 % and share-expiring-within-24 h emails, registered as `storage-notifications` in `src/lib/jobs/registry.ts`. It rides the five-minute tick but its own gate (`storage-notify-interval-minutes`, default **60**) makes it hourly in practice. Also `deferrable`. *Corrected 2026-09-19: this was labelled a "5-minute job".* Since 2026-10-10 these emails, the share-link email (`src/lib/storage/share-email.ts`) and the file-request confirmation go onto `EMAIL_QUEUE` through `src/lib/email/queue-mail.ts`, each with an Email Log row, so the email service retries them and fails over from Brevo to Resend; until then each called Brevo directly. The file-request confirmation now escapes the requester's name, address and title. Since 2026-10-26 all of them are drawn by the portal's shared email layout ([design note](../specs/2026-10-26-portal-emails-look.md)): `sendStorageNotificationEmail` takes plain-text `content` instead of `bodyHtml`, the layout escapes it, every button opens Files (`STORAGE_PAGE`), the quota email shows a bar of the space used and two ways to make room, and the share email says until when the link works, in UTC, named
- **Global cap:** `maxGlobalPoolBytes` in `src/lib/storage/config.ts` bounds the whole bucket. **The live value is 7 GiB (7,516,192,768 bytes)**, set by an admin — note that is *below* the 25 GB per-user Admin quota, so the pool cap is what actually binds. The 100 GB in code is only the `FALLBACK_CONFIG` value, which applies if the seeded defaults row is ever missing (that fallback also gives Owner/Vendor 50 GB / 10,000 files rather than unlimited, and `log_only` reconciliation). *Corrected 2026-09-19: this gave the 100 GB fallback as though it were the cap in force.*
- **Permissions:** standard PLAC rows under `/dashboard/storage` and its `#` sub-features, including `#request-create`/`#request-manage` — see [plac-and-audit.md](../architecture/plac-and-audit.md) for how the permission system itself works.

## 12. Related

- [`runbooks/public-share-links-domain-isolation.md`](../runbooks/public-share-links-domain-isolation.md) — how external sharing and unsubscribe links are made reachable without Cloudflare Access
- [`architecture/plac-and-audit.md`](../architecture/plac-and-audit.md) — how roles and per-user permission grants work portal-wide
- [`reference/coding-standards.md`](../reference/coding-standards.md) — the universal scoped-config pattern this feature established for future features to reuse
- [`operations/OPERATIONS.md`](../operations/OPERATIONS.md) — bucket and secret registry
- `../records/reviews/2026-08-06-data-infrastructure-audit-and-reuse-policy.md` (private) — the live D1/Supabase table inventory and RULE #0.6/#0.8/#0.9 reuse policy this feature (and File Request Links) were built to follow

## 13. Verification log

| Date | Checked | Not checked |
|---|---|---|
| 2026-12-04 | 45-day pass, scope-limited: every backticked repository path, code symbol and `/api` or `/dashboard` address in the live text checked against the code at `0eb92fa` (history rows and other repositories' files left as written) | Behaviour on the live site, live data and counts not tied to a path, symbol or address |
| 2026-11-13 | §6a's listing paragraph against `src/pages/api/storage/requests/index.ts`, `StorageFileRequestRepository.markExpired`, `src/workers/scheduled-storage-notifications.ts` and `src/lib/storage/config.ts` | The rest of the page; the live tables (no file requests exist on 2026-11-13) |
| 2026-10-26 | The three storage emails and the share-link email against `src/lib/storage/notify.ts`, `share-email.ts`, `src/workers/scheduled-storage-notifications.ts` and `src/pages/api/storage/request/[token]/confirm.ts` after they moved to `src/lib/email/layout.ts`; pinned by `test/system-mail-queue.test.ts` and `test/email-layout.test.ts` | Everything else in this document; `last_verified` left as it was |
| 2026-10-17 | The live `storage_config` row again (D1 connector: quotas, the 16 extensions, 5 GiB upload, 7 GiB pool, share lifetimes, `auto_delete`), all unchanged since 2026-09-06; `scheduled-asset-cleanup.ts` (180-day share-log purge), `leaseSeconds` (two jobs), `storage-notify-interval-minutes` (60), `TRASH_RETENTION_DAYS` (30), the components named in §11. Closed MAINTENANCE S-1, which §10 said should be closed | Vendor pricing in §9a; live share-log volume |
| 2026-10-10 | The notifications job, the share email and the request confirmation's sending path, against `src/lib/storage/notify.ts`, `share-email.ts`, `src/workers/scheduled-storage-notifications.ts`, `src/pages/api/storage/[id]/share/email.ts`, `src/pages/api/storage/request/[token]/confirm.ts`; pinned by `test/system-mail-queue.test.ts` | Everything else in this document |
| 2026-09-19 | The **live `storage_config` row** in D1 (quotas, allow-list, `maxUploadBytes`, `maxGlobalPoolBytes`, share TTLs, `reconciliationPolicy`); `scheduled-asset-cleanup.ts` end to end; `fileSignatures.ts`; `scheduled-storage-notifications.ts`'s gate; `registry.ts`/`tiers.ts` for both jobs; `migrations/` listing; the CF Access runbook's 2026-08-15 resolution. Corrections: policy is `auto_delete` in production; the allow-list now includes `.md .js .ts .json`; the signature check passes unknown and text formats; the global cap is 7 GiB; a 180-day unconditional purge of `storage_share_access_logs` was undocumented; both jobs are `deferrable` and pausable; S-1 is resolved; the 08-05/08-06 date conflict fixed; `0053` added to the migration list. | vendor pricing in §9a; live share-log volume; whether `.js`/`.ts` in the allow-list was an intentional admin decision |
| 2026-09-14 | All `related_code` / `related_docs` paths; the three pages and their guards; quotas, share TTLs, upload cap, default policy and extension list against `migrations/0039` and `config.ts`; every PLAC string against the seeds; `storage_file_requests` shape and passcode re-verification; public API prefixes; the Sunday reconciliation wiring and auto-correct behaviour; one-active-share semantics; secrets and the `STAFF_STORAGE` binding. Ten corrections/additions above (Trash + restore, Worker-streamed upload fallback, inspect tree, profiles + grants panels, notifications job, global cap, migrations 0045–0046, cron-limit history). | CF Access bypass policy for `/api/storage/request/*`; vendor pricing in §9a; live share-log data |

---
title: "@oltrem/email: delivery reports set up by API, the Addresses page"
status: living
owner: vendor
last_verified: 2026-12-12
sources: [modules/email/src/reports.ts, email/, pages.tsx, replies.ts, senders.ts]
---

# @oltrem/email: delivery reports set up by API, the Addresses page

> Part of [the @oltrem/email README](../README.md). Begins in
> [Senders and sending domains](senders-and-sending-domains.md).

## Delivery reports, registered by API

`POST /instances/:id/reports` registers `/hooks/email/<id>/<token>` at the provider for the events
its definition reads (`src/reports.ts`): Resend's webhooks (the signing secret sealed on the
instance), Brevo's, Postmark's (each stream; its password sealed first), SMTP2GO's, and Mailjet's
event callbacks, leaving an event another address gets alone; again changes nothing that is right. `DELETE` takes away only
this instance's addresses. Other providers answer that it is set up by hand, the address shown on
Email services. These, the hook address, `/release` and `/canary` need `email.manage` at the company
itself (`company`), since they act on every place's mail.

Audited: `email.domain-add`, `-check`, `-confirm`, `-remove`, `email.domains-discover`,
`email.sender-add`, `-update`, `-remove`, `-default`, `email.kinds`.

## Replies

Each sender address must also receive the answers (`src/replies.ts`, the owner's rule of 2026-12-12:
checked for every portal and address, never fixed per client). The check keeps one line per address
in its domain's `checks`, `record: "replies"`, `name: <address>`, so it needs no table. It never
changes the domain's state, its Gmail, Yahoo and Outlook line or the stuck and slipped warnings.

| Found | Line |
| --- | --- |
| No MX, or the null MX of RFC 7505 (`noServer`, shared with the lists' server look-up) | fail |
| MX at another host | pass on the MX alone: the portal cannot see that service's mailboxes |
| Cloudflare's MX (`route*.mx.cloudflare.net`), rules not read yet, or the Mail add-on off, or the read refused | waiting, saying so (a warning, never a fail) |
| Cloudflare's MX, Email Routing off | fail, not fixable by the portal (it never switches Routing) |
| An enabled rule for that exact address, or an enabled catch-all, that sends to the Worker or forwards to a destination Cloudflare verified | pass |
| Only a switched-off rule, a forward to an unverified address, or a drop | fail, not fixable (an existing rule is never changed) |
| No rule names it | fail, **fixable** |

**The fix.** The route taker's `replies` port (`RouteTaker.replies`, built by `@oltrem/mail`; see its
`using-it`) reads the zone once per check and adds one literal rule for a fixable address. The
destination: the verified one most enabled forward rules of the zone use, else the Worker when a
live mailbox holds the address, else nothing is added. The line becomes a pass saying what was
added; the audit row is `email.replies-fix` (system actor `email`). A fix that cannot be made keeps
the fail and raises the alert `email.replies.<address>` (critical, through the `alerts` option, the
same shape as the campaigns' `alerts`), again after a day at most (`alertedAt` on the line) and
resolved once replies arrive or the address is removed.
Only the daily job, **Check again** and an added address fix: `checkNow(env, tenant, domain, false)`,
which Ready to send calls while a page is read, only reads (2026-12-20), so a GET adds no rule.

**When.** The daily domain check, **Check again**, and when an address is added (`add`, `addOwn`:
`SenderView.replies` comes back with it). The job reads Cloudflare for `REPLY_READS_PER_RUN` (2)
domains a run and never in a domain's first day (only the MX); the others keep their last lines
until their next daily check, which keeps the run inside Workers Free's outside-call budget.

**Shown.** Ready to send's "Replies can reach you" (a warning that never stops mail, so Write lists
it under what is worth a look), Deliverability (its band says Needs attention, never Not ready), the
Addresses page's checks, and the `email.domains` health warning.

## The Addresses page

Email settings, Addresses (`/email/settings/addresses`; the old `/email/senders` answers 301; `sendersPage`, from `@oltrem/email/pages`), opened under the Email
set's **Settings** tab (`/settings/section/email`, `nav.under`) with Setup and the Mail add-on's
pages. One path: connect a service, then the portal reads its domains and addresses (by itself
with no domain yet, or **Sync with provider**). The empty state names the next step; someone who
may only send sees a plain list. The head has **Sync with provider** and **Add a domain**.

A sideways row of views (`?view=`), each with its count (domains "1 of 2" until all verified):

| View | What it holds |
| --- | --- |
| **Addresses** | One table with each row's menu; **Defaults** where two could serve |
| **Domains** | A pane per domain with **Check again**, the **Gmail, Yahoo and Outlook rules** line, and **Checks and DNS records: 2 of 3 pass** folded (open while failing); **Remove the domain** once it has no address |
| **Kinds of mail** | Each kind's address; shown only when there are kinds |

What an address sends is a coloured tag everywhere: **Everyday mail** green, **Campaigns** purple,
**Bulk and everyday** amber (one address for both put a test in Gmail's Promotions), its default
blue. **Edit** opens on a card of the address, then **Who it is from** (name, and Everyday, Bulk or
Both; a default must hand over first, else the API refuses), **Replies** (empty means the address
itself) and **Signature** (the composer). **Cancel** and **Save** stay at the foot. Each change
returns to its view.

**Use for every email** (an address's menu, then marked **Every email**) sets the domain's default,
`email.from_address` and every kind of mail; only for who may change the setting; not for bulk only, Gmail sign-in or a failing domain.

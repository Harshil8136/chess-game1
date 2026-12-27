---
title: "@oltrem/iam: governance, the Vendor and the handover"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/iam/src/governance.ts, handover.ts, module.ts]
---

# @oltrem/iam: governance, the Vendor and the handover

> Part of [the @oltrem/iam README](../README.md).

## Governance

```ts
import { createGovernance } from '@oltrem/iam';

const governance = createGovernance<Env>({
  bindings: (env) => ({ kv: env.CACHE, db: env.DB }),
  sessions,
});
// actorOf(ctx): the session, the request id and waitUntil, so the audit row lands after the answer
await governance.grant(env, actorOf(ctx), { subjectKind: 'principal', subjectId, roleId, scopeId, reason });
```

`createGovernance` holds every write on who may do what: grants and their end, eligible
grants and activations, roles, groups, scopes, overrides, requests, approvals and
reviews. Each reads the actor's standing from their session, writes the rows,
refreshes affected sessions (`invalidate`, or `invalidateTenant` after a group, role or tree
change) and writes an audit row, refusals too, with the policy hash. Rows name what they
touched: `role`, `person`, `group`, the grant's `name` (`Clerk for ann@example.com`), and a
role's changes with permissions `added` and `removed`.

Every module audits through `recorded(options, actor, action, target, details, work, outcome?)`:
it writes the row whatever happened. The work gets `note(facts)` for the
record's `name` and `changes` (`changesOf`, `@oltrem/core-audit`). A row over the audit's
4 KB keeps its place but drops `changes`, `added` and `removed`, with `cut` saying so.

| Rule | What it means | Refused with |
|---|---|---|
| You grant only what you hold | A role goes to a person or group at a scope only if the actor holds `iam.bindings.manage` there (`iam.owners.manage` for Owner), the role sits below the actor's best position there (`rankAt`), and the actor holds every permission it carries there. The same holds for invitations, group members and API keys. `GET /roles` marks `mine` the roles the reader may give. A role is made or edited only below the actor's position, and by one who manages roles and outranks it wherever it is given; the Owner role is the Vendor's to edit and is never deleted. Refusals name permission and place. | `KIT-E-2007` |
| Never for yourself | Nobody changes their own grants, overrides or groups; they ask for it. In a review one may keep one's own role (audited `own`), not remove it. | `KIT-E-2008` |
| Taking away, only from people below | A deny, a section switched off, or a role or group that brings either, is for people below the actor at every role they hold; an Owner's is for another Owner or the Vendor (`standing.ts`). Nobody ends a group that takes from themselves. | `KIT-E-2007` |
| A key ends with its maker's right | A person gives a key only powers they hold, and no end day after their own right to give it ends; one not chosen comes on that day (`right-lasts.ts`). | `KIT-E-2010` |
| Overrides by floor | No floor: allowed or denied by whoever may give there and holds it. Owner floor: allowed only by an Owner or the Vendor, to a named non-Owner, with an end date (`iam.grant_days` by default), another Owner's approval of the exact change when one is in force (the Vendor and a lone Owner never wait), every Owner told; denied only to an Owner. Vendor floor: allowed and ended by the Vendor alone, never denied. An override on an Owner is the Vendor's or another Owner's; on others, someone above all their roles. An Owner's `iam.*` permissions are denied by the Vendor alone (two Owners can never strip each other). | `KIT-E-2007` |
| No role twice at one place | A role already held there the same way, in force. | `KIT-E-2010` |
| Grants last until ended | `iam.grant_days` (`GRANT_DAYS_SETTING`, an Owner's) sets a default end, 1 to 366 days; 0 (default) none. A given end is at most a year away; `expiresAt: null` is none. An *eligible* grant (allow only) is activated for 1 to 12 hours (4 by default) with a reason, as a linked grant. | |
| A second person for Owners, if wanted | `iam.owner_second_person` (the Vendor's, off by default): when on, making or ending an Owner needs another holder's approval of the exact change (hashed) within the hour, spent once. `secondPerson` capabilities use the same (`requestApproval`, `decideApproval`, `useApproval`). The Vendor is never asked. | `KIT-E-2011`, `KIT-E-2012` |
| The last Owner stays | Only active people with an open-ended Owner grant at the root count, via groups too. The last is never ended (but by the Vendor before handover), its group never removed or emptied. | `KIT-E-2009` |
| Requests | A person asks for a role at a scope with a reason; it waits a week; whoever could grant it decides, granting it or another role they could give, until a date or with none, with a note, and may take that back within the hour (`undoRequest` ends the grant). The requester may withdraw. | |
| Reviews | `openReview` lists every grant under a scope, due in two weeks, with its last use (an audited change, or a sign-in if the role only reads). Someone above marks each; `keepRestOfReview` keeps the rest, or only those used within 90 days (`IN_USE_DAYS`). `closeReview` refuses while one the closer may answer is undecided, ends the removed and tells up to five people (`TOLD_AT_ONCE`). Never an Owner. `GET /reviews/:id` (`review-read.ts`) names each subject (an API key by its name) and marks `yours`, `mayKeep`, `mayRemove`. | `KIT-E-2013` |
| Groups and scopes | Only someone who could make each of a group's grants adds or removes a member, or the group. The tree is the Owners' (`iam.scopes.manage`): four levels, the root stays, nothing with grants in its past is deleted. | `KIT-E-2010` |

`KIT-E-2010` ("That cannot be done") also covers an unknown role, scope or person, a date out of
range, or a thing in use, its detail saying what to change.
Before the company exists each write is refused.

## The Vendor and the handover

```ts
import { createHandover } from '@oltrem/iam';

const handover = createHandover<Env>({ bindings: (env) => ({ kv: env.CACHE, db: env.DB }), sessions, audience: (env) => env.ACCESS_AUD });
const { invitation } = await handover.createTenant(env, actor, { name, ownerEmail }); // as the Vendor
await handover.acceptInvitation(env, ctx.identity, token, ctx.requestId); // or null: the newest for that address
```

**The Vendor** exists before the company: tenant-less, every capability and floor, its address set
at setup. It alone creates the company, one per portal (`KIT-E-2014`), with its root scope, the
**Owner role** at position `0` (every capability but the Vendor's) and an invitation to the first
Owner. It holds no role, group or override; the company decides how it may enter.

**Several Vendors**, each audited under its own address, come from setup (`vendor`, in at first sign-in) or Vendor access (`addVendor`, `POST
/vendors`; an existing address is refused). `setVendorActive` switches another off or on (never
one's own or the last one on). Audit: `iam.vendor-add`,
`iam.vendor-on`, `iam.vendor-off`.

**Invitations** give one address a role at a scope: single use, a week, under the grant rules; the
row keeps the token's hash. `more` holds up to 12 more grants, 12 groups (each checked as given
by hand) and a note; `like` takes the roles and groups of somebody here that the actor may give
(`left`: the rest). The Owner role goes alone. `acceptInvitation` runs on the identity alone: the
address must match (`KIT-E-2016`), the invitation be pending, in date, unchanged since read and its
sender's account on (`KIT-E-2015`). In one batch it makes the account, grants in the inviter's name
what the sender may still give (`left`: not) and closes the address's other invitations. An existing
account or a waiting invitation is `KIT-E-2010`; `/invitations/many` says each in `refused`, `state`.
**Send again** (one or several) gives a new link and week, ending the old. **Change** (`PATCH`)
keeps the link and what is not named, and makes the actor its sender. Both, and withdrawing, need
the actor above all it gives.

**Emailed invitations.** With `createIam`'s `mail(env, message)` and `send: true`, the module
writes who invited, the company, role, place, the rest, note, link and last day, ending with the inbox line,
keyed `iam.invitation:<id>` (plus `:<new last day>` when sent again). Without a
sender, or when it refuses, the answer says `sent: false` and the screens show the link.

**The handover** is the first Owner's acceptance, stamped on the tenant. Before it the Vendor alone
invites Owners.

**How the Vendor may enter** (`setVendorAccess`, an Owner's with `iam.tenant.manage`): `always`;
`approval`, refused until an Owner opens a 1 to 12 hour window with a reason (`openVendorWindow`,
`closeVendorWindow`); or `incident_only`, where the Vendor declares the incident and opens the
window itself, audited. It may under `approval` too while no Owner is active (`ownerless`), to invite
one. The map is rebuilt when a window ends. A new company is stored `always` until the handover, then
`approval`; every Owner is told when a window opens or the mode changes.

The Owner role keeps a minimum (`OWNER_MINIMUM`, the module's capabilities below the Vendor's
floor), and every capability new to the registry joins every Owner role at deploy, so a new
module's screens open to Owners by themselves; what the Vendor removed on purpose stays out.

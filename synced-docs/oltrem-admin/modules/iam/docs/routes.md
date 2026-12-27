---
title: "@oltrem/iam: the routes, permission names, tables"
status: living
owner: vendor
last_verified: 2026-12-16
sources: [modules/iam/src/module.ts, index.ts, capabilities.ts, aliases.ts, modules/iam/migrations]
---

# @oltrem/iam: the routes, permission names, tables

> Part of [the @oltrem/iam README](../README.md).

## The routes

```ts
const iam = createIam<Env>({ bindings: (env) => ({ kv: env.CACHE, db: env.DB }), audience: (env) => env.ACCESS_AUD });
const app = createApp<Env>({ modules: [iam.module, ...others], startup: iam.startup, session: iam.sessions.hook, authorize: iam.sessions.authorize });
```

**Startup:** the mounted modules' marks are worked out while the Worker
loads (`iam.startup.prepare`); on the first request past the door, a module whose declaration is
new or changed has its capabilities registered, added to every Owner role, each tenant's policy
version moved and the index replaced. A seen version costs one read. IAM's sit on plane `0`.

Under `/api/iam`, JSON; also core-module's `GET /home`, `GET /todo` and `GET /report`. The pipeline checks the capability; the function the rest (standing, own
grants, second person, fresh sign-in). Bodies and queries are schema-checked (`KIT-E-0422`); lists
take `limit` (50, at most 200) and `offset`; rows camel case, flags booleans, no hash.
Create `201`, change or end `204`, read `200`.

| Routes | Capability | What they do |
|---|---|---|
| `GET /me`, `GET /me/devices`, `DELETE /me/devices/:id` | `iam.self` | My session and map, with `may`, `?reach=1` what I may do in each part; my sign-ins; end some or `others` with no new sign-in, as a lost phone must close at once (`iam.device-end`) |
| `GET`, `PUT /me/second-step`, `DELETE …/methods/:id`, `POST …/codes` | `iam.self`, a person’s page | My second step (`iam.second-step`), its methods and backup codes; I am emailed of a removal and of new codes; no codes until the portal's key may reset (`second_step_right`, which the fleet writes) |
| `GET /second-step`, `GET`, `PUT /principals/:id/second-step`, `POST …/reset`, `PUT /sign-in-services` | `iam.self`, then `users.manage` | Who is asked; remove a person's methods, in every portal of the same Cloudflare account; Google, GitHub sign-in |
| `POST /hooks/iam/back-in`, `/back-in/help` | public | A backup code or a call for help, from the locked out (`back-in.ts`); the Vendor, or whoever has nobody else to tell, is emailed the steps at Cloudflare |
| `GET /me/keep` | `iam.self`, a person’s page (`Sec-Fetch-Site`) | `{ key, until }` for the browser's sealed copies (`keep.ts`): another for each sign-in and policy version; 503 without the KEK |
| `POST /me/sign-out` | `iam.self` | Ends this sign-in (`iam.sign-out`), then 303 to `ACCESS_SIGN_OUT`, and with `?to=` back to that page |
| `POST /me/sign-out-everywhere` | `iam.self` | Ends every sign-in of mine (`iam.sign-out-everywhere`), then the same 303 |
| `POST /me/sign-ins/report` | `iam.self` | Ends all my sign-ins, hands `reported` a `SignInReport` in the same step (`iam.sign-in-reported`), then the 303; the template raises a critical alert (`signInReportAlert`) |
| `GET /me/grants`, `POST /me/grants/:id/activate` | `iam.self` | My grants; start an eligible one |
| `GET /me/options` | `iam.self` | What I may ask for: any role but Owner, any place |
| `GET /todo` | `iam.self` | Home's Needs you (`waitingFor`) |
| `GET /report?days=&to=` | `iam.read` | "Who has access": people, added, switched off, API keys in use |
| `GET`, `POST /me/requests`, `DELETE /me/requests/:id` | `iam.self` | My access requests |
| `GET`, `POST /me/approvals`, `POST /approvals/:id/decision` | `iam.self` | Approvals I asked for; ask; decide one (same power, not the asker) |
| `GET /tenant`, `/capabilities`, `/people`, `/people/:id`, `/groups`, `/groups/:id`, `/roles`, `/roles/:id`, `/scopes`, `/bindings`, `/overrides`, `/invitations`, `/requests`, `/approvals`, `/reviews`, `/reviews/:id` | `iam.read` | Every list (`/groups?faces=true`: member faces), by status, scope, role, subject or person; `/bindings?inForce=true`, `subjectIds=a,b` for one page of people |
| `GET /people/:id/access?scopeId=` | `iam.read` | "See it as": every capability with its `name`, if the person may use it there and why (`owner`, `allow`, `deny`, `not_granted`, a floor), and its `sources` (`sourcesOf`). Read only; no session made |
| `GET /capabilities?roleId=&scopeId=` | `iam.read` | `mine`, `denied` for each; `/roles` adds `mine`, `lacking` |
| `POST /bindings`, `DELETE /bindings/:id`, `POST /overrides`, `POST /overrides/many`, `DELETE /overrides/:id` | `iam.bindings.manage` | Grant and end; one-capability exceptions; `/many` a whole Save, all or none |
| `POST /people/many` | `iam.bindings.manage` | Up to 50 people in one batch: roles, groups, ends, `like`; an answer each, never Owners (`people-many.ts`) |
| `GET /counts` | `iam.self` | How many of each thing; mine to see only |
| `GET /pages/:module/people` | `iam.read` | Who opens a page, and why |
| `POST /people/shut-out`, `DELETE …/:id` | `iam.bindings.manage` | Bars an address (an older backup forgets it); undo |
| `GET /reviews/:id/export` | `iam.reviews.export` | A review as CSV (audited; `?probe=1`) |
| `GET`, `PUT /sections` | `iam.read`, `iam.sections.manage` | Sections off for a role, group or person (`through`: from their groups, roles; no `subjectId`: all of a kind, `bySubject`); never your own ([record](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-12-07-sections-off.md)) |
| `/keys` (list, make, read, change, delete), `/keys/:id/roll`, `/stop-old`, `/access`, `/pause`, `/resume`, `/remove`, `/tools`, `POST /keys/pause`, `/keys/bulk` (an end day for 6 at most), `GET /sign-in/ask`, `POST /sign-in/allow` | `iam.keys.manage` | API keys, AI sign-in ([care-on-the-tick](care-on-the-tick.md#api-keys)); `/remove` deactivates |
| `POST /invitations`, `/invitations/many`, `/invitations/again`, `/invitations/:id/again`, `PATCH`, `DELETE /invitations/:id` | `iam.bindings.manage` | Invite one (token once) or 50 in one batch (`made`, `refused`); `send` emails the first `INVITE_MAIL_MANY`; again (`waiting`: not yet); change; withdraw |
| `POST /requests/:id/decision`, `/requests/decide` (3), `/requests/:id/undo`, `POST /reviews`, `/reviews/:id/items` (50), `/items/:bindingId`, `/keep-rest`, `/close` | `iam.bindings.manage` | Decide a request, with another role or permissions alone; undo within the hour; open a review (one a location), decide (`lower`: a smaller role; `null`: undo), keep the undecided (`inUse`), close |
| `GET`, `POST /fix`, `POST /fix/undo` | `iam.self`, then `iam.roles.manage` | The error popup's Fix card: plan, add one permission, undo; never Owner or a floor permission |
| `POST`, `PATCH`, `DELETE /roles…` | `iam.roles.manage` | Roles below yours, with capabilities you hold where given; `DELETE` deactivates |
| `POST`, `PATCH`, `DELETE /groups…`, `POST /groups/:id/members`, `DELETE /groups/:id/members/:principalId` | `iam.groups.manage` | Groups and members, never yourself; `DELETE` deactivates |
| `POST`, `PATCH`, `DELETE /scopes…` | `iam.scopes.manage` | The tree, four levels; one name (any case) once per parent, and one that holds work stays (`KIT-E-2010`); `POST /scopes/:id/move-people` moves its roles elsewhere, `/move` (`GET`: who gains, who loses) the location itself, an Owner's |
| `PUT /tenant/vendor-access`, `POST /tenant/vendor-window` | `iam.tenant.manage` | How the Vendor may enter; an Owner's window |
| `POST /tenant/incident`, `DELETE /tenant/vendor-window` | `iam.self` | The Vendor declares an incident; the Vendor or an Owner closes a window |
| `POST /tenant` | `iam.vendor.manage` | The Vendor creates the company and invites its first Owner |
| `GET`, `POST /vendors`, `PUT /vendors/:id/active` | `iam.vendor.manage` | Vendor accounts: list, add, switch (never your own or the last) |
| `GET /setup-people` | `iam.bindings.manage` | People named at setup with no account or invitation (`owner`, `staff`, `team`) |
| `POST /invitations/accept`, `/mine`, `/ask-again` | any identity | Take the grant (with the link's token, or the newest for the signed-in address); read the newest waiting or run-out one, never its token; ask its sender (else the Owners) for another, told once a day |

**Exceptions.** The `/invitations/…` three under `any identity` are `access: 'identity'`: no account
yet; validated, same-origin. Accepting without a token is safe:
Access proved the address (`KIT-E-2016`); nothing waiting is `KIT-E-2015`. Incident and window routes: the handover decides by the mode.

Writes are audited, reads not. `GET /capabilities` and "See it as" read the registry once per
isolate. A switched-off module's capabilities (`off`) stay registered but leave those
two lists, and `PATCH /roles/:id` keeps the ones a role holds (`test/parts.test.ts`).

## Permission names

`<area>.<thing>.<verb>`: the area as its sidebar section, the verb of `read`, `edit`, `delete`, `manage`, `request`, `approve`, `send`, `export`, `share`, `run`.
Stored ids never change: `src/aliases.ts` maps the older ones (`ALIASES`, `nameOf`, `idOf`),
`GET /capabilities` carries `name`, and Policy JSON accepts either. The client template's screens
test refuses a new permission named otherwise (`NAME_PATTERN`). Tests: `test/aliases.test.ts`.

## Tables

Ledger `oltrem_migrations`, additive and idempotent:

| Migration | Adds |
|---|---|
| `0004_iam.sql` | `iam_tenants`, `iam_principals` (`person`, `service`, `vendor`), `iam_modules`, `iam_capabilities`, `iam_scopes`, `iam_groups`, `iam_group_members`, `iam_roles` (position `0` is Owner), `iam_role_caps`, `iam_bindings`, `iam_overrides` |
| `0005_iam_governance.sql` | `iam_bindings.activated_from`; `iam_access_requests`, `iam_approvals`, `iam_reviews`, `iam_review_items` |
| `0006_iam_handover.sql` | `iam_tenants.handed_over_at`, `vendor_window_until`, `vendor_window_reason`; `iam_invitations` |
| `0058_iam_sign_ins.sql` | `iam_principals.last_signed_in_at` |
| `0065_iam_blocks.sql` | `iam_principals.blocked_until`, `signed_out_at` |
| `0089_iam_api_keys.sql`, `0090_…`, `0105_…`, `0106_…` | `iam_api_keys`, its limits, controls and app |
| `0101_iam_idempotency.sql` | `iam_idempotency`, keyed by key and Idempotency-Key |
| `0107_iam_app_tokens.sql` | `iam_app_tokens` (hashed), `iam_api_keys.signed_in` |
| `0109_iam_api_key_powers.sql` | `iam_api_keys.powers` |
| `0374_…`, `0375_…` | `iam_invitations.more`; `iam_review_items.lower_to`; `iam_access_requests.wants`, `override_ids` |
| `0261_access_use.sql` | `iam_review_items.used_at`, `used_how`; `iam_principals.seen_day`, `seen_slots`, `seen_slots_before` |

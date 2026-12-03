---
title: "Phone tests owed: Users and access: owed before 2026-11-19"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-users.md, which held these lines until 2026-12-03]
---

# Phone tests owed: Users and access: owed before 2026-11-19

> **In plain words.** The phone tests of changes made before 2026-11-19, moved here from
> [the living list](../../docs/phone-tests-users.md) on 2026-12-03 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

## Owed

From [record](../records/2026-11-15-review-team-cpu-and-first-run.md):

| # | Open | You should see |
|---|---|---|
| P249 | A new portal, as the Vendor, before the company is named: open Tasks, Invoices, Campaigns, Analytics from the sidebar | Each shows First, name the company with the form; never Invalid input or You do not have access |

From [record](../records/2026-11-14-users-sessions-blocking-owner-overrides.md):

| # | Open | You should see |
|---|---|---|
| P219 | As the Vendor: anyone's Overrides | Vendor-level permissions listed, marked Vendor level; ticking one and Save gives it; an Owner never sees them |
| P218 | As the Vendor or another Owner: an Owner's Overrides; untick one, Save | It reads Denied for them; that Owner loses it from their next request; Reset gives it back |
| P217 | Then Unblock them | They can sign in again; the browser the block signed out must sign in again |
| P216 | A user (not an Owner), Sessions: Block sign-in, 1 day, a reason | Signed out at once; Users lists them under Blocked; their Sessions page says until when, with Unblock |
| P215 | A user, Sessions: Set end time on an active session, In 1 hour, Save | The row says ends with the time; past it, that browser must sign in again |

From [record](../records/2026-11-11-users-pages.md):

| # | Open | You should see |
|---|---|---|
| P137 | As an Owner (not the Vendor): change a role or give a permission override | It is done at once; no "sign in again" page |
| P135 | A user, Sessions: End one sign-in, then Sign out everywhere | Each asks first; the browser is signed out; Sign-in history lists their sign-ins with the browser in words |
| P134 | A user's page: give another role with Access ends 1 day; then Change it to another role | The row says "until" tomorrow; the change dialog offers Keep first; the grid of modules shows their level in colour |
| P133 | Users, Invite people: pick a role card, leave No end date, send | Each card says what the role does and how many have it; the invitation is made; its row says the role |

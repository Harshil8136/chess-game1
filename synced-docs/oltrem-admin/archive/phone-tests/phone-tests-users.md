---
title: "Phone tests owed: Users and access: owed before 2026-11-26"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [docs/phone-tests-users.md, which held these lines until 2026-12-03]
---

# Phone tests owed: Users and access: owed before 2026-11-26

> **In plain words.** The phone tests of changes made before 2026-11-26, moved here from
> [the living list](../../docs/phone-tests-users.md) on 2026-12-03 and 2026-12-11 to give the documents room. They still run
> the same way; a line that passes or fails is noted in the living list.

## Owed

From [record](../records/2026-11-25-sign-in-used-elsewhere.md):

| # | Open | You should see |
|---|---|---|
| P646 | Two browsers: Your sign-ins, Sign out the other | Asks first; that one is signed out |
| P647 | After P644: Your sign-ins; Owner: their Sessions | "Also used from …" in attention colour |
| P644 | Phone signed in; VPN to another country, open a page | Email "used from another country", both places, your time; Owner: in Alerts |
| P645 | Sign in from a new browser, open the email | Subject names browser and country; your local time, UTC beside |

From [record](../records/2026-11-24-sign-in-alerts-on.md):

| # | Open | You should see |
|---|---|---|
| P643 | Settings, Modules, Access | Sign-in alerts on; a new browser brings the email |

From [record](../records/2026-11-24-report-a-sign-in.md):

| # | Open | You should see |
|---|---|---|
| P640 | My access, Your sign-ins | Report a sign-in and Sign out everywhere in one row; Report asks first |
| P641 | Two browsers: Report and sign out on one | Both signed out; a Critical email names you and the other browser |

From [record](../records/2026-11-22-main-inbox-step.md):

| # | Open | You should see |
|---|---|---|
| P400 | Notifications, scroll past How you are told | Keep portal emails in your main inbox: Gmail filter, Add to contacts, Send me a test; four steps |
| P401 | Press Send me a test | A notice; within a minute, the email "Is this email in your main inbox?" |
| P402 | Computer: Gmail Settings, Filters and Blocked Addresses, Import filters, Create | One filter from the portal's domain: Primary, never Spam |
| P403 | On the phone: Add to contacts | The phone offers to save one contact, named after the portal's mail, with its email addresses |
| P404 | Sign in from a new browser (Sign-in alerts on), open the email | Starts with Hello; its last line points to the one-minute step; tapping the address opens Notifications there |
| P405 | Users and access: invite another of your addresses, open the email | It starts with Hello and ends with Once you are in, and the same line |

From [record](../records/2026-11-20-security-and-access.md):

| # | Open | You should see |
|---|---|---|
| P299 | As someone whose role is for one location only: Settings or Integrations | Refused, saying it is needed for the whole company; as the Owner, the page works |
| P300 | An invitation link in two tabs: press Accept in both | One account, one role; the other tab says the invitation was used or withdrawn |
| P301 | Developer, make a webhook whose address has a path; then Activity log | The log names only the host of the address |

From [iam](../../modules/iam/README.md):

| # | Open | You should see |
|---|---|---|
| P126 | As the Vendor, invite an Owner | Invited; no second person asked |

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

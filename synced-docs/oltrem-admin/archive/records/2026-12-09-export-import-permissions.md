---
title: "Export, import and bulk change have their own permissions"
status: record
owner: vendor
last_verified: 2026-12-09
sources: [this commit]
---

# Export, import and bulk change have their own permissions

**Asked.** The owner, 9 Dec: grant Export, Import or a bulk change separately, and everyone who
can do it today keeps it.

**Changed.** Each new permission is declared with `joins:` the one its route used, so on its first
release it goes to every role and every direct allow that holds that one, at the same place.

| New permission | Joins | Gates |
|---|---|---|
| `crm.import.edit`, `crm.bulk.edit` | `crm.edit` | contacts import; bulk change of a list |
| `customers.import.edit` | `customers.manage` | customers import |
| `users.export` | `users.manage` | users and sign-ins downloads (keeps its fresh sign-in) |
| `timeclock.export` | `timeclock.manage` | hours download |
| `expenses.export` | `expenses.decide` | month download |
| `forms.export` | `forms.read` | a form's answers download |
| `records.export`, `records.import.edit` | `records.read`, `records.write` | list download, import |
| `analytics.export` | `analytics.read` | Reports CSV |

- Exports are class `admin`, imports and bulk `operate`, so the View and Edit level chips on a new
  role no longer include a download; Manage does. Existing roles are unchanged.
- Buttons, links and dialogs show only to whoever holds the new permission: Import and the bulk
  strip and ticks (CRM, including Clients and Get started), Import (Customers), Download CSV
  (People, Signed-in history, Reports), Download hours, Download a month, a form's and a list's
  download, a list's Add from a spreadsheet. Users' two download routes take `?probe=1`.
- The stores re-check at the place where they did before (hours, claims, forms, lists).
- Reports' CSV is a page over the activity answer, so the answer carries `canExport` and the page
  refuses without it; the figures stay readable with `analytics.read`.

**Checked.** Each module's tests: a role with the old permission alone gets 403 and the new one
passes; the IAM `joins` tests cover the copy. `pnpm verify`. Phone tests P1702-P1703.

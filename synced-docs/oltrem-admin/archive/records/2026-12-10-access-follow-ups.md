---
title: "Users and access: permission follow-ups and a visual pass"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [this commit]
---

# Users and access: permission follow-ups and a visual pass

**Asked.** The owner, 10 Dec: see what comes next and start on it.

**Changed, permissions** (left over from the review of
[export and import rights](2026-12-09-export-import-permissions.md)):

- Putting back a CRM bulk change (`POST /api/crm/undo/:id`) needs `crm.bulk.edit`, as the change does.
- Home's Get started leaves out "Bring in your contacts" for whoever may not import
  (`crm.import.edit`), since that page refuses them.
- Timeclock and Expenses list a place where the person holds only the download, so its button shows.

**Changed, looks** (a capture of every Users and access page at 390 and 1440 px, light and dark):

- A dialog that removes keeps its section's colour in the head; only its Remove button is red
  (red is for faults, 2026-12-08). This is every confirm dialog in the portal.
- Groups: a group with no role is a warning row ("No role yet"), and every row shows a chevron.
- Vendor: with "At any time", the section says it once instead of an empty pick and Save under
  the band that already holds Change.
- Locations: Add a location is solid like Create role and Create group; Remove the location is an
  outline button, not a solid red one beside Save.

**Left.** From the capture, not done here: tap targets under 44 px on phone buttons, the head
row of a person's page on a phone, a deactivated person's permissions shown like live ones, long
intro lines on the role editor, `AskFirst` danger buttons in red outline (a shared choice).

**Checked.** Module tests of crm, timeclock, expenses and the screens' groups and vendor tests
(each new assertion fails without its change); pages captured again after the fix; `pnpm verify`.
Phone tests P1772-P1773.

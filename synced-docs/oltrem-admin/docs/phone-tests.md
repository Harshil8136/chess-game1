---
title: "Phone tests owed"
status: living
owner: vendor
last_verified: 2026-11-03
sources: [the records under archive/records/ from 2026-10-21 to 2026-11-03, their "not verified" lines; the verification log]
---

# Phone tests owed

> **In plain words.** Every change was tested by machine, and almost none of it
> has been looked at on a real phone yet. This is the one list of what is still owed, grouped by
> page, each a few taps with what you should see. When a line passes, say so (or tick it here)
> and it moves to "Passed" with the date; when it fails, say what you saw and it becomes a fix.
> Each line links the record that owes it. A new change adds its line here in the same commit
> (an Email or Mail page's line in [their own list](phone-tests-email.md), a Users or access
> page's in [theirs](phone-tests-users.md), a backup or System status line in
> [theirs](phone-tests-system.md)).

Owed from before 2026-11-19: [the archived list](../archive/phone-tests/phone-tests.md).

**How to run them.** Use one portal you can sign in to (your local start page, or the sandbox
once it exists). Open each page on the phone, in both light and dark if you have time. A test
passes when what the line says is what you see, and nothing is cut off, overlaps, or needs a
sideways scroll of the whole page (a row of chips scrolling sideways is meant to).

## Owed

### Home and the frame

Owed in [their own list](phone-tests-frame.md).

### Settings

From [record](../archive/records/2026-12-03-add-ons.md):

| # | Open | You should see |
|---|---|---|
| P1172 | Settings, then Modules | every module as before; no **Not installed** section |
| P1173 | Vendor: Modules, Add-ons, untick one, Save add-ons | Removed at the next update |

### People and access

Owed in their own list, [Phone tests owed: Users and access](phone-tests-users.md), split on
2026-11-14 like the Email list.

### Backups and System status

Owed in their own list, [Phone tests owed: Backups and System status](phone-tests-system.md),
split on 2026-11-15 like the Email list.

### The Files page, 23 November

Owed in [their own list](phone-tests-files.md): the Files page, P447 to P603 (100 rows).

### The flows fixed on 15 November

Owed together in [their own list](phone-tests-flows.md).

### The CRM

Owed in [their own list](phone-tests-crm.md), P1391-P1401, P1410-P1416, P1430-P1434, P1460-P1464.

### Reports

Owed in [their own list](phone-tests-reports.md), P900-P905, P970-P974, P976-P989, P1000-P1002.

### The Apps page

Owed in [their own list](phone-tests-apps.md), P376-P385, P468-P474, P512-P514, P797-P798, P910-P916, P930-P947, P998-P999, P1423-P1429, P1465-P1470, P1486-P1487.

### Email and Mail

Owed in their own list, [Phone tests owed: Email and Mail](phone-tests-email.md), kept apart so
each list stays small enough to read whole.

### Website forms

From [record](../archive/records/2026-12-01-sturdier-and-lighter.md):

| # | Open | You should see |
|---|---|---|
| P1170 | A form's public address on a phone set to dark, send it | the thank-you page is dark, its text and link easy to read |

## Passed

None yet. A line moves here with the date it passed and the phone it was run on.

## Failed, to fix

None yet.

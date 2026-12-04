---
title: "Section by section: the framed look on every page"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [modules/customers/src/pages.tsx, modules/tasks/src/pages.tsx, modules/bookings/src/pages.tsx, packages/screens/src/inbox.tsx, packages/core-ui/src/console.tsx, packages/core-module/src/pages.ts]
---

# Section by section: the framed look on every page, Customers first

**Changed.** The owner picked "Every section, one by one" (2026-12-03): the detail pass Users and
access had (record cards, coloured tiles, boxed groups, buttons on the tabs' line) goes through
each sidebar section in order, one push each. `RecordHead` and its `Fact` moved to
`@oltrem/core-ui`, and a module page may give a `lead` (an avatar before its title), so a
module's record gets the same card as a person's.

**Customers.** A customer's page is one card: avatar, name, Make a quote and Make an invoice
beside it, then Status, Email, Added and Last signed in on coloured tiles; their quotes,
invoices, sign-ins and note are boxed two to a line. The list's buttons sit on the tabs' line.
Quotes, Invoices and a form's answers count on their chips as a plain number, not "(0)". A form
lost its second way back ("All forms"); a field's Remove is a quiet bin beside the arrows, red
only in its dialog. A bookable thing has Book it beside its name and Remove it last; "Times are
on the UTC clock" shows only under a list of times.

| Before | After |
|---|---|
| Customer: lines of text, sections unboxed | Record card and boxed cards |
| "All (0)", "To do (1)" | All 0, To do 1 |
| Solid red Remove on every field | Bin icon, red in the dialog |

**Work.** A task's page is the same card: Mark done beside its name, Status, Given to, Due and
Location on tiles, Change it and Remove it under it, Notes, Comments and History boxed. New task
moves beside the Tasks title; location chips and Approvals' For you and Asked by you count with a
plain number; a list lost its second way back ("All lists"). Files, Data and Reports had their
pass already (their records).

**Team.** Time off, an expense, a piece of equipment and an announcement get the same card, each
with its one main action beside its name (Approve, Hand it over, Mark as read) and its sections
boxed; `STATE_HUE` gives a state's tile its pill's colour. Their chips count with a plain number.

**Email and Admin.** Email hides the tabs row (its menu holds the set), so a page's button there
lay over its chips under the head's band (Templates' New template): it now sits at the end of
Email's menu line. Features (On, Off) and Settings (Changed) count with a plain number. The rest
of Integrations, Settings and System had their passes already.

**Checked.** Typecheck; the customers, bookings, quotes, invoices, screens and client tests; the
pages at 390 px light and 1440 px dark on the local portal; the tab-line buttons stay with the
sticky tabs on scroll (Chrome, 1440 px). `pnpm verify` before the push. Phone tests P1342-P1352.

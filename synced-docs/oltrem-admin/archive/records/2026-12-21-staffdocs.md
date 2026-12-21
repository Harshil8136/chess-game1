---
title: "Staff documents: licences and certificates per person, reminded before they expire"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit]
---

# Staff documents: licences and certificates per person, reminded before they expire

**Changed.** A new optional add-on, `@oltrem/staffdocs` (off on a new portal until ticked on the
Parts page): each person's licences, certificates, training, IDs and contracts at a place, with a
number, issue and expiry dates and a reminder window; a document due or expired waits in Needs you
for its person and for those who manage there; Renew records the new one and archives the old,
linked, so the history stays; a person always sees their own; search; archive instead of delete.
**Why.** The owner's 21 Dec ask for best-in-class features: Zoho People, Rippling and Odoo keep
staff documents with expiry reminders, so nobody works on a lapsed licence.

**Before → after.** Expiry dates in files or a Records list, checked by memory → one list per
person that says what is due and reminds the right people.

**Checked.** Module tests on real D1 (own and managed access, due and expired with a fixed clock,
Needs you, renewal chain, archive, search, refusals, audit) and a screens walk-through in the
client template. Phone tests P2590-P2595 not yet run.

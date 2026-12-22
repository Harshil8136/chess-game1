---
title: "Browser code: data kept per person, forms that post once and keep their words"
status: record
owner: vendor
last_verified: 2026-12-22
sources: [deep review wave 3, items R2 and R4 to R8]
---

# Browser code safety (deep review R2, R4-R8)

**Changed.** What the browser keeps of the portal (pages opened last, quote and invoice drafts, a
record's last tab, the tab's copies such as the AI chat) belongs to one person: the frame keeps a
hash of the account menu's address and forgets the rest when another person opens a page here,
and at sign out; the same person signing in again after a session ran out keeps it. A send whose answer never came probes
`/api/iam/me` without following redirects: a sign-in that ended says so, with a link that signs in
again in a new tab, and the form stays as typed. The Settings script adds its handlers once (Reset
posted once per visit before). A record panel's form posts once at a time and, on no answer, keeps
the form with a note above it. Back or Forward from a typed form, or a typed form in a pop-up, asks
first. An upload whose whole body left but whose answer was lost, and a parts join with no answer,
are not sent again by themselves: "The answer was lost", check the folder. A new API key holds
in-place navigation (`window.oltremHold`) until its box is ticked. The combobox and date fields'
window listeners go when their field is swapped away.

**Why.** Customer data stayed after sign out elsewhere; typed forms were lost; Reset and uploads
ran twice.

**Checked.** Screens tests (frame, s2); in a local browser, before and after: Reset after three
visits posted 4 times, now 1; another sign-in's recent pages and AI chat stayed, now gone; an ended
sign-in (simulated redirect) kept the form and said so; five visits to Tasks grew window resize
listeners 3 to 23 and pointerdown 5 to 20, now unchanged. P3150-P3154. The quote and invoice
editor's draft items (R1, Restore) are the quote suite's.

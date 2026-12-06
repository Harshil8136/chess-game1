---
title: "The visual QA loop, and its first run's fixes"
status: record
owner: vendor
last_verified: 2026-12-06
sources: [this commit]
---

# The visual QA loop, and its first run's fixes

**Changed.** A standing loop finds visual faults before people do: `scripts/visual-qa/capture.mjs`
pictures every page of the local portal (390 and 1440 px, light and dark, each pop-up open, local
test data from `seed.mjs`) with machine checks; Haiku `visual-inspector` agents look at a batch
each; a Sonnet `visual-qa-lead` merges, checks against the code and ranks; the main session fixes
(`.claude/skills/visual-qa/`). **Why.** The owner kept finding small faults himself.

**First run.** 160 pages, 941 pictures, 14 inspectors, about 300 findings merged into 9 candidates
and 13 themes. Fixed here: times as "6 Dec 2026, 9:15 a.m. EST" in the portal's zone (`when()`,
about 150 places), dates on tasks, shifts and time clock in words; CRM audit rows read as sentences
("owner contacted create" before); the chosen view chip scrolls into view on a phone; the shift
pop-ups name the one location. In Mail (3e09547): one number per step on the connect page. Sent to
the design thread (theme.css): back-link and checkbox touch height, chips' own line on a phone,
record titles clamped, lone grid cards, avatar and amber contrast. For the owner: the focus glow in
a red section's hue reads as an error.

**Checked.** `pnpm verify`; phone tests P1560-P1562. Not checked: a deployed portal.

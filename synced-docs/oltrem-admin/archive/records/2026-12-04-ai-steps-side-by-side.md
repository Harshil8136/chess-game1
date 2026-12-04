---
title: "Connect an AI app and Allow an AI app: no wide empty bands"
status: record
owner: vendor
last_verified: 2026-12-04
sources: [packages/screens/src/api-keys.tsx, packages/screens/src/access.tsx, packages/core-ui/src/theme.css]
---

# Connect an AI app and Allow an AI app: no wide empty bands

**Changed.** The owner (2026-12-04), of `/access/keys?ai=gemini#keys-ai` on a computer: "BIG
BLOB of space reserved for stuff that doesnt need that much space". The three steps ran down the
card one under another, so the address field and each line of text stretched across the whole
page width and left most of it empty.

| | Before | Now |
|---|---|---|
| On a computer (the card 56rem or wider) | the steps one under another, a line down their left | each step a column, its number on top, a line across to the next number |
| The address and the button | the card's whole width | the first step's column |
| On a phone or a narrow card | stacked | unchanged |

`Steps` takes `row` (the class `ui-steps-row`), and only the Connect an AI app card passes it. A
long list, a key's setup steps with their code, and the Apps page's windows stay stacked. What the
steps say and do (the new tab, the copy) is the AI sign-in work of the same day. The stylesheet's
limit went from 218 to 219 KiB for it (the owner's yes, the same day).

**Allow an AI app** (`/access/keys/sign-in`), the owner of it on a computer: "it looks
horrible". A warning box and two cards ran across the whole width, Who is asking half empty beside
What it may do, the buttons on a band of their own. Now it is one centred column (`max-w-[65ch]`)
like any app's sign-in consent: the app's logo and its question centred on top, the warning, Who
is asking, then What it may do, then Cancel and Allow under them, side by side on a phone too.
No new style: every class was in the stylesheet already.

**Checked.** `pnpm verify` (summary in the commit); screenshots at 1828 px dark (Gemini, Cursor),
1024 px and 390 px light. Tests: the card's list carries the class; the stylesheet's rule;
the Allow page's column, without `ui-duo` or `ui-footbar`. Allow page shots at 1843 px dark and
390 px light. Not checked: a live portal (P1374, P1375).

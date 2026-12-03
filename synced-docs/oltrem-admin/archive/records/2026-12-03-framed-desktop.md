---
title: "The framed look: a head band, record cards, graphite dark, a width cap"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [packages/core-ui/src/theme.css, packages/screens/src/users.tsx, packages/screens/src/access.tsx, packages/screens/src/people.tsx]
---

# The framed look: a head band, record cards, graphite dark, a width cap

**Changed.** Every page's title and section tabs sit on one band (the card colour, the section's
hue fading in), the tabs on its bottom line. A person, a role or a key is one card: its name, its
facts as labelled cells (Status, Role, Last sign-in, Member since) and its tabs along the foot.
Each card's head is a grey strip. The dark theme is graphite instead of navy. From 1536 px the
content keeps to 1440 px, centred, and a person's areas of access go two to a line.
**Why.** The owner (2026-12-03): tabs "blend in", the facts "look like a line", the desktop
"spread over everything ... VERY GLOOMY and BLAND"; he picked "Framed look, width capped" after
a before-and-after mock-up modelled on Vercel's, Stripe's, GitHub's and Cloudflare's dashboards.

| Before | After |
|---|---|
| Head, tabs and content on one navy | Head band; cards on a darker graphite page |
| Facts as one line of words | Labelled cells parted by hairlines |
| Rows 1,400 px wide at 1840 px | Content 1,440 px at most; areas two to a line |

**Checked.** `pnpm verify` before the push; the person, role, Home, Email and ten other pages
looked at at 390, 1440 and 1840 px, light and dark, on the local portal; phone test P1172 (edited).

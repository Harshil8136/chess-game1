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

**Round 2, same day** (the owner: "go way more further"; a centred fact box, the underline "not
completely 100% under it", "Users | Roles | Groups", "a little bit of color magic", someone new
"cannot find something specific"). A thin line parts every two tabs; the marked tab's underline
runs its whole width with its hue rising from it. The person's name has their avatar; each fact
is centred, its icon on its own colour's tile. Card heads carry a coloured icon in place of step
numbers. What they can do is boxed by sidebar group in the group's colour, with Find an area and
the levels' key above; the areas no longer go two to a line (the boxes do). Colour washes mix in
oklab, so violet stays violet. Checked like round 1; P1172 rewritten.

**Clean-up pass 1** (the owner: "code compression ... boilerplate for repetitive code"). Seven
classes that each drew the same icon tile are one rule sized by `--tile`; every hover tint is one
token, `--ui-hover`; the module list shares the area list's rule; two unused tokens and a dead
selector went. The stylesheet fits back under 218 KiB (its cap restored).

**Clean-up pass 2**, ten minutes later: rules with the same body side by side are one rule (the
head's gear and bell, the three close buttons, the chevrons, the chart lines, the trend and heat
grids), and a level's dot is one `LevelDot`. The stylesheet is 221,799 bytes.

**Round 3** (the owner: "other pages inside users... every small detail"). A set page's buttons
sit at the end of its tabs' line (anchor positioning; a browser without it keeps their line). A
role's head shows Permissions and Modules on tiles, its modules boxed by sidebar group with Find a
module and the levels' key, the Owner's read-only list in the person's area rows. A group gets the
record card and its Members and Roles cards side by side, each form inside its card. Locations
get kind icons, Invite two columns, dropdowns a 24rem cap, ready sets lose the capsule; the open
tab's line grows in and row arrows nudge. P1331 to P1334.
Its clean-up: one `inSidebarGroups`, `AreaGroup` and `LevelKey` serve a person's and a role's
lists; the unused one-line record facts and their styles, dead `details.ui-spec-group` rules, an
unused `AccessEnds` name and eight stale comments went.

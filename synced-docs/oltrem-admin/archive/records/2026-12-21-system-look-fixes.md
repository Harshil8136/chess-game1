---
title: "System pages: the look faults of visual run 1"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [packages/screens/src, modules/jobs/src, packages/core-ui/src/theme.css]
---

# System pages: the look faults of visual run 1

Faults from phone pass 3 and the review crew on Status, Usage, Scheduled jobs, Settings,
Features and Alerts.

- **Real state:** a lane with no recent run has grey bars; Usage says "Well inside" only when
  every limit is measured.
- **Fits a phone:** section tabs drop their icons under 26rem; alert segments become four equal
  cells; job, part, section and switch text wraps; settings cells fill their rows; ready sets wrap.
- **Plain words:** the Cloudflare key step hides the technical names under "Where exactly"; a
  flow's cron reads as words; a late job says so once; Off is grey, not amber; no part hue on
  Jobs is amber; a feature's description is never cut mid-sentence.
- **Time:** Alerts use the viewer's zone, else the portal's.

Left as they are: the Jobs and History switch is the kit's section tabs (the owner's segmented
pick of 2026-12-15); the Ask AI head button already has its name and tooltip; each quick switch's
whole row is its 44 px target.

Checked with the visual capture at 390 and 1440 px, light and dark, and the package and template
tests.

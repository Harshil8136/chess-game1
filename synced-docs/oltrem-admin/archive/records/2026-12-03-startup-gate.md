---
title: "The size gate holds startup time and Cloudflare's real limit"
status: record
owner: vendor
last_verified: 2026-12-03
sources: [scripts/lib/size.mjs, size-budget.json, the owner's pick on 2026-12-03]
---

# The size gate holds startup time and Cloudflare's real limit

**Changed.** The `size` gate no longer caps the portal's compressed size. It profiles the Worker's
startup three times with `wrangler check startup`, keeps the fastest, and refuses a Worker slower
than `startupMs` in `size-budget.json` (500 ms) or over 64 MiB uncompressed. The compressed size
is printed only. **Why.** Cloudflare removed the compressed limit (3 MB on the free plan) on
2026-09-04 and now checks only the uncompressed size, 64 MiB on every plan; what a person feels is
the startup, which Cloudflare stops at 1 second. The owner chose this over raising the old cap by
hand for each feature.

**Before → after.**

| | Before | After |
|---|---|---|
| Held | 1,224 KiB compressed, raised by hand | startup ≤ 500 ms; ≤ 64 MiB uncompressed |
| Portal today | 1,219 KiB compressed | 94 ms startup; 3,849 KiB of 65,536 KiB |

**Measured on the way.** Removing the replay player (282 KiB) and the font (62 KiB) from the
bundle did not change startup (six profiles each, 102 to 160 ms with them, 103 to 145 ms without),
so they stay where they are. Loading module code on first use stays dropped for the reason of
2026-11-03: it moves the work into a request's 10 ms. The lever left for growth is building only
the modules a client turns on.

**Checked.** `pnpm verify` (summary in the commit); the gate's tests in `scripts/size.test.mjs`.
No screen changed, so no phone test. Not checked: startup on Cloudflare itself (the profile runs
on this computer, as Cloudflare's own tool says).

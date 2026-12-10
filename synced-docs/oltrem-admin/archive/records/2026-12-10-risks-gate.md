---
title: "The risks gate: AI-written code's usual flaws refused before a push"
status: record
owner: vendor
last_verified: 2026-12-10
sources: [this commit]
---

# The risks gate: AI-written code's usual flaws refused before a push

**Changed.** A new quick gate, `risks` (`scripts/lib/risks.mjs`), refuses 25 patterns that code
written fast with an AI assistant is known to bring in. 18 are hard (any hit refused): code run
from text, `Math.random`, a CORS header open to every site, provider key shapes, request input
in SQL text, unfinished-work markers, chat residue, sales words, a generic error title, debug
output or Node settings in Worker code, a silenced type check, a lint switch-off with no reason,
focused or skipped tests, filler test data, a local secrets file. 7 are held per file to their
count on this day (`config/risk-baseline.json`, 288 older hits): raw HTML writes, swallowed
errors, empty catches, weak assertions, built regular expressions, forced casts, `http://`
addresses. A reviewed line passes with `risk-ok(<rule>): <why>`. New tests pin that no page or
the frame script carries the master key, that a cookie over https is Secure, and that a webhook
receiver answering a redirect is a failed delivery whose new address is never called. The
internal error's title is now "Unexpected error". **Why.** The owner asked that Oltrem never come
close to the flaws found in vibe-coded apps; the daily review crew reads this one list.

**Before → after.** Nothing refused these patterns → every push refuses them in under a second.

**Checked.** `pnpm verify` (summary in the commit). An 18-question security read of the kit found
the app-level flaws (route checks, CSRF, headers, error leaks, redirects, uploads, key hashing,
privilege rules) already guarded; the open ones are in the roadmap's review list.

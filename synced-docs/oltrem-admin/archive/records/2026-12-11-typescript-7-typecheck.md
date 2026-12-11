---
title: "The type check runs on TypeScript 7"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [the commit that adds this record]
---

# The type check runs on TypeScript 7

**Changed.** Every package and module `typecheck` script now runs `scripts/typecheck.mjs`, which starts TypeScript 7.0.2 (the native compiler, catalog entry `typescript7`) by its path on each tsconfig in turn. TypeScript 7 has no programmatic API, so `typescript` 5.9.3 stays for typescript-eslint, `scripts/package.mjs`, the command-line tool's build (now by explicit path) and both templates, whose clients install their own pin. **Why.** The owner approved the trial; the check had to be quicker without loosening it.
**Before → after.** `pnpm typecheck`, median of three runs: 123.4 s before, 33.8 s after (3.7 times faster).
**Same check.** 68 tsconfigs list the same files under both compilers; no option changed. TypeScript 7 found one new error: a route handler in `packages/screens/src/screens.tsx` returned a redirect or a promise; it is now `async`, so it always returns a promise, which Hono awaited anyway.
**Checked.** `pnpm verify`, see the commit. Not checked: a generated client repository's own check (unchanged, still 5.9).

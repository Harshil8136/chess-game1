---
title: "The type check runs on TypeScript 7"
status: record
owner: vendor
last_verified: 2026-12-11
sources: [the commit that adds this record]
---

# The type check runs on TypeScript 7

**Changed.** Each module's `typecheck` script now runs TypeScript 7.0.2 (the native compiler) by path, `node ../../node_modules/typescript7/bin/tsc`, instead of the `tsc` on the path. It is a second catalog entry, `typescript7`, because TypeScript 7 has no programmatic API: typescript-eslint and `scripts/package.mjs` import the library and stay on 5.9.3. **Why.** The owner approved the trial; the check had to be quicker without loosening it.
**Before → after.** `pnpm typecheck`, median of three runs: 12.6 s before, 2.7 s after (4.7 times faster). The `typecheck` gate in `pnpm verify` took 2.4 s.
**Same check.** Same six configurations, same file lists (only the library files' folder differs), no option changed, 0 errors from either compiler. The path is explicit because `typescript7` also links a `tsc` into the root `node_modules/.bin`, which now is TypeScript 7.
**Checked.** `pnpm verify`: 11 gates passed. Not checked: a client repository (this one has no client template).

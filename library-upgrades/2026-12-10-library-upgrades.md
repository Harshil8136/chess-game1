# Library upgrades: what is new, what is safe, what it buys (2026-12-10)

Research only. Nothing was upgraded. Every repository was read at the tip of `main` on
2026-12-10; latest versions come from the npm registry the same day; advisories come from
`npm audit --package-lock-only` on each lockfile. Covers the Madagascar platform repos and the
Oltrem kit and Oltrem Mail in one file.

**The honest headline:** no library in this list publishes a Worker CPU, cold-start or memory
saving for this release window. The one big published number is TypeScript 7 (type checks 8 to
12 times faster), and that speeds up `verify`, not the live sites. Most other value is security
fixes and keeping up with supported lines. Where a project publishes no figure, this page says
"no figure published" instead of guessing.

## 1. Top wins, in order

| # | Upgrade | Where | Why it is worth it | Risk |
|---|---|---|---|---|
| 1 | **vitest 4.1.9 / 4.1.11 → 4.1.12** | cf-admin, cf-astro, cf-backup, cf-vps, cf-email-consumer | Closes 3 moderate advisories in every Madagascar repo (GHSA-82fw-gwwq-j7x9, GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp). Oltrem is already on 4.1.12. | Patch, test tool only. Very low. |
| 2 | **astro 7.3.7 / 7.3.8 → 7.4.13 or later 7.4.x** | cf-astro, cf-graph | Fixes an XSS advisory in dynamic tag names (GHSA-mh32-jxcr-mh9f, fixed after 7.4.4). Adds `astro build --timings`. 7.4.13 answers bad host headers with 400 instead of 500. | Minor. Needs Node 22.22 or newer in Workers Builds. Low. |
| 3 | **TypeScript 5.9.3 → 7.0 for `tsc` only** | cf-email-consumer first, then cf-backup, cf-vps, the Oltrem kit | Published, against TypeScript 6: full type checks **7.7x to 11.9x faster** at default settings (vscode 125.7 s → 10.6 s, sentry 139.8 s → 15.7 s, playwright 12.8 s → 1.47 s), up to 16.7x with 8 checkers, **6 % to 26 % less memory**. Shortens every `verify`. Zero effect on the live Workers (types are erased). | Medium. `astro check` and typescript-eslint do not run on 7.0, so the Astro repos keep 6.x for those (see §4). |
| 4 | **wrangler → 4.17x and workers-types → 5.20261209.x** | every Worker repo | Keeps local dev in step with the runtime; 4.163 or later is needed if `cf` builds are ever used. cf-graph's lock pulls a `ws` below 8.23.0 (high, GHSA-37g9-w4hg-h9qr) through wrangler and miniflare; the other repos already pin `ws` 8.23.1. | Same major. Low. |
| 5 | **dompurify → 3.5.1** | cf-graph, Oltrem Mail (reader bundle is 3.4.17) | Fixes GHSA-hrxw-jjj6-2g2j (high) and GHSA-qm7q-q8h9-jg8q. Neither repo passes `SAFE_FOR_TEMPLATES`, the option the bug needs, so neither is exploitable today; the bump removes the audit flag. | Minor. Very low. |

## 2. Every key library, side by side

Installed is what each lockfile resolves today. "Latest" is the npm `latest` tag on 2026-12-10.

| Library | Installed (repo) | Latest | Type of jump | Published benefit | Verdict |
|---|---|---|---|---|---|
| astro | 7.4.12 (cf-admin), 7.3.7 (cf-astro), 7.3.8 (cf-graph) | 7.5.0 (released today) | minor | 7.4: build timings, separate image services for prerendered and on-demand pages, `notFound()`, experimental parallel prerender. No speed figure published. | Take latest 7.4.x now; wait at least 7 days for 7.5 |
| @astrojs/cloudflare | 14.3.1 (cf-admin), 14.3.4 (cf-astro) | 14.4.11 | minor | Changelog not readable from here; no figure published | Take with Astro, low confidence on content |
| @astrojs/preact | 6.0.5 / 6.0.6 | 6.1.7 | minor | 6.1.0 adds Preact 11 support; 6.1.3 moves rendering into `@astrojs/preact-renderer` | Take with Astro; needs Node 22.23.4 or newer |
| @astrojs/react | 4.4.2 (cf-graph) | 7.1.10 | 3 majors | 7.0 uses the Oxc React plugin; optional React Compiler (client only). No figure published. | Hold; cf-graph gains nothing measurable |
| preact | 10.29.7 (cf-admin), 10.29.8 (cf-astro, cf-backup, cf-vps); **11.0.1 (Oltrem)** | 11.3.0 | major for Madagascar, minor for Oltrem | Hydration 2.0, `ref` as a normal prop. **Measured here:** core gzipped 4,846 B → 4,989 B (+143 B, +3 %); hooks 1,555 B → 1,557 B. No speed figure published. | Oltrem: take 11.3 (minor). Madagascar: plan, not urgent (see §4) |
| vite | 8.3.3 to 8.3.8 | 8.4.2 | minor | `server.fs.strict: 'extended'`, dev-server lock, CSS preload retry. No build-speed figure published. | Safe; take when convenient |
| @cloudflare/vite-plugin | 1.62.2 (cf-vps), 1.63.0 (cf-backup) | 2.0.2 (1.72.1 is latest 1.x) | major | 2.0 stops reading `wrangler.toml/json` and deploys with `cf deploy`, not Wrangler | **Hold 2.0.** Moving to 1.72.1 is safe |
| wrangler | 4.144 to 4.158 | 4.173.0 | same major | Local support for newer runtime features; no deploy-speed figure published | Safe |
| @cloudflare/workers-types | 5.20260804 to 5.20261019 | 5.20261209.1 | types only | Types for newer runtime APIs | Safe; no runtime effect |
| vitest | 4.1.9 to 4.1.12 | 5.1.2 (4.1.12 is latest 4.x) | patch now, major later | 4.1.12: security fixes. 5.x: no speed figure published | Take 4.1.12 now; 5.x later (see §4) |
| @cloudflare/vitest-pool-workers | 0.22.0 (cf-admin), 0.23.0 (cf-astro) | 0.23.0, last released 2026-10-07 | none | Renamed to `@cloudflare/vitest-plugin` (Oltrem already uses it); the old name only accepts Vitest 4 | Switch name before Vitest 5 |
| typescript | 5.9.3 everywhere | 7.0.2 (6.0.3 is latest 6.x) | major | See §1 row 3 | Trial in one plain-TS repo |
| tailwindcss | 4.3.3 | 4.3.5 | patch | Fixes only | Safe |
| @sentry/cloudflare, @sentry/astro | 10.73 to 10.76 | 11.26.0 (10.78.0 is latest 10.x) | major | No bundle-size figure published | **Hold 11.** 10.78.0 is safe |
| @supabase/supabase-js | 2.110.8 (cf-admin) | 2.120.0 | minor | Not checked in detail | Safe-looking; low priority |
| hono | 4.13.16 (Oltrem) | 5.0.1 (5.0.0 out 2026-12-08) | major | Package install size 1.32 MB → 0.71 MB (-46 %), files -45 %, tarball -32 %. That is the download, not the Worker bundle. No runtime figure published. | **Hold** (see §4) |
| lucide-preact | 1.26.0 (Madagascar), 1.60.0 (Oltrem) | 1.89.0 | minor | More icons; tree-shaken, so unused icons cost nothing | Safe |
| esbuild | 0.28.1 / 0.28.2 | 0.28.2 | patch | Fixes only | Safe |
| eslint, typescript-eslint, prettier | 10.8 to 10.13, 8.64 to 8.72, 3.9 | 10.16, 8.x latest, 3.10.2 | minor | Tooling only | Safe |
| mermaid, @xyflow/react, three, puppeteer | 11.17, 12.11, 0.185, 25.16 (cf-graph) | 12.4.1, 13.1.0, 0.187.0, 26.1.0 | majors (three is 0.x) | Release notes not read for this pass | Hold; cf-graph loads them lazily, so they never touch first load |
| @capacitor/* | 8.x (MadagascarChatbot contract app) | 9.1.1 | major | n/a | Hold: needs Node 24, Android Studio 2026.1.4, Gradle 9.8.2, minSdk 26, targetSdk 37, edge-to-edge |

## 3. Advisories open today

From `npm audit --package-lock-only` on each lockfile on 2026-12-10. All counts include dev
tools. Only cf-graph and cf-chatbot show anything above moderate.

| Repo | Moderate | High | Critical | Where they come from | Fix |
|---|---|---|---|---|---|
| cf-admin | 24 | 0 | 0 | vitest/@vitest/mocker, typescript-eslint and eslint (minimatch, glob), fast-uri, the Preact Vite preset's prerender chain (css-what), postcss-selector-parser | vitest 4.1.12, eslint and typescript-eslint latest, astro and integrations latest 7.4.x |
| cf-astro | 28 | 0 | 0 | the same, plus astro itself (GHSA-mh32, GHSA-r3h5), drizzle-kit's old esbuild, the Sentry Vite plugin | astro 7.4.x latest, vitest 4.1.12. GHSA-r3h5 is in `@astrojs/node`, which these sites do not use |
| cf-graph | 4 | 4 | 0 | dompurify, ws through wrangler/miniflare, astro, css-what | dompurify 3.5.1, wrangler latest plus a `ws` 8.23.1 override like the other repos, astro 7.4.x latest |
| cf-backup, cf-vps | 7 | 0 | 0 | vitest, the Preact Vite preset's prerender chain | vitest 4.1.12; the preset chain waits on an upstream release |
| cf-email-consumer | 2 | 0 | 0 | vitest | vitest 4.1.12 |
| cf-chatbot | 23 | 23 | 7 | almost all from `promptfoo`, a dev-only test tool, and its own dependencies; none are in the Worker bundle | The repo is retired; removing promptfoo or archiving the repo clears them. Not worth an upgrade pass |

cf-admin's own audit gate blocks only high and critical advisories in production dependencies,
so none of the moderate ones above fail its `verify`.

## 4. The bigger moves, and why they wait

**Preact 10 → 11 (cf-admin, cf-astro, cf-backup, cf-vps).** Preact 10 has had no release since
10.29.8 on 2026-08-01, so the line is quiet but not broken. Moving brings no measured size or
speed gain (+3 % gzipped core, measured above). It does need: `@astrojs/preact` 6.1 or later,
`preact-render-to-string` 6.8.2 or later, `@preact/signals` 2.11.4 or later (cf-admin pins
2.10.0 today), and code changes for the 11.0 breaking list: ESM only, hooks compare with
`Object.is`, `ref` passed as a prop, `defaultProps` and `px` suffixes moved to `preact/compat`,
`useRef` needs an initial value, `useEffect` clean-up on unmount runs after paint, and a smaller
`JSX` type namespace (source: Preact v11 upgrade guide). Recommendation: do it one repo at a
time, smallest first (cf-vps or cf-backup), when there is a reason to touch the islands anyway.

**TypeScript 7.** Three things to know before trying it. First, it ships no programmatic API
yet, so typescript-eslint and `astro check` keep needing 6.x; the TypeScript team publishes
`@typescript/typescript6` so both can sit side by side (`tsc` runs 7, the tools use 6). Second,
it changes defaults: `strict` on, `module` esnext, `types` empty, `rootDir` `./`, and it refuses
`target: es5`, `baseUrl`, and `node`/`node10` module resolution. Third, 7.0.2 has been out since
2026-07-08, so it is five months mature. Best first candidate: cf-email-consumer (plain
TypeScript, no Astro, few dependencies). The Oltrem kit's long verify is where the time saved
would show most.

**Vitest 5.** No speed figure is published. Breaking changes: `clearMocks` on by default,
`vi.mock` inside a function now throws, unawaited `resolves`/`rejects` fail, config files are no
longer searched in parent folders, `test.sequential` removed. cf-admin and cf-astro first need
the rename from `@cloudflare/vitest-pool-workers` to `@cloudflare/vitest-plugin`, which accepts
Vitest 4 or 5 (Cloudflare ships a codemod for it). Low value; do it only alongside other test
work.

**@cloudflare/vite-plugin 2.0 (cf-backup, cf-vps).** Two days old. It no longer reads
`wrangler.json` and its builds deploy with the new `cf` CLI, not `wrangler deploy`, so it would
change how Workers Builds deploys both consoles. Stay on 1.x (1.72.1) until there is a reason to
move the deploy pipeline.

**Sentry 11 (cf-admin, cf-astro).** No size win published, and three things cut against it:
`sendDefaultPii` is replaced by `dataCollection`, which collects more when left unset (a privacy
review item); cron, email and workflow span names change, so any alert keyed on them breaks; and
the switch back to the old transaction model is an environment variable, which the platform's
no-new-variables rule refuses. Stay on 10.78.0.

**Hono 5 (Oltrem kit).** Two days old, and the kit's own supply-chain rule refuses any version
younger than 7 days anyway. It is ESM only, moves adapters to `@hono/*` packages, makes
`c.req.json()` return `unknown`, and changes signed-cookie signatures (cookies signed by 4.x stop
verifying). The only published gain is a smaller download. Revisit after 5.0.x has a few weeks
of patches.

**Astro 7.5.0.** Released today with no patch yet and no readable release notes from here. Wait
at least a week, then re-check.

## 5. Things outside the libraries that matter more for CPU

No library here claims to cut Worker CPU. Runtime behaviour changes come from each Worker's
`compatibility_date`, not from npm. cf-astro and cf-email-consumer still run on 2025-03-14, and
cf-admin on 2026-03-29. Moving a date is a behaviour change that needs its own testing, so it is
listed here only as a pointer. One date to watch: from **2026-12-22**, `fetch(..., { redirect:
"error" })` becomes the default for Workers on that date or later (Cloudflare changelog).

Node version: Astro 7.5, `@astrojs/preact` 6.1.1 and later, and `@astrojs/react` 7.1.1 and
later need **Node 22.23.4 or newer**. The repos ask Workers Builds for Node `22` (cf-admin,
cf-backup) or `24` (cf-vps); confirm the resolved version before taking those.

## 6. Suggested batches, if and when the owner says go

1. **Quick safety batch, every Madagascar repo:** vitest 4.1.12; tailwind 4.3.5; wrangler and
   workers-types latest; eslint, typescript-eslint and prettier latest; Sentry 10.78.0;
   lucide-preact latest; cf-vps and cf-backup `@cloudflare/vite-plugin` 1.72.1.
2. **Astro batch:** cf-astro, cf-graph and cf-admin to the latest 7.4.x with matching
   `@astrojs/cloudflare` and `@astrojs/preact`; cf-graph also dompurify 3.5.1 and a `ws` override.
3. **Oltrem batch:** preact 11.3.0 and preact-render-to-string 6.8.4; wrangler,
   workers-types and `@cloudflare/vitest-plugin` latest; Oltrem Mail dompurify 3.5.1 (regenerate
   the reader bundle); lucide-preact 1.89.0. All minor or patch.
4. **Trial:** TypeScript 7 for `tsc` in cf-email-consumer, measured before and after.
5. **Later, one at a time:** Preact 11 in the Madagascar repos, Vitest 5, Hono 5, vite-plugin 2.

Each batch would run the repo's full `verify` before its push.

## 7. Sources

- TypeScript 7.0 announcement (benchmarks, defaults, unsupported features):
  <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>
- Preact v11 upgrade guide: <https://preactjs.com/guide/v11/upgrade-guide/>
- Vitest migration guide: <https://vitest.dev/guide/migration>
- Vite 8.4 announcement: <https://vite.dev/blog/announcing-vite8-4>
- Astro 7.3: <https://astro.build/blog/astro-730/>; Astro 7.4 summary:
  <https://alternativeto.net/news/2026/10/astro-7-4-has-arrived-with-build-performance-insights-parallel-prerendering-and-more/>;
  Astro changelog feed: <https://releases.sh/astro/astro-changelog>
- `@astrojs/preact` and `@astrojs/react` changelogs: <https://github.com/withastro/astro/tree/main/packages/integrations>
- Cloudflare Vite plugin v2: <https://developers.cloudflare.com/workers/vite-plugin/v2-beta/>
- Cloudflare Workers changelog (Wrangler, runtime dates, `cf` CLI):
  <https://developers.cloudflare.com/changelog/product/workers/>
- Vitest plugin rename: <https://developers.cloudflare.com/changelog/post/2026-08-19-vitest-plugin/>
- Sentry v10 → v11 migration: <https://docs.sentry.io/platforms/javascript/guides/astro/migration/v10-to-v11/interactive/>
- Hono 5.0.0 release: <https://newreleases.io/project/npm/hono/release/5.0.0>
- Capacitor 9 update guide: <https://capacitorjs.com/docs/next/updating/9-0>
- DOMPurify advisory: <https://osv.dev/vulnerability/GHSA-hrxw-jjj6-2g2j>
- Versions and release dates: the npm registry, 2026-12-10. Advisories: `npm audit
  --package-lock-only`, 2026-12-10. Preact sizes: `dist/preact.mjs` and `hooks/dist/hooks.mjs`
  from the published tarballs, `gzip -9`.

**Not checked in this pass:** release notes for mermaid 12, @xyflow/react 13, three 0.187,
puppeteer 26, supabase-js 2.111 to 2.120, `@astrojs/cloudflare` 14.4 and Astro 7.5; no build
was run with any new version, so no build-time or bundle number here was measured on these
repositories except the Preact tarball sizes.

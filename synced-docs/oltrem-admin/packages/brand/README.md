# @oltrem/brand

The brand CDN: one Worker in the Vendor's account serving the logo kit (R2 `oltrem-brand`,
`kits/v1/`) and each portal's chosen logo and colours. Routes and caching are atop
`src/index.ts`; a change is signed with `BRAND_WRITE_KEY`. A portal (its host) shows its own
choice, else Oltrem's, else concept 47, and sees a change in 5 minutes.

**Adding a logo.** `src/kit.ts` owns the kit: `VARIANTS` (every file: required or recommended,
size, use) and `conceptOf` (the manifest entry: `id`, `name`, `family`, `dir`, `files`,
`colors` light to deep, `theme` and the rest). Add the folder and entry, run `node scripts/kit.mjs check <kit>` until every concept shows ✓, then
`node scripts/kit.mjs stage <kit> <out>` for the upload; a changed file needs a new
`kitVersion`. Icons later: `icons/v1/`, 24 px grid, 2 px line, round, `currentColor`.

**The portal.** `settings.brand_cdn` (the fleet fills it) and `packages/screens/src/brand.ts`.
Branding (own sidebar row) exists only where `settings.brand_key` is set: the Vendor's portal.

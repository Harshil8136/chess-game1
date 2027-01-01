# oltrem-demo

The public demo portal: the client template's Worker, unchanged, anew in one Durable Object for each
visitor, on a sample company in memory. No sign-in, database, key or sending. Each file says its part.

A visitor's changes are kept two hours; a new release starts everybody again. `src/door.ts` holds the
day's limits. They bound the copies: a refused request still counts to the account's
daily ones, so its zone checks for robots first (rule `oltrem_demo_check`). A push to `main` deploys it (Workers Builds).
`node scripts/sample.mjs` takes a sample company from a local portal;
`company/` adds a year of work to it at each build, and the files its bucket reads (`src/outside.ts`: website visits).

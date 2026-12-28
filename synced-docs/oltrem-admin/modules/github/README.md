# @oltrem/github

What production runs (plan 4.4): the kit version and build, each release and what it brought, and a
check on Status that says when production is behind the code; on the Vendor's test portal, every
client's portal too. The Vendor's page (`github.read`). There is no GitHub token (plan 9.2): the deploy workflow reports each run on main into the portal's
database with `oltrem github report` (`@oltrem/cli`) and its Cloudflare deploy token.

## Using it

```ts
import { createGithub } from '@oltrem/github';

const github = createGithub<Env>({ bindings: (env) => ({ db: env.DB }) });
```

Mount `github.module` beside the IAM module. The client's deploy workflow ends with the report,
on main, whatever happened before it:

```yaml
- name: Report this run to the portal (main only)
  if: always() && github.ref == 'refs/heads/main'
  continue-on-error: true
  run: pnpm exec oltrem github report --outcome ${{ job.status }}
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

## What a report holds

One row per run attempt in `github_runs`: the repository, the commit, the branch, the outcome
(`success`, `failure` or `cancelled`), the kit version installed (that of `@oltrem/core-http`), the
newest published, the link to the run, and when it was reported. A version the run
could not learn is kept as unknown, never guessed; the same attempt again replaces its row.
`npm run deploy` and the fleet write the same row after their health check: the ref is
`npm run deploy` or `fleet`, with no repository or link.

**What is new**: with a release the fleet keeps the kit's release notes (`.changeset/`) the portal
had not had, less the sentences that name code, in `oltrem_meta` (`release_notes:<run>`, the last 60
releases); a portal's first release only marks the notes as had (`release_notes_seen`).

## Routes

Under `/api/github`, through the IAM module's sessions and check.

| Route | Capability | What it does |
|---|---|---|
| `GET /status` | `github.read` | What production runs (the newest run that deployed), the newest run, the newest published kit version, and whether it is newer |
| `GET /runs` | `github.read` | The newest runs (30; `limit` up to 120) |
| `GET /runs/:id` | `github.read` | One run and its `notes` |
| `GET /home` | `github.read` | The Home card |
| `GET /release` | `github.read` | `link`, `auto`, `askedAt`, `nextAt` |
| `POST /release` | `github.release.run` | Release now (fleet.md); Vendor only, audited |

## Health

`github.deploy`, in the `release` lane: **fail** when the newest run did not succeed, with the
run's link (fleet: its build log); **warn** when a newer kit is
published than production runs, and before any run is reported; **ok** otherwise, with the kit
version and the commit. A newer kit says how it arrives: the fleet, or
`pnpm exec oltrem upgrade` and `npm run deploy` in a repository kept out of it.

`github.release` calls the fleet's build every 6 hours (setting `github.auto_release`).
The build's link rests sealed (`github.fleet_hook`); the plain row the fleet hands it over in goes at the next run, once the sealed one opens.

Reports older than a year (`RUNS_KEPT_DAYS`) go to the log archive, never the newest
of a repository.

## Not here yet

- The docs mirror's status.
- The newest kit: the public registry does not hold it, so a run records unknown.

## The table

`github_runs` (migration `0013_github.sql`), as above, with an index on `reported_at`. The
module's errors are `KIT-E-1701` to `KIT-E-1703`.

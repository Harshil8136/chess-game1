# @oltrem/github

The client's repository as the portal sees it (plan 4.4): the kit version production runs,
whether a newer one is published, the last deploy and its outcome, and a check on Status that says
when production is behind the code; on the Vendor's test portal, every client's portal too. There is
no GitHub token anywhere (plan 9.2): the deploy workflow reports each run on main into the portal's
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
`npm run deploy` or `fleet`, the repository and link are empty, the commit is the repository's
(empty for the fleet), and the registry is not asked.

## Routes

Under `/api/github`, through the IAM module's sessions and check.

| Route | Capability | What it does |
|---|---|---|
| `GET /status` | `github.read` | What production runs (the newest run that deployed: its kit version, commit and link), the newest run whatever its outcome, the newest published kit version, and whether it is newer |
| `GET /runs` | `github.read` | The newest thirty runs, with their outcome and link |
| `GET /home` | `github.read` | The Home card: the kit version production runs, and whether the last deploy went live or a newer kit is out |
| `GET /clients` | `github.clients.read` | Client portals (`/portals`): every client, the worst first, with why; Vendor only |
| `GET /release` | `github.read` | `link`, `auto`, `askedAt` |
| `POST /release` | `github.release.run` | Release now (fleet.md); Vendor only, audited |

## Health

`github.deploy`, in the `release` lane: **fail** when the newest run did not succeed, since
production may be behind, with the run's link (fleet: its build log); **warn** when a newer kit is
published than production runs, and before any run is reported; **ok** otherwise, with the kit
version and the commit (or how it was put up). A newer kit says how it arrives: the fleet, or
`pnpm exec oltrem upgrade` and `npm run deploy` in a repository kept out of it.

`github.release` calls the fleet's build every 6 hours (setting `github.auto_release`).

`github.clients` runs while `github.client_watch` is on, which the fleet does in the Vendor's test
portal: every 15 minutes it asks 20 clients' `/healthz` whether they answer (down after two misses; one
behind a sign-in page is not judged) and raises each problem once: no answer or email not sending (critical),
a failed update (warning). An alert closes when its problem ends. Email and updates are as the last fleet run read them. The daily job `github.prune` removes reports older than a year (`RUNS_KEPT_DAYS`), never the newest
of a repository.

## Not here yet

- The docs mirror's status, for a client that keeps a mirror.
- The newest kit: a run asks the public npm registry for a package the kit does not publish there,
  so it records unknown ([the codebase review](https://github.com/Harshil8136/oltrem-docs/blob/main/records/2026-11-20-codebase-review.md)).

## The table

`github_runs` (migration `0013_github.sql`), as above, with an index on `reported_at`. The
module's errors are `KIT-E-1701` and `KIT-E-1702`.

## Tests

Inside the Workers runtime against the real migration: the reports and their check
(`github.test.ts`), Release now, and the clients' page and alerts (`clients.test.ts`).

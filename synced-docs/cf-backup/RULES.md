# cf-backup — Rules

The plan of record is cf-admin `documentation/program/cf-backup/` (also on the public docs
mirror; local copies in `docs/reference/plan-of-record/`). Where this file and the plan
disagree, the plan wins and this file is the bug. Plan doc 12 §7 describes key 4 as built
(the `VAULT_DB` Hyperdrive binding, rule 3) since 2026-09-24.

1. **No public surface, ever.** No route, custom domain, `workers.dev` or preview URL.
   `test/public-surface.test.ts` and `test/build-output.test.ts` enforce it in the Worker's
   configuration; the dashboard side (preview builds off; no Version, Preview or Deployment
   URLs) is checked at deploy time (plan Task B6). The only way in is cf-admin's `BACKUP`
   service binding to this Worker (plan doc 01 §4; doc 02 §4 explains why the binding is
   the trust).
2. **No actor, nothing.** The Worker answers two path families and 404s everything else:
   - `/dashboard/backup/app/` — the console and its API (`…/app/api/`). Every request needs
     a valid `x-backup-actor` header (`v: 1`) from cf-admin's gateway. A bad header is 400
     `bad_actor` and an unknown version 409 `actor_version_mismatch`; cf-backup never answers
     401.
   - `/internal/*` — accepts only cf-admin's `backup-tick` system actor.

   Once the owner sets `CONSOLE_SIGNING_KEY` on this Worker (rule 3), an actor header on
   either path counts only with cf-admin's `x-backup-signature`: an HMAC-SHA256 over the
   method, the path and query, and the `x-backup-actor`, `x-backup-target` and
   `x-backup-request-id` headers (not the body), stamped within 60 seconds of this Worker's
   clock. Anything else is 400 `bad_signature` (`src/gateway/signature.ts`, plan doc 02 §4).

   The address bar shows `/dashboard/backup/<section>`; cf-admin frames
   `/dashboard/backup/app/<section>`, and the `/app` path is never shown. The local dev
   Owner exists only in `vite dev` on `localhost`.
3. **Keys:** four, none in cf-admin (plan doc 12):
   - `CLOUDFLARE_API_TOKEN` and `SUPABASE_DB_URL`: GitHub secrets, for the runner;
   - `GITHUB_APP_PRIVATE_KEY`: a Worker secret;
   - the Vault login: it lives in the Hyperdrive config `cf-backup-vault`, which the Worker
     reads through its `VAULT_DB` binding with `pg`. Since 2026-09-24 there is no
     `SUPABASE_KEYS_URL` secret and no postgres.js.

   Backups are encrypted with `age` (X25519). The runner holds only the public recipient
   (`BACKUP_AGE_RECIPIENT`, a repository variable); the private keys live in Supabase Vault
   and are revealed only to the Owner or Vendor. Never commit a secret, a `.pem` or
   `.dev.vars`. Enter secrets only at the `gh secret set` / `wrangler secret put` prompts or
   through `scripts/setup/owner-secrets.mjs`. `PERSONAL_PAT` (rule 9) is not a backup key
   and is not one of the four.

   Two optional Supabase access tokens, both named `SUPABASE_ACCESS_TOKEN`, choose and reach
   the databases a backup covers (the owner's decision of 2026-10-07; plan doc 12). Neither
   is a backup key, and without either the live project and the D1 databases are backed up
   as before:
   - the Worker secret lists the account's Supabase projects for Settings → Databases and
     Run now, and reads each running project's size and counts with a read-only query;
   - the GitHub secret lets the backup engine sign in to another Supabase project with a
     temporary read-only login. A token that can also reach the live project is allowed
     (the owner's decision of 2026-10-07): each run warns, and the GitHub copy is deleted
     once no other project needs backing up. A project that holds the backup key schema is
     still refused.

   One optional Worker secret, `CONSOLE_SIGNING_KEY` (the owner's yes of 2026-10-15, cf-admin
   permissions item #33; plan doc 12 §7b), holds the same value as cf-admin's and lets this
   Worker check that a request was signed by cf-admin (rule 2). It is not a backup key, and it
   is not in `secrets.required`: without it the Worker trusts the binding, as before.
4. **Dependencies are a whitelist.** `package.json` is the approved list, with exact pins.
   A new package needs the owner's approval first (plan doc 01 §6).
   Since 2026-11-19 `packageManager` pins npm 12, which Workers Builds installs before
   `npm ci`, and npm 12 runs no dependency's install script unless `allowScripts` in
   `package.json` allows it: `esbuild` and `workerd` are denied (their binaries come from
   platform packages). `.npmrc` sets `min-release-age=7`, so `npm install` only picks
   versions public for 7 days.
   Since 2026-12-11 `npm run typecheck` runs TypeScript 7 (the native compiler), installed
   under the alias `typescript7` (owner-approved trial). `typescript` 5.9.3 stays for any tool
   that imports it as a library, because TypeScript 7 ships no programmatic API.
5. **`npm run verify` before every push.** Workers Builds runs the same command as its
   build step, before it deploys; a red verify is a blocked deploy. In the workspace
   checkout, also run `python .agents/scripts/checklist.py cf-backup --skip-runtime` from
   the workspace root.
6. **Deploy order:** cf-backup first, cf-admin second; roll back in reverse.
7. **Shared infrastructure rules still apply:** cf-backup runs no migrations and registers
   no Cloudflare cron triggers. Its one table, `backup_runs`, is created by cf-admin
   migration `0057` (design D-1). Its settings are `admin_portal_settings` rows with the
   `backup:` prefix (cf-admin RULESAd RULE #0.6–#0.9). The schedule rides cf-admin's
   `backup-tick` job (since 2026-10-04 it calls only when the last tick's `nextTickAt` says
   there is work, at least hourly: design C3, Contract A): from `docs/remediation/13` B3 it
   dispatches the backup engine, `secondary-pipeline.yml`, on the days and at the time
   Settings → Schedule names (09:17 UTC unless changed there). The workflow's own `schedule:`
   line (11:41 UTC on Sundays and Wednesdays, the backup days: owner, 2026-11-20, to spend no
   GitHub minutes on the other days) is the fallback. It stands down once a run has succeeded that UTC
   day (RD-12, permanent), and on a day the schedule names no backup for or whose run was
   skipped (the schedule guard, `scripts/secondary-pipeline/schedule-guard.ts`; any doubt backs
   up). A scheduled backup that fails, is lost or cannot start gets one automatic second try
   30 minutes after it ended, and its alert waits for that try: only a second try that fails
   too, or one that could not start within 6 hours, alerts (`src/tick/retry.ts`, the owner's
   decision of 2026-10-25). `db-backup.yml` keeps its fallback line until B5 deletes it, and
   is disabled on GitHub (D-4, D-5, RD-5). `tick-deadman.yml` (on the same two days since
   2026-11-20) fails when the tick has stopped, so GitHub's own
   failed-workflow email warns through a path the tick does not own. cf-backup sends no mail
   itself: its alerts leave through that job and cf-admin's `EMAIL_QUEUE` (D-11), each with
   the layout of its email (`src/notify/alert-mail.ts`), which cf-admin renders on the portal's
   own email design. When Settings → Schedule names a day outside the two crons, Health's
   `schedule.next` check warns: add the day to both crons and `FALLBACK_CRON_UTC`, or move it.
8. **Standalone repo.** Do not add cf-backup to the workspace root's npm `workspaces`;
   it must build from a clean clone.
9. **The public docs mirror publishes an allow-list, nothing else.**
   `.github/workflows/sync-docs.yml` copies to `Harshil8136/chess-game1`
   (`synced-docs/cf-backup/`) only the files named in `PUBLISHED_DOCS`
   (`scripts/backup/lib/docs-mirror.ts`): `README.md`, this file, `main.md`,
   `docs/RESTORE.md`, `docs/DIAGNOSTICS-PREFLIGHT-STORAGE.md`, the generated permissions map
   `docs/reference/PERMISSIONS.md` (since 2026-10-16) and the remediation program in
   `docs/remediation/` (`README.md` and `01` to `13`).
   - Every other file is private until it is added to that list in a reviewed commit. The
     list says why the rest stays private: `docs/OWNER-SETUP.md` names live account
     identifiers.
   - In a published file, write secret names only. Never a value, an account, project,
     database or certificate id, or a personal email address.
   - `npm run verify` and the workflow both refuse the whole sync when a published file
     holds one of those shapes. Nothing is redacted.
   - Publishing cannot be undone: the mirror's history keeps every copy, so a leak means
     rotating the credential, not editing the file.
   - The workflow's one secret, `PERSONAL_PAT`, must be a fine-grained token with Contents
     read and write on the mirror repository only. It reaches one step of our own shell,
     on `main`, and never an action.
10. **Real data only.** A production build shows only what a real source returns, with its
    provenance:
    - the `backup_runs` row;
    - R2 run evidence;
    - a settings row;
    - GitHub's API (the run report reads the job log);
    - a live read (Usage shows cf-backup's own readings, each with its scope and age).

    Otherwise it shows "not available" with the server's reason. Simulated data exists
    only in `vite dev` on `localhost`, and the build tests prove it absent.
11. **Every response** carries `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options:
    nosniff`, `Referrer-Policy: same-origin`, `no-transform` in `Cache-Control` and, outside
    dev, the CSP. API answers are `no-store`, and `Set-Cookie` is always stripped.
12. **Who may do what is decided here, on every request.** Every API route declares one
    capability from the closed catalog in `src/access/catalog.ts`; an unknown id, a system
    actor or a missing capability gets a 403 in plain words. The floors (key status, rotate,
    reveal and re-key; downloading a run's encrypted data; deleting old runs; changing
    access; running and configuring restore tests) belong to Owner and Vendor support only:
    no role setting, personal grant or power given for a while can pass one on, and changing
    that is a code change the owner approves (OD-27). The full model is plan doc 13; the
    generated map of every capability, default and route is `docs/reference/PERMISSIONS.md`.

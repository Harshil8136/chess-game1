---
title: "Deploying cf-vps"
status: active
audience: [operator, ai, technical]
last_verified: 2026-10-17
verified_against: [code]
owner: harshil
related_code: [package.json, scripts/deploy-agent.mjs, host/push.sh, host/60-agent/apply.sh, host/66-jobs/apply.sh, wrangler.json, scripts/setup]
related_docs: [HOST-MODULES.md, ../architecture/OVERVIEW.md, ../security/PERMISSIONS.md]
tags: [operations, deploy, rollback, workers-builds]
---

# Deploying cf-vps

> **TL;DR (non-technical):** cf-vps has three parts that deploy three different ways: the
> private Worker deploys itself when code is pushed to `main`; the host agent is installed
> with one command that rolls itself back if the new version does not start; and the
> server's own configuration is applied one small step at a time. When a change spans parts,
> the server side usually goes first; when the server starts to require something only a
> newer Worker sends, the Worker goes first.

## The three parts

| Part | How it deploys | Checked by | Rollback |
|---|---|---|---|
| Worker and console UI | Push to `main`; Workers Builds runs the build and deploy | `npm run verify` as the build command | Roll the Worker back to the previous version in Cloudflare, or revert and push |
| Host agent (`agent/`) | `npm run agent:deploy` from a developer machine | A health check on the new release | Automatic on a failed health check; `60-agent apply.sh rollback` by hand |
| Host modules (`host/NN-*`) | `bash host/push.sh`, then one `apply.sh <step>` at a time | The module's `test` step where it has one | Re-apply the previous version of the module from git; no automatic rollback |

## Order for a change that spans parts

1. **cf-admin first** if the change adds an action id. cf-admin's activity log names each
   action from a closed list. A change with a name it does not know is still recorded, but as
   an "unrecognised action" under a general verb, with a warning to Sentry, so it must know a new
   one before the console offers it.
2. **Agent**, so it can answer a new route before anything asks for it.
3. **Host modules**, when the change needs new units, scripts or config.
4. **Worker**, by pushing to `main`.

A new server job (`host/66-jobs`) follows the same order, with its steps in this sequence:
`install` (files only, nothing runs yet), `image` (builds what the manifest names
`localhost/…`), then each of its secrets with `scripts/setup/job-secret.mjs`, then `enable`
(switches the timers on). `test` runs each job once and proves the console's controls on the
`selftest` job. Doing `enable` before the image and the secrets exist makes the first run fail
for a reason the Jobs page then shows ([JOBS](../features/JOBS.md)). Applying the module again
never undoes the console: a paused or blocked job keeps its timer off, and limits and schedules
set from the console stay.

**The exception: the Worker first.** When the agent starts to require something that only a
newer Worker sends, the Worker goes first and the agent after it. Since 2026-10-15 the agent
requires the sign-in time (`s`) in the signed actor for every change that needs a fresh
sign-in ([PERMISSIONS](../security/PERMISSIONS.md#fresh-sign-in)). A Worker older than that
does not send it, so behind one the new agent refuses the admin terminal, a reboot, installing
updates, stopping a service, deleting files or logs, retention changes and restore tests, and
says the console is older than the agent. Push first, wait for the Workers Builds check on the
commit to pass, then run `npm run agent:deploy`. Rolling the Worker back past such a change
means rolling the agent back too (`60-agent apply.sh rollback`, under
[The agent](#the-agent)). An agent older than the Worker simply ignores the field.

The route table in `contract/capabilities.ts` is shared. The Worker refuses a route that is not
in its copy, and the agent answers 404 for one that is not in its own, so a Worker newer than
the agent shows errors on new pages; an agent newer than the Worker shows nothing. The console
compares the table's fingerprint (`ROUTE_TABLE_ID`) with the Worker's and says when they differ.

## The Worker

- `main` is `src/worker.ts`; static assets are the built console (`vite build`). `npm run build`
  first packs every app the console can install (`scripts/pack-releases.mjs`: today only the
  WhatsApp lab, from `apps/whatsapp-lab/`) into `public/_releases/`, so a push to `main` that
  changes the lab ships its package with the Worker, and the Apps page offers **Install** for it
  ([ACTIONS](../features/ACTIONS.md#installing-an-update-apprelease-2026-11-07)). Nothing more
  goes to the server by hand for a lab update.
- Workers Builds settings: root `/`, branch `main`, build command `npm run verify`, deploy
  command `npx wrangler deploy`. A push therefore runs the tests, then deploys.
- `npm run verify` runs, in order: `typecheck` (Worker, Node tests, UI, agent, agent tests),
  `types:check` (`wrangler types --check`), `test` (unit and agent projects), `build`,
  `test:build` (the built output, including that no dev-only code remains), and `audit`
  (`scripts/audit-gate.mjs`: `npm audit --audit-level=high`, less the advisories listed in
  `.audit-exceptions.json`). Run it locally before every push.
- A new advisory turns `audit` red with no code change (it did on 2026-10-06), and then every
  push is refused until it is fixed. When the direct packages do not carry the fixed version
  yet, pin it under `overrides` in `package.json` and remove the pin once they do. Never lower
  the audit level, and never take `npm audit fix --force` when it offers a downgrade. Current
  pins: `sharp` 0.35.5, which miniflare (under wrangler and the Vite plugin) still holds at
  0.35.4 (GHSA-wq5f-xc86-pv6w); `ws` 8.23.1 (since 2026-12-04), which the Vite plugin and
  miniflare hold at 8.21.0 (GHSA-37g9-w4hg-h9qr).
- When no fixed version exists at all, the owner may allow a dated exception: an entry in
  `.audit-exceptions.json` naming the one advisory by its GHSA id, with evidence someone can
  re-check and an expiry date. An expired entry turns `audit` red again, and a different
  advisory is never excused (`test/audit-gate.test.ts`). No exception is open: the
  picomatch entry (GHSA-fc5q-39xc-vjpf, the owner's choice of 2026-11-18) was removed on
  2026-12-04, once `npm audit` stopped reporting it for the installed picomatch.
- Bindings: the shared D1 database (`DB`), the VPC service binding to the server, the assets binding.
  The required secret `VPS_SIGNING_KEY` must exist or `wrangler deploy` is refused. The
  optional secret `CONSOLE_SIGNING_KEY` is not required, so a deploy never waits for it.
- The build token needs permission to edit Worker scripts, read D1 and bind to the
  connectivity directory. Build secrets are visible to install scripts, so keep none there.
- npm is pinned and install scripts are off (2026-11-19,
  [record](../records/2026-11-19-npm-12-and-workers-issues.md)). `"packageManager":
  "npm@12.2.2"` in `package.json` makes Workers Builds install npm 12 before `npm ci` (its
  default npm 10 runs every dependency's install script). npm 12 runs one only when
  `allowScripts` in `package.json` allows it; `esbuild` and `workerd` are denied, since their
  binaries come from platform packages and verify passes without the scripts. A new dependency
  with a script is skipped with a warning until `npm install-scripts approve <name>`.
  `.npmrc` sets `min-release-age=7` for `npm install` and `npm update`; `npm ci` installs the
  lockfile as it is. npm 12 needs Node 22.22.2 or later; `.nvmrc` asks for 24.
- Workers Issues is on (`observability.issues` in `wrangler.json`): Cloudflare groups the
  Worker's uncaught exceptions, failed invocations, 5xx answers and `console.error` lines on
  its **Issues** tab, free during the beta. A deploy without the line switches it off.
- The Worker has no public route. After a deploy, check the console through the portal.

## The agent

`npm run agent:deploy [-- <ssh-host>]` (`scripts/deploy-agent.mjs`):

1. Builds the agent with `tsc` from the `typescript` 5.x package (the type check, `npm run typecheck`, runs TypeScript 7, installed as `typescript7`; `typescript` stays 5.x because TypeScript 7 has no programmatic API for the tools that import it) and writes `VERSION` (`<git sha>[-dirty]-<timestamp>`).
2. Packs a tarball and copies it with `host/lib`, `00-baseline`, `30-node` and `60-agent` to a
   temporary folder on the server over SSH.
3. Runs `60-agent apply.sh install <tarball> <version>` as root. It unpacks the release
   outside the audited folder, renames it into `/opt/vps/agent/releases/<version>`, switches
   the `current` link, restarts the agent and polls the health endpoint (up to 20 tries, half
   a second apart). On failure it switches back to the previous release, removes the bad one
   and exits non-zero. It keeps the newest five releases.

### From a phone

With no computer at hand, the same `install` runs from the console itself:

1. Someone with the repository runs `npm run agent:deploy -- --bundle`. It builds and packs as
   above, then packs `host/lib`, `00-baseline`, `30-node`, `60-agent` and the release into one
   file, `agent/pkg/vps-host-<version>.tgz`, and prints its SHA-256 and the install command.
2. Upload the file on the Files page to `/srv/share`.
3. Open the Terminal as `vps-admin`. Check the file: `sudo sha256sum /srv/share/vps-host-<version>.tgz`
   must print the same sum. It needs `sudo` because an upload is saved readable by the agent
   only (`0600`, the agent's `UMask=0077`); without it the answer is "Permission denied".
4. Unpack it where only root can write: `sudo tar --no-same-owner -xzf
   /srv/share/vps-host-<version>.tgz -C /root`.
5. Run the printed command, which starts `install` as its own systemd unit:
   `sudo systemd-run --unit=vps-agent-install --collect bash /root/vps-host-<version>/60-agent/apply.sh install …`.
   The restart ends every terminal session, the one that started it included; the unit
   carries on without it, and still rolls back on a failed health check.
6. Open the Terminal again and check: `sudo bash /root/vps-host-<version>/60-agent/apply.sh status`.
   The install's own output: `sudo journalctl -u vps-agent-install --no-pager`.

Manual rollback: `sudo bash /tmp/vps-host/60-agent/apply.sh rollback` switches to the newest
release other than the current one, and refuses if that one fails its health check. Use
`status` to see the current release. `npm run test:host` runs the module's checks, including
rollback safety. The agent's public keys (`worker-signing.pub`) are installed by the `keys`
step, not by an agent release.

The unit file is not part of a release either. `60-agent apply.sh unit` installs it and
reloads systemd, but the running agent keeps its old settings until it restarts. When an
agent release needs a unit change (for example the `StateDirectory` the metrics history writes
to), apply `unit` first, then deploy the agent, whose install restarts it.

## Host modules

```
bash host/push.sh                                       # copy host/ (without .md files) to the server
sudo bash /tmp/vps-host/<module>/apply.sh <step>        # on the server, one step at a time
```

Every step is idempotent and reads `host/lib/install.sh`, which does not rewrite an unchanged
file, so a re-run raises no audit alert. Run one step, read the output, then the next. Destructive
steps run alone. A first-time build follows the numbering of [HOST-MODULES](HOST-MODULES.md):
baseline, firewall, audit, log shipping, Node, tunnel, Podman, nginx, PostgreSQL, agent,
actions, jobs, integrity, probes, terminal. The firewall step skips rules for a user that does not
exist yet (the tunnel and agent users) and says so; apply it again after those modules. The
terminal goes last because its `sshd` step moves sshd to loopback: by then SSH must already
reach the server through the tunnel.

After the audit rules are locked, new rules load only at boot; follow the runbook for that
(private: `runbooks/audit-rule-change.md`).

### Host modules from a phone

With no computer at hand, someone with the repository packs the modules a change needs, from a
commit on `main`, and prints the file's SHA-256:

```
git archive --prefix=vps-host-<commit>/ -o vps-host-<commit>.tgz <commit>:host lib <module> ...
sha256sum vps-host-<commit>.tgz
```

Then, in the console:

1. Upload the file on the Files page to `/srv/share`.
2. Open the Terminal as `vps-admin` and check it: `sha256sum /srv/share/vps-host-<commit>.tgz`
   must print the same sum.
3. Unpack it where only root can write:
   `sudo tar --no-same-owner -xzf /srv/share/vps-host-<commit>.tgz -C /root`.
4. Run one step at a time, reading each output first:
   `sudo bash /root/vps-host-<commit>/<module>/apply.sh <step>`.

A step that restarts sshd (`80-terminal sshd`) does not end the open terminal: sessions survive
the restart.

## Secrets and keys

| Secret | Where it lives | Made by |
|---|---|---|
| Worker signing key (private) | The Worker secret `VPS_SIGNING_KEY` | `scripts/setup/signing-key.mjs`; the public half is committed to `host/60-agent/files/etc/vps/` |
| Console signing key (optional) | The Worker secret `CONSOLE_SIGNING_KEY`, the same value as cf-admin's | The owner, in the Cloudflare dashboard (Settings → Variables and Secrets → Add → Secret), on cf-admin first. It lets the Worker check that cf-admin signed the identity headers ([OVERVIEW](../architecture/OVERVIEW.md#trust-boundaries)) |
| Tunnel connector token | The server only | `scripts/setup/tunnel-token.mjs` |
| R2 upload key pair | The server only, as systemd credentials | `scripts/setup/r2-audit-creds.mjs` |
| A job's own secrets | The server only, as the systemd credential `job-<job>.<ENV_NAME>` | `scripts/setup/job-secret.mjs <job> <NAME>` (typed at a prompt, never echoed) |
| The restore test's lab key | The server only, as the systemd credential `job-restore_test.LAB_KEY`; its public half in `/etc/vps/jobs/` | `scripts/setup/lab-key.mjs`, which makes the pair on the server so no person sees the private half ([RESTORE-TESTS](../features/RESTORE-TESTS.md#the-lab-key)) |

These scripts print no secret. Rotation steps are in the private runbook `key-rotation.md`.

## Local development

`npm run dev` opens an SSH forward to the agent and serves the console locally with a dev
key limited to reads. A preview started before a route existed will show errors on it;
restart it.

## Related

- [HOST-MODULES](HOST-MODULES.md): every module and its steps.
- [OVERVIEW](../architecture/OVERVIEW.md): how the parts connect.
- Private, in the repository only: `documentation/operations/OWNER-SETUP.md` for the steps only
  the owner can do, and `documentation/program/HANDOFF.md` for the current state.

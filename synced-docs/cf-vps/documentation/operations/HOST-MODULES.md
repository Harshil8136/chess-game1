---
title: "Host Modules"
status: active
audience: [operator, ai, technical]
last_verified: 2026-10-17
verified_against: [code]
owner: harshil
related_code: [host, host/push.sh, host/lib/install.sh]
related_docs: [DEPLOY.md, ../security/AUDIT-PIPELINE.md, ../features/ACTIONS.md, ../features/JOBS.md, ../features/RESTORE-TESTS.md, ../architecture/OVERVIEW.md]
tags: [operations, host, modules, apply]
---

# Host Modules

> **TL;DR (non-technical):** Everything installed or configured on the server is kept as
> code in the `host/` folder, in numbered modules. Each module is applied one small step at a
> time and can be re-run safely. The server can be rebuilt from these files.

## How a module works

- `host/NN-name/apply.sh <step>` is the entry point; `files/` mirrors the target paths on the
  server. Run as root from the pushed copy: `sudo bash /tmp/vps-host/<module>/apply.sh <step>`
  after `bash host/push.sh`.
- Steps are idempotent. They source `host/lib/install.sh`, which skips unchanged files so a
  re-run does not raise an audit alert.
- An unknown step exits with status 2 and the usage line. Run one step, read it, then run the next.
- Many modules have a `test` step; `host/lib/test.sh` tests the shared install helper itself.
- Numbers set the order of first use. Gaps leave room for later modules.

## Modules and steps

| Module | Purpose | Steps |
|---|---|---|
| `00-baseline` | Safety baseline: accounts and the SSH group, a break-glass account, GRUB menu for serial recovery, rpcbind masked, base tools, folder layout, four resource slices, hardened `sshd`, log rotation, removal of the legacy shared key. `slim` purges what a cloud VM never uses (a mail server that listened on port 25, firmware, disk and modem daemons, VMware tools) and leaves Oracle's agents alone. `tidy` is housekeeping you can rerun: the apt cache, old snap revisions, and upgrade leftovers in `/etc`, except in the paths that alert | `accounts`, `grub`, `rpcbind`, `tools`, `layout`, `slices`, `keys <file>`, `sshd`, `logrotate`, `lock-legacy`, `slim`, `tidy` |
| `15-firewall` | Loopback owner-match rules so only named service users reach local ports; the provider's own rules are left untouched | `apply`, `status`, `test` |
| `20-audit` | The forensic recording layer: audit disk image, journald limits, auditd rules, Laurel, process accounting, sudo I/O, per-login session record, terminal recording (tlog), retention table and nightly maintenance, rule lock | `fs`, `journald`, `auditd`, `laurel`, `acct`, `sudo`, `session`, `tools`, `tlog-install`, `tlog-testuser`, `tlog-enable-ubuntu`, `tlog-disable-ubuntu`, `lock`, `status`, `test` |
| `25-logship` | Vector (normalise, route, redact), the R2 outbox uploader and the heartbeat | `vector`, `upload`, `heartbeat`, `status`, `test` |
| `30-node` | Node 24 from the vendor's signed apt repository (key fingerprint checked), plus automatic patch updates of that major only | `install` (includes `autoupdate`), `autoupdate` |
| `40-tunnel` | `cloudflared` as its own user over QUIC; the connector token is stored first by `scripts/setup/tunnel-token.mjs`. It never updates itself (`--no-autoupdate`, and unattended-upgrades leaves `pkg.cloudflare.com` out): upgrade it with [the cloudflared runbook](../runbooks/cloudflared-upgrade.md) | `install`, `start`, `status` |
| `50-podman` | Rootful Podman with Quadlet for apps and app groups (a pod with one container per member, written by `vps app apply`): own user namespace per app, read-only root, no capabilities, loopback-only port; app firewall. Since 2026-11-29 every container runs under the AppArmor profile `vps-container` (`/etc/apparmor.d/vps-container`, named in `containers.conf.d/50-vps.conf`): Podman's default plus the signals a container's processes send each other while crun's label is stacked on its first process, without which databases cannot finish their first setup or stop. `apparmor` loads it (also part of `install`); a running container keeps its old profile until it restarts; `test` checks the profile and a signal inside a container | `install`, `apparmor`, `fw`, `status`, `test` |
| `55-nginx` | nginx as the single app ingress on a loopback port; the client address comes from the Cloudflare header, trusted from loopback only. Every app site applies one flood limit (`vps_per_ip` in `00-vps.conf`, the burst of 40 set in each site): 20 requests a second per visitor for pages, sign-ins, APIs and webhooks, and since 2026-11-08 a static file (script, style, font, image) counted per visitor and per file, so an app's first page load, hundreds of files at once, is not refused while hammering one file still is. `config` installs the files, checks them with `nginx -t` and restarts nginx | `install`, `config`, `status`, `test` |
| `57-postgres` | PostgreSQL 18 from the vendor repository: socket only, SCRAM passwords, a resource slice, nightly dumps kept 7 days. After every dump, each new one is encrypted to the platform's backup key (public half only on the server) and sent to the R2 audit bucket under `backups/postgres/`, locked 30 days and expired at 35; the upload is checked against R2's MD5, and a failure alerts in Sentry | `install`, `config`, `dumps`, `offbox`, `offbox-test` (end to end with a throwaway database), `status`, `test` |
| `60-agent` | The host agent as a hardened systemd service: user, unit (with the `StateDirectory` folders that hold the metrics history and the input staged for jobs), Worker public keys, the `vps` CLI, release install and rollback | `user`, `unit`, `keys`, `cli`, `install <tarball> <version>`, `rollback`, `status`; `test.sh` runs install and rollback in a temp folder |
| `65-actions` | The console's controlled actions: fixed root oneshot units (`vps-act-app@<verb>:<target>` for the app controls, which runs `vps act` and since 2026-11-04 also takes a group's member, a version (`image`) and a key (`secret`) with no change to the module; `vps-act-job@<job>` for a job's Run now and `vps-act-job@<job>:<stage>` for a start with staged input; `vps-act-jobstop@<job>` to stop a job that takes input; `vps-act-jobctl@<verb>:<target>` for the other job controls (since 2026-12-11 including `secret`, a job's key from the Jobs page), which runs `vps job act` under one lock; `vps-act-claude-start` and `vps-act-claude-stop` for Claude on the server, with its own long-running `vps-claude.service`, since 2026-11-04; installed with 24 hours and no restart; since 2026-12-05 Start writes a drop-in that brings it back after a crash and restarts it fresh every 7 days, and enables it; Stop removes both; with `vps-claude-settle` as its start check), the polkit rule, the service allow-list, the log storage scripts. `test` proves an action and a job control without a console ticket are both stopped by the root check | `install`, `status`, `test` |
| `66-jobs` | Server jobs: the one runner unit (`vps-job@`), each job's timer, the `vps-jobs` slice (3G, 60% of the cores), the busy-gate settings and each job's manifest and image, including the restore test's container (`restore_test`), the `selftest` job (daily, no network, 20 seconds), and the monthly `sales_list` job (since 2026-12-11: the owner's list of Toronto-area businesses from Overture Maps' public places data, 1st of the month 00:30 Toronto time, 2G; its timer stays off until its `OLTREM_CRM_KEY` secret is stored, and with the key it also adds up to 200 new companies a run to the owner's CRM; every sales job calls the CRM as an API key does, under the portal's `/hooks/api/`, and stops when it gets a page instead of data), and five more sales jobs since 2026-12-11 that read the same CRM and send nothing (see below for the seventh, which sends) (`free_check`: hourly 08:00-20:00, the public checks of up to 3 prospect sites, chromium and pinned lighthouse, observatory, pa11y and lychee; `sales_research` 01:00, `sales_notes` 05:00, `sales_replies` every 30 minutes 08:00-20:00 and `sales_review` Sundays 20:00, which run Claude Code headless on the owner's own plan, each with its own image, off until both its CRM key and `CLAUDE_CODE_OAUTH_TOKEN` are stored, and not run by `test`), plus a seventh, `sales_outreach` (weekdays 09:15 Toronto time, same image pattern and the same two secrets, 1G), which is the one sales job that sends: through the owner's portal (`/api/email/write`, from the owner's hello sender) it emails up to 3 researched prospects a run while fewer than 3 have replied (a new domain warms up slowly), then up to 10, a first email and later one follow-up after 4 days, only to a general address published on the company's own domain and never to an opted-out company or person, with a CASL footer; an answer it cannot confirm is never retried (a `[outreach unclear]` note), and `test` never runs it, the nightly `code_tests` job with its own `vps-tests.slice` (lowest weight, every core since 2026-12-05 and the manifest's memory plus 512M with `MemoryHigh` at 90% of it, written by `install`; its unit drop-in also sets `IOAccounting=yes` for the live view's disk readings; its image also holds gitleaks and osv-scanner (each checked against its SHA-256 list) and semgrep for the security scans; CODE-TESTS.md, private). `install` writes files only, so nothing runs before its image and secrets exist (and, where needrestart is installed, a rule that keeps updates from restarting a running job), and creates the folders for the console's limits, pauses and job keys (`/etc/vps/jobs/keys`, the name and last 4 of each key set from the Jobs page; since 2026-12-12 a key is set once as the shared credential `jobs-shared.<NAME>`, which `vps-job@` imports and every job whose manifest lists the name uses, a job's own `job-<job>.<NAME>` winning, and every job's timer then turns on by itself once all its keys exist; `vps job share-keys` migrates the keys already stored per job) without touching what is in them; `image` builds the images named `localhost/…`; `enable` switches the timers on (a key counts as stored when the job's own or the shared credential exists), except for a job someone paused or blocked for `code_tests` before its keys exist and for `sales_list` and the sales jobs above before their secrets exist; `status` lists each job's state and also says whether the restore test's lab key is installed; `test` runs each job once and proves the agent's boundaries, skipping a job that takes input and `code_tests` (hours long), then proves every control on `selftest` (stop gives a cancelled run and no `FAILED` line, pause, resume, block refuses Run now, unblock, limits and their reset, a schedule and its reset); `retire` takes the jobs in `RETIRED` off the server (timer, manifest, settings, image, its own secret copies, never the shared keys) and keeps their run records (`astro_heartbeat` since 2026-11-29). The lab key itself is made by `scripts/setup/lab-key.mjs` after `install` and `image`, and the code tests' GitHub keys are added on the console's Code tests page, never by this module | `install`, `image`, `enable`, `status`, `test`, `retire` |
| `70-integrity` | Hardening score and file integrity: Lynis weekly, AIDE nightly, debsums weekly; results feed the console's Posture page. AIDE's nightly check (`aide --update`) reports what changed since the night before and then makes its new snapshot the baseline, so a change is reported once, not every night (the owner's choice of 2026-10-23, Sentry CF-VPS-T); a check that errored keeps the old baseline. `init` takes a fresh snapshot by hand, for example right after a release upgrade | `install`, `init`, `run`, `status` |
| `72-probes` | Public-site checks every 5 minutes from the server: HTTP status and redirects, TLS expiry; state changes go to the journal | `install`, `run`, `status`, `test` |
| `80-terminal` | The browser terminal's host side: the unprivileged and sudo-capable accounts (certificates only), the admin account's sudo with what it types recorded, an SSH certificate authority, the root-side signer, sshd on loopback only (port 22 for the tunnel, 2222 for certificates), a reaper that ends old admin sessions | `install` (runs accounts with sudoers, CA, signer, sshd), `sudoers`, `sshd` (puts the previous files back if either port stops listening), `status`, `test` |

Other items under `host/`:

| Path | What it is |
|---|---|
| `host/push.sh` | Copies `host/` (without `.md` files) to a temporary folder on the server |
| `host/lib/` | `install.sh` (a quiet `install` that leaves unchanged files alone) and its `test.sh` |
| `host/apps/` | Example app manifest consumed by `vps app apply` |

## Order of a first build

Follow the numbers: the baseline, then the firewall, audit and log shipping (so everything after
is recorded), then Node, the tunnel, the app platform, the agent, actions, jobs, integrity and
probes, with the terminal last; run each module's `test` step after it. The firewall is applied
again once the tunnel's and the agent's users exist. The order and its reasons are in
[DEPLOY](DEPLOY.md#host-modules). The audit rules are locked once the pipeline is proven, and a
later change then needs a reboot.

## Where to look

- What the audit modules record and ship: [AUDIT-PIPELINE](../security/AUDIT-PIPELINE.md)
- What `65-actions` allows: [ACTIONS](../features/ACTIONS.md)
- What `66-jobs` runs, and the rule every job waits on: [JOBS](../features/JOBS.md)
- The restore test's container and lab key: [RESTORE-TESTS](../features/RESTORE-TESTS.md)
- How the pieces connect: [OVERVIEW](../architecture/OVERVIEW.md)

---
title: "Host Modules"
status: active
audience: [operator, ai, technical]
last_verified: 2026-12-25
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
| `00-baseline` | Safety baseline: accounts and the SSH group, a break-glass account, GRUB menu for serial recovery, rpcbind masked, base tools, folder layout, three resource slices, hardened `sshd`, log rotation, removal of the legacy shared key. `slim` purges what a cloud VM never uses (a mail server that listened on port 25, firmware, disk and modem daemons, VMware tools) and leaves Oracle's agents alone. `tidy` is housekeeping you can rerun: the apt cache, old snap revisions, and upgrade leftovers in `/etc`, except in the paths that alert | `accounts`, `grub`, `rpcbind`, `tools`, `layout`, `slices`, `keys <file>`, `sshd`, `logrotate`, `lock-legacy`, `slim`, `tidy` |
| `05-rebuild` | For a wipe only ([rebuild the server](../runbooks/rebuild.md)). On the old server: `look` lists what is there, `archive` packs folders, encrypts them to the platform's backup key, sends them to the R2 audit bucket and proves the copy opens, `keys-save` packs the stored keys, still encrypted. On the new one: `keys-restore` puts them back and checks that every one opens, `settings` puts back the console's job settings, but only for jobs that came back | `look`, `archive <name> <path>…`, `keys-save [path…]`, `keys-restore <file>`, `settings <file>` |
| `15-firewall` | Loopback owner-match rules so only named service users reach local ports; the provider's own rules are left untouched | `apply`, `status`, `test` |
| `20-audit` | The forensic recording layer: audit disk image, journald limits, auditd rules, Laurel, process accounting, sudo I/O, per-login session record, terminal recording (tlog), retention table and nightly maintenance, rule lock. The disk's size is `AUDIT_GB` at the top of the script (10 GB, with the measurement it rests on); `fs` grows it and never shrinks it | `fs`, `journald`, `auditd`, `laurel`, `acct`, `sudo`, `session`, `tools`, `tlog-install`, `tlog-testuser`, `tlog-enable-ubuntu`, `tlog-disable-ubuntu`, `lock`, `status`, `test` |
| `25-logship` | Vector (normalise, route, redact), the R2 outbox uploader and the heartbeat | `vector`, `upload`, `heartbeat`, `status`, `test` |
| `30-node` | Node 24 from the vendor's signed apt repository (key fingerprint checked), plus automatic patch updates of that major only | `install` (includes `autoupdate`), `autoupdate` |
| `40-tunnel` | `cloudflared` as its own user over QUIC; the connector token is stored first by `scripts/setup/tunnel-token.mjs`. It never updates itself (`--no-autoupdate`, and unattended-upgrades leaves `pkg.cloudflare.com` out): upgrade it with [the cloudflared runbook](../runbooks/cloudflared-upgrade.md) | `install`, `start`, `status` |
| `50-podman` | Rootful Podman with Quadlet for apps and app groups (a pod with one container per member, written by `vps app apply`): own user namespace per app, read-only root, no capabilities, loopback-only port; app firewall. Since 2026-11-29 every container runs under the AppArmor profile `vps-container` (`/etc/apparmor.d/vps-container`, named in `containers.conf.d/50-vps.conf`): Podman's default plus the signals a container's processes send each other while crun's label is stacked on its first process, without which databases cannot finish their first setup or stop. `apparmor` loads it (also part of `install`); a running container keeps its old profile until it restarts; `test` checks the profile and a signal inside a container | `install`, `apparmor`, `fw`, `status`, `test` |
| `60-agent` | The host agent as a hardened systemd service: user, unit (with the `StateDirectory` folders that hold the metrics history and the input staged for jobs), Worker public keys, the `vps` CLI, release install and rollback | `user`, `unit`, `keys`, `cli`, `install <tarball> <version>`, `rollback`, `status`; `test.sh` runs install and rollback in a temp folder |
| `65-actions` | The console's controlled actions: fixed root oneshot units (`vps-act-app@<verb>:<target>` for the app controls, which runs `vps act` and since 2026-11-04 also takes a group's member, a version (`image`) and a key (`secret`) with no change to the module; `vps-act-job@<job>` for a job's Run now and `vps-act-job@<job>:<stage>` for a start with staged input; `vps-act-jobstop@<job>` to stop a job that takes input; `vps-act-jobctl@<verb>:<target>` for the other job controls (since 2026-12-11 including `secret`, a job's key from the Jobs page), which runs `vps job act` under one lock; `vps-act-claude-start` and `vps-act-claude-stop` for Claude on the server, with its own long-running `vps-claude.service`, since 2026-11-04; installed with 24 hours and no restart; since 2026-12-05 Start writes a drop-in that brings it back after a crash and restarts it fresh every 7 days, and enables it; Stop removes both; with `vps-claude-settle` as its start check), the polkit rule, the service allow-list, the log storage scripts. `test` proves an action and a job control without a console ticket are both stopped by the root check | `install`, `status`, `test` |
| `66-jobs` | Server jobs: the one runner unit (`vps-job@`), each job's timer, the `vps-jobs` slice (3G, 60% of the cores), the busy-gate settings and each job's manifest and image, including the restore test's container (`restore_test`), the `selftest` job (daily, no network, 20 seconds), the `sales` job (one bot since 2026-12-25, a dry run until the step `sales-live`: [SALES-BOT](../features/SALES-BOT.md), private), the nightly `code_tests` job with its own `vps-tests.slice` (lowest weight, every core since 2026-12-05 and the manifest's memory plus 512M with `MemoryHigh` at 90% of it, written by `install`; its unit drop-in also sets `IOAccounting=yes` for the live view's disk readings; its image holds gitleaks, osv-scanner (each checked against its SHA-256 list), semgrep and zizmor for the security scans, and since image `:36` Trivy, ZAP, Nuclei and k6 (each checked against its publisher's SHA-256) and Schemathesis (a pinned version from PyPI, like semgrep) for the outside scanners and live attacks on the local copy of the portal; reports are compacted under a 220 KiB safety budget (`slimReport`) with structured suite telemetry summaries and 10 s Key Storm live heartbeats; CODE-TESTS.md, private; since 2026-12-17 `install` also puts `/opt/vps/tests-lab/lab.mjs`, the unit `vps-tests-lab.service` and the code tests' drop-in `60-lab.conf`, which start the Oltrem lab after a code tests run whose choice includes it, and the step `lab` turns off the lab's own watch service and nightly and weekly timers so it runs only through Code tests), and since 2026-12-15 the weekly `tools_canary` job (Sundays 05:00 UTC, light, 2G, 3G scratch, no keys; its image is built on the code tests image (canary `:19` on code tests `:53`), so `image` builds `code_tests` first; a newer scanner that passes is written to `/etc/vps/jobs/code_tests.config/pins.json` through its manifest's `promotes`, and deleting that file goes back to the image's versions). `install` writes files only, so nothing runs before its image and secrets exist (and, where needrestart is installed, a rule that keeps updates from restarting a running job), and creates the folders for the console's limits, pauses and job keys (`/etc/vps/jobs/keys`, the name and last 4 of each key set from the Jobs page; since 2026-12-12 a key is set once as the shared credential `jobs-shared.<NAME>`, which `vps-job@` imports and every job whose manifest lists the name uses, a job's own `job-<job>.<NAME>` winning, and every job's timer then turns on by itself once all its keys exist; `vps job share-keys` migrates the keys already stored per job) without touching what is in them; `image` builds the images named `localhost/…`; `enable` switches the timers on (a key counts as stored when the job's own or the shared credential exists), except for a job someone paused or blocked for `code_tests` before its keys exist and for `sales` before its CRM key exists; `status` lists each job's state and also says whether the restore test's lab key is installed; `test` runs each job once and proves the agent's boundaries, skipping a job that takes input and `code_tests` (hours long), then proves every control on `selftest` (stop gives a cancelled run and no `FAILED` line, pause, resume, block refuses Run now, unblock, limits and their reset, a schedule and its reset); `retire` takes the jobs in `RETIRED` off the server (timer, manifest, settings, image, its own secret copies, never the shared keys) and keeps their run records (`astro_heartbeat` since 2026-11-29). The lab key itself is made by `scripts/setup/lab-key.mjs` after `install` and `image`, and the code tests' GitHub keys are added on the console's Code tests page, never by this module | `install`, `image`, `enable`, `status`, `test`, `retire`, `lab` |
| `70-integrity` | Hardening score and file integrity: Lynis weekly, AIDE nightly, debsums weekly; results feed the console's Posture page. AIDE's nightly check (`aide --update`) reports what changed since the night before and then makes its new snapshot the baseline, so a change is reported once, not every night (the owner's choice of 2026-10-23, Sentry CF-VPS-T); a check that errored keeps the old baseline. `init` takes a fresh snapshot by hand, for example right after a release upgrade | `install`, `init`, `run`, `status` |
| `72-probes` | Public-site checks every 5 minutes from the server: HTTP status and redirects, TLS expiry; state changes go to the journal | `install`, `run`, `status`, `test` |
| `80-terminal` | The browser terminal's host side: the unprivileged and sudo-capable accounts (certificates only), the admin account's sudo with what it types recorded, an SSH certificate authority, the root-side signer, sshd on loopback only (port 22 for the tunnel, 2222 for certificates), a reaper that ends old admin sessions | `install` (runs accounts with sudoers, CA, signer, sshd), `sudoers`, `sshd` (puts the previous files back if either port stops listening), `status`, `test` |

Other items under `host/`:

| Path | What it is |
|---|---|
| `host/push.sh` | Copies `host/` (without `.md` files) to a temporary folder on the server |
| `host/lib/` | `install.sh` (a quiet `install` that leaves unchanged files alone) and its `test.sh` |

## Order of a first build

Follow the numbers (`05-rebuild` is used only around a wipe): the baseline, then the firewall, audit and log shipping (so everything after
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

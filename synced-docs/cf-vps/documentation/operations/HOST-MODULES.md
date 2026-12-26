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
| `40-tunnel` | `cloudflared` as its own user over QUIC; the connector token is stored first by `scripts/setup/tunnel-token.mjs`. It never updates itself (`--no-autoupdate`, and unattended-upgrades leaves `pkg.cloudflare.com` out): upgrade it with [the cloudflared runbook](../runbooks/cloudflared-upgrade.md). A second connector, `cloudflared-oltrem.service`, serves [the second console](DEPLOY.md#the-second-console) | `install`, `start`, `status`; `oltrem-key`, `oltrem-token <base64>`, `oltrem-start`, `oltrem-status` |
| `50-podman` | Rootful Podman with Quadlet for apps and app groups (a pod with one container per member, written by `vps app apply`): own user namespace per app, read-only root, no capabilities, loopback-only port, app firewall (the browser of `67-browser` gets the internet only, never this server, a private address or another container). Every container runs under the AppArmor profile `vps-container`: Podman's default plus the signals a container's own processes send each other, without which databases cannot finish their first setup or stop, Chrome cannot be stopped, and the code tests' slowed Chromium floods the audit log. A running container keeps its old profile until it restarts | `install` (includes `apparmor`), `apparmor`, `fw`, `status`, `test` |
| `60-agent` | The host agent as a hardened systemd service: user, unit (with the `StateDirectory` folders that hold the metrics history and the input staged for jobs), Worker public keys, the `vps` CLI, release install and rollback | `user`, `unit`, `keys`, `cli`, `install <tarball> <version>`, `rollback`, `status`; `test.sh` runs install and rollback in a temp folder |
| `65-actions` | The console's controlled actions: the fixed root units (`vps-act-*`), the polkit rule, the service allow-list, the log storage scripts, and `vps-claude.service` with its start check. Which unit does what: [ACTIONS](../features/ACTIONS.md#host-side-65-actions). `test` proves that an action and a job control without a console ticket are both stopped by the root check | `install`, `status`, `test` |
| `66-jobs` | Server jobs: the runner unit `vps-job@`, the `vps-jobs` slice (3G, 60% of the cores), the busy-gate settings, and each job's manifest, timer and image ([below](#the-66-jobs-steps)) | `install`, `image`, `enable`, `status`, `test`, `retire`, `lab`, `sales-live`, `sales-dry` |
| `67-browser` | A sealed Google Chrome for Claude: the image, its network, the site list, a seccomp list that adds only `chroot`, and an update timer that builds the image again twice a week. It never starts Chrome, and Chrome refuses to start without its firewall rules. What is in the box: BROWSER.md (private) | `install`, `image`, `status`, `test` |
| `70-integrity` | Hardening score and file integrity: Lynis weekly, AIDE nightly, debsums weekly; results feed the console's Posture page. AIDE reports what changed since the night before, then makes its new snapshot the baseline, so a change is reported once; a check that errored keeps the old baseline. `init` takes a fresh snapshot by hand, for example right after a release upgrade | `install`, `init`, `run`, `status` |
| `72-probes` | Public-site checks every 5 minutes from the server: HTTP status and redirects, TLS expiry; state changes go to the journal | `install`, `run`, `status`, `test` |
| `80-terminal` | The browser terminal's host side: the unprivileged and sudo-capable accounts (certificates only), the admin account's sudo with what it types recorded, an SSH certificate authority, the root-side signer, sshd on loopback only (port 22 for the tunnel, 2222 for certificates), a reaper that ends old admin sessions | `install` (runs accounts with sudoers, CA, signer, sshd), `sudoers`, `sshd` (puts the previous files back if either port stops listening), `status`, `test` |

Other items under `host/`:

| Path | What it is |
|---|---|
| `host/push.sh` | Copies `host/` (without `.md` files) to a temporary folder on the server |
| `host/lib/` | `install.sh` (a quiet `install` that leaves unchanged files alone) and its `test.sh` |

## The `66-jobs` steps

Run them in this order for a new job. What the jobs are and how a run works: [JOBS](../features/JOBS.md). The code
tests and the sales bot have their own pages (CODE-TESTS.md and SALES-BOT.md, private).

| Step | What it does |
|---|---|
| `install` | Writes files only, so nothing runs yet: units, timers, manifests, scripts, both slices (`vps-tests.slice` for the code tests: lowest weight, every core, the manifest's memory plus 512M), the Oltrem lab's unit, and a rule that keeps updates from restarting a running job. It creates the folders for the console's limits, pauses and keys and never touches what is in them |
| `image` | Builds every image named `localhost/…`; `code_tests` before `tools_canary`, which is built on it |
| `enable` | Switches the timers on. A job someone paused or blocked, or whose keys are not stored yet, stays off, and the output says why |
| `status` | Each job's state, and whether the restore test's lab key is installed |
| `test` | Runs each job once, skipping (and naming) those that take input, run for hours or use the owner's Claude plan; then proves the agent's boundaries and every console control on `selftest` |
| `retire` | Takes the jobs in `RETIRED` off the server: timer, manifest, settings, image and their own keys, never a shared key. Their run records stay |
| `lab` | Turns off the Oltrem lab's own watch service and timers, so it runs only through Code tests |
| `sales-live`, `sales-dry` | Lets the sales job write to the CRM, or puts it back to dry runs. Only after the owner has read a dry run and said yes |

Keys never come from this module. A job's key is set once on the Jobs page and shared by every job that lists its
name, and the job's timer then turns on by itself. The restore test's lab key is made by `scripts/setup/lab-key.mjs` after `install` and
`image`. The code tests' GitHub keys are added on the Code tests page.

## Order of a first build

Follow the numbers (`05-rebuild` is used only around a wipe): the baseline, then the firewall, audit and
log shipping (so everything after is recorded), then Node, the tunnel, the app platform, the agent, actions, jobs, integrity and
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

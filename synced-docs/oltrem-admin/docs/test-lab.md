---
title: "The VPS test lab"
status: living
owner: vendor
last_verified: 2026-12-16
sources: [tools/test-lab/tools.json; tools/test-lab/run-lab.mjs; scripts/test-lab.test.mjs]
---

# The VPS test lab

> **In plain words.** `oltrem-lab` on the VPS tests the kit with open outside tools, each job in a
> fresh sealed container, never with GitHub Actions. `tools/test-lab/` holds it: `tools.json` (each
> tool, pin, network and schedule), `run-lab.mjs` (how a job is sealed, in its comments) and
> `promote.mjs` (a pin moves only after a clean canary; a first pin needs `--first-pin`).

**The owner's steps.** Install Podman and gVisor on the VPS and add user `oltrem-lab`; add its
read-only deploy key on GitHub (it also watches main) and a read-only Cloudflare
token for Prowler in `/srv/test-lab/secrets/`; copy the units from `tools/test-lab/systemd/`,
enable the timers, run the canary once.

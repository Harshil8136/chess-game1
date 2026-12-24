---
title: "The VPS test lab"
status: living
owner: vendor
last_verified: 2026-12-17
sources: [tools/test-lab/tools.json; tools/test-lab/run-lab.mjs; scripts/test-lab.test.mjs]
---

# The VPS test lab

> **In plain words.** `oltrem-lab` on the VPS tests the kit with open outside tools, each job in a
> fresh sealed container, never with GitHub Actions. `tools/test-lab/` holds it: `tools.json` (each
> tool, pin, network and schedule), `run-lab.mjs` (how a job is sealed, in its comments) and
> `promote.mjs` (a pin moves only after a clean canary; a first pin needs `--first-pin`).

**When it runs.** The VPS console's Code tests page starts the nightly or weekly unit, and only
the Saturday canary keeps its own timer (2026-12-17). Since 2026-12-24 every tool the Code tests
run has as well (all but Prowler) runs here on Sundays only: the same scan twice a night found
nothing more. Set-up: Podman, gVisor, user `oltrem-lab`,
a read-only deploy key, Prowler's read-only token in `/srv/test-lab/secrets/` (else Prowler is
skipped), the units from `tools/test-lab/systemd/`.

---
title: "Needs you as a real watcher: check again, plain words, taken alerts stay, email domain check"
status: record
owner: vendor
last_verified: 2026-12-05
sources: [the commit on branch worktree-agent-a234861186eb02d2b]
---

# Needs you as a real watcher: check again, plain words, taken alerts stay, email domain check

**Changed.** (1) `POST /api/health/checks/:id/run` runs one check now by the job's own path (60 s
rest, 404 for an unknown id, `alerts.manage` as well as `health.read` through `mayRun`); a health
alert's fix is the check's own or Check again. (2) A health alert's title is the lane and the
first sentence of what the check saw, with a "What to do:" line (`problemOf`). (3) Needs you keeps
taken alerts after untaken ones ("Taken by you" or "Taken by someone else", no Assign to me), five at most.
(4) Optional `providers.domains` (off at first, migration 0124 for saved lists): one SPF and a
DMARC record for up to 10 detected domains, warning only.
**Why.** Needs you listed ids and fell back to Assign to me; a taken alert vanished unresolved.
**Before → after.** `health.x is failing`, Assign to me → "Email: …", Check again; taken alert
gone → still listed, marked.
**Checked.** Tests of core-health, alerts, providers, core-config, cli and the client's parts and
screens; phone tests P1500-P1503. Not checked: the full `pnpm verify` (the main session runs it);
migration 0124 not applied to a live portal; the number 0124 may need renumbering on merge.

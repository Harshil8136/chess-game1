---
title: "Documentation Index and Map"
status: active
audience: [non-technical, ai, technical]
last_verified: 2026-10-17
verified_against: [code]
owner: harshil
related_docs: [CONTRIBUTING-DOCS.md, ../README.md, ../main.md]
tags: [meta, index]
---

# cf-vps Documentation

> **TL;DR (non-technical):** This is the map of all cf-vps documentation. cf-vps is the
> private service that lets approved people look after the project's server from inside the
> admin portal. Each entry says what a document is for. Start with the architecture
> overview, then read what your task needs.

Single index for every document under `documentation/`. Conventions (folders, front-matter,
what is published) are in [`CONTRIBUTING-DOCS.md`](CONTRIBUTING-DOCS.md). A test fails if a
document under `architecture/`, `security/`, `features/`, `operations/` or `reference/` is
missing from this index.

**Published or private.** Documents marked **P** are copied to the public docs mirror and
contain no identifiers. Everything else is private, so links to it do not resolve on the mirror.

## Start here

| If you want | Read |
|---|---|
| How the parts fit and where trust changes | [`architecture/OVERVIEW.md`](architecture/OVERVIEW.md) **P** |
| Who can do what | [`security/PERMISSIONS.md`](security/PERMISSIONS.md) **P** |
| What is recorded and alerted | [`security/AUDIT-PIPELINE.md`](security/AUDIT-PIPELINE.md) **P** |
| What to resume, current state | [`program/HANDOFF.md`](program/HANDOFF.md) |
| How to ship a change | [`operations/DEPLOY.md`](operations/DEPLOY.md) **P** |
| What to do when it breaks | [`runbooks/README.md`](runbooks/README.md) |

## Architecture

| Doc | What it is |
|---|---|
| [`architecture/OVERVIEW.md`](architecture/OVERVIEW.md) **P** | Components, request path, trust boundaries, data stores |
| [`architecture/FLOWS.md`](architecture/FLOWS.md) | Mermaid flows: the four guards end to end, the Worker's checks, its signed call to the agent, the agent's checks, a change with its action ticket, the browser terminal, the Access page, a job and the busy gate, the audit record, and every switch and where it lives |

## Security

| Doc | What it is |
|---|---|
| [`security/PERMISSIONS.md`](security/PERMISSIONS.md) **P** | The capability catalog, roles, floors, per-person grants and powers given for a while, delegation from cf-admin, fresh sign-in, the agent's own red lines and hourly limits, and where each rule is enforced |
| [`security/AUDIT-PIPELINE.md`](security/AUDIT-PIPELINE.md) **P** | Sources, classes, local record, R2 copy, redaction, what reaches Sentry |

## Features

| Doc | What it is |
|---|---|
| [`features/CONSOLE.md`](features/CONSOLE.md) **P** | Every console page and the capability it needs |
| [`features/ACTIONS.md`](features/ACTIONS.md) **P** | The controlled actions, the enforcement chain from the console to the root script, and the Worker's action tickets |
| [`features/JOBS.md`](features/JOBS.md) **P** | Server jobs: the busy gate every job waits on, the queue, a job's manifest and secrets, jobs with staged input, the Jobs page |
| [`features/CODE-TESTS.md`](features/CODE-TESTS.md) | Code tests: the nightly `code_tests` job that tests the Oltrem code for hours (gates, every page in a browser with axe, server time per page, flaky-test rounds), its own low-weight slice, its keys, and its report in plain words and in full |
| [`features/RESTORE-TESTS.md`](features/RESTORE-TESTS.md) **P** | Backup restore tests: a cf-backup copy staged, unlocked, rebuilt and checked in a sealed container; who may run one, the checks and score, resources, the lab key, testing PostgreSQL by hand |
| [`features/MAILROOM.md`](features/MAILROOM.md) | **Retired 2026-10-14**, kept as history: Mailroom, the app that held the email service's attachments while ClamAV scanned them. The email service now checks files itself and keeps them on Cloudflare |
| [`features/CRMS.md`](features/CRMS.md) | Ended 2026-12-05: what the client's CRM trial was, and everything removed with it (the CRM now lives in Oltrem) |
| [`features/CLAUDE.md`](features/CLAUDE.md) | Claude on the server: the Terminal page's Start Claude, which runs Claude Remote Control as `vps-admin` for 24 hours; who may press it, the two actions, the unit that stops itself, how to look at it |
| [`features/WHATSAPP-LAB.md`](features/WHATSAPP-LAB.md) | The WhatsApp bot's test lab: a private copy of the bot with a fake WhatsApp and a model gateway, how the copy is made safe, a test turn, choosing Claude or Gemini per step, what is recorded and what it cost, the lab's pages and its server steps |
| [`features/LOG-STORAGE.md`](features/LOG-STORAGE.md) **P** | Retention per kind, preview and delete, compression |

## Operations

| Doc | What it is |
|---|---|
| [`operations/DEPLOY.md`](operations/DEPLOY.md) **P** | How the Worker, agent and host modules deploy; order and rollback |
| [`operations/HOST-MODULES.md`](operations/HOST-MODULES.md) **P** | Every `host/NN-*` module and its steps |
| [`operations/OWNER-SETUP.md`](operations/OWNER-SETUP.md) | Steps only the owner can do (consoles, tokens, keys) |

## Reference

| Doc | What it is |
|---|---|
| [`reference/API-ROUTES.md`](reference/API-ROUTES.md) **P** | The agent route table with the capability for each route |
| [`reference/HOST-LAYOUT.md`](reference/HOST-LAYOUT.md) | Where everything lives on the server and in R2, and where something new goes |
| [`reference/DESIGN-SYSTEM.md`](reference/DESIGN-SYSTEM.md) | The console's design system: tokens, building blocks, the shell, and the rules that keep every page on it |

## Program

| Doc | What it is |
|---|---|
| [`program/HANDOFF.md`](program/HANDOFF.md) | Current status by phase, what is open, what to do next |

## Runbooks

| Doc | What it is |
|---|---|
| [`runbooks/README.md`](runbooks/README.md) | Symptom to runbook table |
| [`runbooks/break-glass.md`](runbooks/break-glass.md) | SSH does not work |
| [`runbooks/disk-full.md`](runbooks/disk-full.md) | The audit disk or system disk is full and sudo refuses |
| [`runbooks/tunnel-down.md`](runbooks/tunnel-down.md) | The console says the agent did not answer |
| [`runbooks/cloudflared-upgrade.md`](runbooks/cloudflared-upgrade.md) | Upgrade cloudflared by hand (it never updates itself) |
| [`runbooks/restore-app-database.md`](runbooks/restore-app-database.md) | Restore an app database from the local or the encrypted off-box dump |
| [`runbooks/agent-rollback.md`](runbooks/agent-rollback.md) | A new agent release misbehaves |
| [`runbooks/audit-rule-change.md`](runbooks/audit-rule-change.md) | Changing audit rules after the lock |
| [`runbooks/compromise.md`](runbooks/compromise.md) | Suspected compromise |
| [`runbooks/rebuild.md`](runbooks/rebuild.md) | Rebuild the server |
| [`runbooks/key-rotation.md`](runbooks/key-rotation.md) | Replace a key or token |
| [`runbooks/ubuntu-26.04-upgrade.md`](runbooks/ubuntu-26.04-upgrade.md) | The Ubuntu 26.04 upgrade, with findings |

## Specs (dated design)

| Doc | What it is | Status |
|---|---|---|
| [`specs/2026-09-29-cf-vps-design.md`](specs/2026-09-29-cf-vps-design.md) | The plan of record: architecture, phases P0 to P7, capabilities | active |
| [`specs/2026-09-30-log-storage-design.md`](specs/2026-09-30-log-storage-design.md) | Log storage design; shipped, summarised in `features/LOG-STORAGE.md` | historical |
| [`specs/2026-10-07-jobs-and-admission-queue-design.md`](specs/2026-10-07-jobs-and-admission-queue-design.md) | Scheduled jobs (`kind = "job"`) and the shared admission queue, drafted in parallel with the runner that shipped the same day; superseded by [JOBS](features/JOBS.md), kept for its reasoning | superseded |
| [`specs/2026-10-08-console-redesign-design.md`](specs/2026-10-08-console-redesign-design.md) | The console redesign: one design system, three layers per page (Now, Work, About), phone first, emoji banned; delivered in waves 0 to 4, summarised in `reference/DESIGN-SYSTEM.md` | historical |
| [`specs/2026-10-08-job-controls-and-jobs-page-design.md`](specs/2026-10-08-job-controls-and-jobs-page-design.md) | Job controls (Stop, Restart, Pause, Resume, Block, limits, schedule) on the Apps and Jobs pages, and the rebuilt Jobs page; built, summarised in `features/JOBS.md` | historical |
| [`specs/2026-10-16-terminal-live-connection-design.md`](specs/2026-10-16-terminal-live-connection-design.md) | The Terminal's live connection (one WebSocket per session, the old stream as fallback), its copy and paste keys and its phone layout; built, summarised in `features/CONSOLE.md` | active |
| [`specs/2026-11-04-private-app-groups-design.md`](specs/2026-11-04-private-app-groups-design.md) | Private apps, app groups (one pod, a container per member), pinned versions with a rollback, write-only keys and the admin bridge: phase 1 of the WhatsApp bot rebuild; built, summarised in `features/ACTIONS.md` and `reference/API-ROUTES.md` | active |
| [`specs/2026-11-29-crm-trial-design.md`](specs/2026-11-29-crm-trial-design.md) | Plan to run the client trial CRMs (Twenty, EspoCRM, Monica, Odoo) as fully separate app groups: isolation per folder, where they run, addresses, nightly updates with a backup and a database put-back, the `apps` backup kind; decided 2026-11-29, batch 1 built (`features/CRMS.md`) | active |
| [`specs/2026-11-29-crm-reset-and-people.md`](specs/2026-11-29-crm-reset-and-people.md) | Plan for the trial CRMs' Reset button (`app.reset`) and a People tab in the console that adds people, passwords and roles without email, through a helper inside each CRM's group and the admin bridge; the CRMs' own Access list approved; phase 1 built, phases 2 and 3 for all four | active |
| [`specs/2026-12-25-clean-rebuild-design.md`](specs/2026-12-25-clean-rebuild-design.md) | Plan for a clean rebuild of the server from this repository: what stays, what goes, and the order | active |
| [`specs/2026-12-25-repo-makeover-design.md`](specs/2026-12-25-repo-makeover-design.md) | Brief for the repository makeover: the threads, what each owns and when it is done | active |

## Proposals (not built)

| Doc | What it is | Status |
|---|---|---|
| [`minecraft/README.md`](minecraft/README.md) | A proposal, uploaded 2026-10-06, to host a Minecraft server on the server in a Podman container, with six parts (sizing, the container, networking, monitoring, backups, administration). Nothing of it is built; it waits on the owner's decision (`program/HANDOFF.md`) | draft |

## Records (dated, frozen)

Rulings, change records and the superseded first draft, oldest first.

| Doc | What it is |
|---|---|
| [`records/2026-09-29-oci-setup.md`](records/2026-09-29-oci-setup.md) | How the cloud instance was created from the CLI |
| [`records/2026-09-29-owner-rulings.md`](records/2026-09-29-owner-rulings.md) | Owner rulings that amend the design |
| [`records/2026-09-29-superseded-draft/README.md`](records/2026-09-29-superseded-draft/README.md) | The first draft of the plan, superseded; seven parts, indexed in its README |
| [`records/2026-09-30-antigravity-visual-transformation.md`](records/2026-09-30-antigravity-visual-transformation.md) | The console's visual redesign |
| [`records/2026-10-02-p7-extras-decisions.md`](records/2026-10-02-p7-extras-decisions.md) | P7 extras: off-box dumps built, Netdata replaced, Cockpit and per-person accounts not built, and why |
| [`records/2026-10-04-agent-contract-alignment.md`](records/2026-10-04-agent-contract-alignment.md) | Change record: `main.md` becomes the contract every agent follows; `CLAUDE.md` and the Antigravity rule load it; change records begin |
| [`records/2026-10-04-console-hidden-tab-stream.md`](records/2026-10-04-console-hidden-tab-stream.md) | Change record: the console closes its live metrics feed and health check while its tab is hidden, and reopens the feed at once on return |
| [`records/2026-10-07-app-controls.md`](records/2026-10-07-app-controls.md) | Change record: apps can be started, stopped, paused, resumed, blocked and re-sized from the console, under `apps.control` and `apps.manage` |
| [`records/2026-10-07-jobs-and-the-heartbeat.md`](records/2026-10-07-jobs-and-the-heartbeat.md) | Change record: server jobs with one busy gate for the whole server, and the public site's hourly heartbeat moved off GitHub Actions onto it |
| [`records/2026-10-08-console-design-system.md`](records/2026-10-08-console-design-system.md) | Change record: the console gets one design system, a new top bar with page groups and Needs attention, no emoji, and four fixes (Packages, Diagnostics, Overview, Apps) |
| [`records/2026-10-08-job-controls.md`](records/2026-10-08-job-controls.md) | Change record: server jobs can be stopped, restarted, paused, resumed, blocked and re-sized or re-scheduled from the Apps and Jobs pages, and the Jobs page is rebuilt for a phone |
| [`records/2026-10-08-restore-test-rulings.md`](records/2026-10-08-restore-test-rulings.md) | Owner rulings on restore tests: the plan approved, permission-based settings, resources per test, no key to paste, and backup copies on the server only during a test |
| [`records/2026-10-08-restore-tests.md`](records/2026-10-08-restore-tests.md) | Change record: restore tests, a backup copy unlocked, rebuilt and checked in a sealed container on the server, with jobs that take staged input |
| [`records/2026-10-09-console-redesign.md`](records/2026-10-09-console-redesign.md) | Change record: every console page rebuilt on the design system, one stylesheet, the theme follows cf-admin, and the reboot armed only when updates need it |
| [`records/2026-10-10-mailroom.md`](records/2026-10-10-mailroom.md) | Change record: Mailroom, the app that holds an email's attachments while ClamAV scans them, built for the email service |
| [`records/2026-10-14-mailroom-retired.md`](records/2026-10-14-mailroom-retired.md) | Change record: Mailroom retired; the email service checks attachments itself and keeps them on Cloudflare, so the server does no email work |
| [`records/2026-10-15-fresh-sign-in-and-agent-red-lines.md`](records/2026-10-15-fresh-sign-in-and-agent-red-lines.md) | Change record: reboot, installing updates, stopping a service and deleting files need a recent sign-in; the agent itself keeps the admin terminal and reboot for Owner and Vendor support, checks the sign-in time, and limits both per hour |
| [`records/2026-10-16-faster-terminal.md`](records/2026-10-16-faster-terminal.md) | Change record: the Terminal keeps one live connection instead of a request per key, copy and paste work with the usual keys, and a phone gets a key row, swipe scrolling, text size and full screen |
| [`records/2026-10-16-signed-actor-header.md`](records/2026-10-16-signed-actor-header.md) | Change record: once the owner sets `CONSOLE_SIGNING_KEY` on cf-admin and this Worker, the identity headers count only with cf-admin's signature (cf-admin permissions item 33); off until then |
| [`records/2026-10-16-ssh-loopback-and-recorded-typing.md`](records/2026-10-16-ssh-loopback-and-recorded-typing.md) | Change record: sshd on loopback only, and `vps-admin`'s typing under sudo recorded with secret prompts starred (cf-admin permissions item 38); the server steps wait on the owner |
| [`records/2026-10-17-instant-typing-and-navigation.md`](records/2026-10-17-instant-typing-and-navigation.md) | Change record: typing in the Terminal shows at once and the server's echo replaces it (never for passwords); the Terminal's tools wrap; the top bar scrolls instead of hiding page buttons |
| [`records/2026-10-25-confirm-with-email-code.md`](records/2026-10-25-confirm-with-email-code.md) | Change record: an action that needs a fresh sign-in opens cf-admin's "Confirm it's you" pop-up, which emails a code, instead of sending you to sign in again; the agent is unchanged |
| [`records/2026-11-04-claude-button.md`](records/2026-11-04-claude-button.md) | Change record: Start Claude on the Terminal page runs Claude on the server for 24 hours from one press, as a system service the terminal reaper cannot end; Owner or Vendor support, with a recent sign-in |
| [`records/2026-11-04-private-app-groups.md`](records/2026-11-04-private-app-groups.md) | Change record: private app groups with no address, versions that roll back by themselves, keys that can be set but never read, and a checked bridge from cf-admin to an app's own pages (WhatsApp bot rebuild, phase 1) |
| [`records/2026-11-04-whatsapp-lab.md`](records/2026-11-04-whatsapp-lab.md) | Change record: the WhatsApp bot's test lab, a private copy of the bot that answers real test chats on fake numbers and records every model call's tokens and cost, with each AI step switchable between Claude and Gemini |
| [`records/2026-11-05-whatsapp-lab-posthog.md`](records/2026-11-05-whatsapp-lab-posthog.md) | Change record: the test lab (1.2.0) sends every test chat to PostHog's AI observability, each AI step, run, wait and WhatsApp call timed, each message with its English, the bot's fixed instructions as a marker |
| [`records/2026-11-05-whatsapp-lab-lean-workers-ai.md`](records/2026-11-05-whatsapp-lab-lean-workers-ai.md) | Change record: the test lab (1.3.0) can try the bot's cost clean-ups on a test chat ("lean": the payment check's short instructions, brief thinking on side steps) and run any AI step on Cloudflare Workers AI |
| [`records/2026-11-05-whatsapp-lab-facts-compare.md`](records/2026-11-05-whatsapp-lab-facts-compare.md) | Change record: the test lab (1.4.0) adds checked days of the week to the bot's reply step, sets the reply model's effort, offers a one-hour cache, and runs a whole model test with one command (`compare`) |
| [`records/2026-11-05-model-door.md`](records/2026-11-05-model-door.md) | Change record: the model door (lab 1.5.0), which can sit in front of the real WhatsApp bot to send its reply and payment check to Claude Haiku 5.5 with the lab's tested changes, pass every other call unchanged, fall back by itself and log each call's cost |
| [`records/2026-11-05-bot-record.md`](records/2026-11-05-bot-record.md) | Change record: the bot's record (lab 1.6.0), every AI call and n8n run of the WhatsApp bot, numbers only, in the server's Postgres: the lab copies its own, a recorder beside the door copies the real bot's, and the portal's Chatbot pages read the totals |
| [`records/2026-11-05-ai-checks-copy.md`](records/2026-11-05-ai-checks-copy.md) | Change record: the AI checks' copy (lab 1.7.0), PostHog's AI checks' verdicts and every reply copied into the bot's record through two saved reads and a key that can only run them, so every Chatbot page reads the server |
| [`records/2026-11-05-bot-conversations.md`](records/2026-11-05-bot-conversations.md) | Change record: the conversations in the bot's record (lab 1.8.0), every message with who wrote it, the wait for an answer and WhatsApp's ticks, the lab's test chats copied and the real number's taken from WAHA's second webhook, the phone kept only as a keyed hash and its last 4 digits |
| [`records/2026-11-05-ai-checks-on-server.md`](records/2026-11-05-ai-checks-on-server.md) | Change record: the real bot's AI checks on the server (lab 1.9.0), PostHog's 9 checks and pass rules run by the recorder on every real reply, the code checks always and the Claude Haiku judges where they matter, so no customer's words go to PostHog |
| [`records/2026-11-05-bot-flags.md`](records/2026-11-05-bot-flags.md) | Change record: the bot's flags (lab 1.10.0), what a person should look at (a person promised, a payment claim, a customer left waiting 10 minutes in opening hours, a failed check, a bot error) raised once a minute in each record, and marked right, wrong or done |
| [`records/2026-11-06-chat-insights.md`](records/2026-11-06-chat-insights.md) | Change record: the chat insight step (lab 1.11.0), each conversation read once by Claude Haiku when quiet 30 minutes and kept as a small form (services, pets, dates, price quoted, outcome, lost reason, an unanswered question), counted by `record/insights` under the judges' monthly cap |
| [`records/2026-11-06-bot-data-n8n-timings.md`](records/2026-11-06-bot-data-n8n-timings.md) | Change record: the record's data, the bot's n8n and its workflow's timings for cf-admin's Chatbot Settings (lab 1.19.0): each table's size, export by date range, removal of a range or one chat at the exact count shown with a fresh sign-in, the months kept, workflows switched off or on, and the timings written into the lab's copy only |
| [`records/2026-11-07-bot-prices-holidays.md`](records/2026-11-07-bot-prices-holidays.md) | Change record: prices worked out by code, holidays closed and the hotel owner's workflow fixes (lab 1.21.0): the reply model asks the `cotizar` price tool in the model door, Mexican holidays are refused like Sundays, the bot's dates go into Spanish, and the lab writes nine workflow fixes into its copy (one contract list for all the pets, the 2x1 line kept); `fix-workflow` writes them into an export for the real bot |
| [`records/2026-11-07-honest-numbers.md`](records/2026-11-07-honest-numbers.md) | Change record: honest numbers on the Chatbot pages (lab 1.22.0): failed AI calls by cause apart from the replies a customer never got, one line per error, typical times, no wait named as the slowest step; and the AI checks' cost: PostHog's paid judges switched off for the lab's own, cheaper ones |
| [`records/2026-11-19-audit-shipping-every-15-minutes.md`](records/2026-11-19-audit-shipping-every-15-minutes.md) | Change record: the audit log reaches R2 every 15 minutes as one object per day per run (was one per minute), and the heartbeat runs every 15 minutes (was 5); about 160 new objects a day instead of 400 |
| [`records/2026-12-05-code-tests.md`](records/2026-12-05-code-tests.md) | Change record: the nightly `code_tests` job (the Oltrem code tested for hours, reported in plain words and in full), its own slice, the runner's `scratch` and `pids` |
| [`records/2026-12-05-code-tests-page.md`](records/2026-12-05-code-tests-page.md) | Change record: the Code tests page, GitHub keys instead of deploy keys, the plan, full reports on GitHub, Claude on the server always on with a weekly fresh restart |
| [`records/2026-12-05-crm-trial-removed.md`](records/2026-12-05-crm-trial-removed.md) | Change record: the CRM trial removed (four CRMs, their People helpers, the CRM people page, their data and Cloudflare addresses), because the CRM now lives in Oltrem |
| [`records/2026-12-11-console-slim-header.md`](records/2026-12-11-console-slim-header.md) | Change record: the console's top bar slimmed to the launcher and the live status, the icon strip and phone page row removed, and the look moved toward the Oltrem kit's |
| [`records/2026-12-15-code-tests-remake.md`](records/2026-12-15-code-tests-remake.md) | Change record: complete remake of the Code tests console page (four-tab mission control, live stress trackers, per-repository analytics & flags, interactive Trends, missing-report diagnostics fallback, 14-suite catalog parity, and `< 220 KiB` `slimReport` trimming) |
| [`records/2026-12-20-code-tests-page-rebuilt.md`](records/2026-12-20-code-tests-page-rebuilt.md) | Change record: the Code tests page rebuilt from the owner's picks: Now, History and Settings, a full-page run report, and every test kind explained with what ran, how it went and sample rows |
| [`records/2026-12-24-code-tests-use-every-part.md`](records/2026-12-24-code-tests-use-every-part.md) | Change record: Code tests use every part of the kit (chains of work, the same button pressed at one moment), keep the whole browser console, upgrade a portal that has data; repeated scans cut (image `:47`) |
| [`records/2026-12-17-code-tests-run-picker-and-lab.md`](records/2026-12-17-code-tests-run-picker-and-lab.md) | Change record: Code tests reworked around a run picker (repositories and kinds of test, all ticked by default, one-run or nightly choice), a Home section, and the Oltrem lab started after code tests instead of on its own timers |
| [`records/2026-12-15-tool-canary-and-run-history.md`](records/2026-12-15-tool-canary-and-run-history.md) | Change record: the weekly `tools_canary` that proves newer scanner releases in a sealed run and moves them into the code tests (`promotes`, pins), and the Code tests page's new and fixed findings, trends and past runs |
| [`records/2026-12-15-lead-finder.md`](records/2026-12-15-lead-finder.md) | Change record: the `lead_finder` job, nightly public checks of CRM companies with a score, best offer, deals for strong leads and a daily "10 to contact" task, no Claude |
| [`records/2026-12-15-outside-scanners.md`](records/2026-12-15-outside-scanners.md) | Change record: Trivy, ZAP, Nuclei, Schemathesis and k6 in the code tests (image `:36`, suites Outside scanners and Live attacks and load), and the redesigned opened run report with a load card |
| [`records/2026-11-29-crm-trial.md`](records/2026-11-29-crm-trial.md) | Change record: four CRMs for a client trial as self-contained app groups on the current server; group keys `low_ports`, `tmpfs`, `volumes_from`; `vps app rm --purge`; the apps slice to 12G |
| [`records/2026-11-29-container-apparmor-profile.md`](records/2026-11-29-container-apparmor-profile.md) | Change record: every container runs under our own AppArmor profile `vps-container`, Podman's default plus signals inside a container under crun's stacked label, so databases can start and stop |
| [`records/2026-11-29-crm-people-all-four.md`](records/2026-11-29-crm-people-all-four.md) | Change record: the CRM people page for all four trial CRMs, with Twenty's and Monica's helpers (no email; what each CRM cannot do is not offered) |
| [`records/2026-11-29-crm-people-everyone.md`](records/2026-11-29-crm-people-everyone.md) | Change record: CRM people redone (Everyone tab, a sheet per person, edit, typed passwords, Admin sign-in; helpers 1.2.0) |
| [`records/2026-11-29-crm-people-roles.md`](records/2026-11-29-crm-people-roles.md) | Change record: CRM people access roles (Odoo's Sales levels, EspoCRM roles with a starting set, Twenty's roles; helpers 1.3.0) |
| [`records/2026-11-29-crm-people-tab.md`](records/2026-11-29-crm-people-tab.md) | Change record: a People section for the trial CRMs EspoCRM and Odoo: add people, new passwords shown once, roles, off and on, remove, without email, through a helper in each CRM's group and the admin bridge |
| [`records/2026-11-29-heartbeat-moved-to-cloudflare.md`](records/2026-11-29-heartbeat-moved-to-cloudflare.md) | Change record: the website heartbeat (`astro_heartbeat`) leaves the server for cf-admin's Cloudflare Cron; `66-jobs retire` |
| [`records/2026-11-29-app-reset-button.md`](records/2026-11-29-app-reset-button.md) | Change record: a Reset button for the trial CRMs (`app.reset`, manifest keys `resettable` and `reset_secrets`): a copy first, then empty, then started as on the first day |
| [`records/2026-11-19-npm-12-and-workers-issues.md`](records/2026-11-19-npm-12-and-workers-issues.md) | Change record: the Worker builds with npm 12 and dependency install scripts off, new versions wait 7 days, Workers Issues is on, and the server's security alerts now email (the security plan's first batch) |
| [`records/2026-11-07-install-button.md`](records/2026-11-07-install-button.md) | Change record: one-press install for WhatsApp lab updates (`app.release`): each build packs the lab into the console, the Apps page offers Install, the Worker adds the package and signs it, and the server checks, builds, health-checks and rolls back by itself |
| [`records/2026-11-07-lab-auto-install.md`](records/2026-11-07-lab-auto-install.md) | Change record: lab updates install by themselves, the server's side: cf-admin's `lab-update` job may read `releases`, `apps` and `actions/job` and start `app.release`, and nothing else (`SYSTEM_JOB_ACTIONS`); no fresh sign-in for it, the ticket names `lab-update@system` |
| [`records/2026-11-07-dates-by-code.md`](records/2026-11-07-dates-by-code.md) | Change record: dates worked out by code, not by the AI (lab 1.23.0): the customer's short dates ("el 12", "de lunes a lunes", "mañana") resolved from the bot's own today, the conversation's dates listed in order for the reply model, and the reply's day names checked and a wrong one put right before it is sent |
| [`records/2026-11-07-sizes-hours-alternatives.md`](records/2026-11-07-sizes-hours-alternatives.md) | Change record: small dogs' words, opening hours and alternatives by code (lab 1.24.0): "chiquitos", "peque" or "mini" read as small dogs so the bot quotes, a drop-off or pickup time outside the hours gets a line with them, and the nearest open days to a Sunday or a holiday come from code, the only ones offered |
| [`records/2026-11-07-hours-and-safety-settings.md`](records/2026-11-07-hours-and-safety-settings.md) | Change record: the hotel's hours, closed days and holidays as bot settings, and four safety settings for the replies (lab 1.26.0): one calendar from the settings for the checked dates, the price tool, the flags and the lab copy; a hand-over to a person with an urgent flag, an after-hours rule that books nothing as final, a longest reply, and a backup model tried once when a step's model fails |
| [`records/2026-11-06-model-compare.md`](records/2026-11-06-model-compare.md) | Change record: two models side by side and a test run in one press (lab 1.20.0): `record/compare` adds up each model and test setup (time, cost, reply length, every AI check), and `compare/start` runs the built-in six test conversations on 1 to 3 setups from the portal, one run at a time, stopped at US$1 |
| [`records/2026-11-06-own-ai-settings.md`](records/2026-11-06-own-ai-settings.md) | Change record: the record's own work in the bot's settings (lab 1.18.0): each AI judge and the insight step on or off with their model, who checks the lab's test replies, the flags' wait, opening hours and kinds, the lab's PostHog sending and English; a save of one part |
| [`records/2026-11-06-bot-settings.md`](records/2026-11-06-bot-settings.md) | Change record: the bot's settings (lab 1.17.0), the model of each of the live bot's Claude steps, the reply's effort, the cache and a monthly brake, kept with versions in each record, saved from cf-admin's Chatbot Settings page and applied by the model door from the next message |
| [`records/2026-11-06-urgent-flags-email.md`](records/2026-11-06-urgent-flags-email.md) | Change record: urgent flags by email, the server's side (lab 1.12.0): `record/urgent` lists the open urgent flags of the last day with the chat's last 4 digits and no words, and cf-admin's `bot-flags` job may read that one path of the recorder and the lab and nothing else (`SYSTEM_JOB_BRIDGE`) |

### Incidents

| Doc | What it is |
|---|---|
| [`records/incidents/2026-10-02-reboot-terminal-502s.md`](records/incidents/2026-10-02-reboot-terminal-502s.md) | Incident: 502s on terminal input and health during the planned kernel reboot; the agent now ends terminals with a reason on shutdown |
| [`records/incidents/2026-11-07-install-button-epipe.md`](records/incidents/2026-11-07-install-button-epipe.md) | Incident: the Install button showed Failed after the first three lab installs (two had worked) because `vps` stopped on an unhandled `write EPIPE` when a fast helper exited first; programs now get no input unless they need one, and a good install clears the earlier failed tries |
| [`records/incidents/2026-11-08-n8n-editor-429.md`](records/incidents/2026-11-08-n8n-editor-429.md) | Incident: the n8n editor would not open after signing in, because nginx's flood limit (20 requests a second per visitor) refused 559 of the 726 files its first load fetches; a static file is now counted per visitor and per file, and pages, sign-ins, the API and webhooks keep the limit |

### Executed plans

| Doc | What it is |
|---|---|
| [`records/plans/2026-09-29-dev-preview.md`](records/plans/2026-09-29-dev-preview.md) | Plan: the local dev preview |
| [`records/plans/2026-09-30-log-storage.md`](records/plans/2026-09-30-log-storage.md) | Plan: log storage |
| [`records/plans/2026-09-30-p1-forensic-logging.md`](records/plans/2026-09-30-p1-forensic-logging.md) | Plan: P1 forensic logging |
| [`records/plans/2026-09-30-p3-app-platform.md`](records/plans/2026-09-30-p3-app-platform.md) | Plan: P3 app platform |
| [`records/plans/2026-09-30-p4-console.md`](records/plans/2026-09-30-p4-console.md) | Plan: P4 console |
| [`records/plans/2026-09-30-p6-terminal.md`](records/plans/2026-09-30-p6-terminal.md) | Plan: P6 browser terminal |
| [`records/plans/2026-10-02-vps-metrics-consolidation.md`](records/plans/2026-10-02-vps-metrics-consolidation.md) | Plan: one Metrics page instead of History and Metrics (moved from the repository root on 2026-10-04) |
| [`records/plans/2026-10-02-vps-metrics-modernization.md`](records/plans/2026-10-02-vps-metrics-modernization.md) | Plan: the Metrics page redesign (moved from the repository root on 2026-10-04) |
| [`records/plans/2026-10-08-console-redesign-wave-0.md`](records/plans/2026-10-08-console-redesign-wave-0.md) | Plan: the console redesign's Wave 0 (tokens, building blocks, shell, emoji purge, four fixes), with the rulings made while executing it |
| [`records/plans/2026-10-08-job-controls.md`](records/plans/2026-10-08-job-controls.md) | Plan: job controls and the rebuilt Jobs page, with the rulings made while executing it |

## Meta

| Doc | What it is |
|---|---|
| [`CONTRIBUTING-DOCS.md`](CONTRIBUTING-DOCS.md) **P** | Folder map, naming, front-matter, publishing rules |
| [`_templates/doc-template.md`](_templates/doc-template.md) | The template to copy for a new doc |
| [`_templates/change-record.md`](_templates/change-record.md) | The template for the dated record every big change gets (`main.md` §4) |

## Status legend

`active` is current and maintained. `historical` is a dated snapshot kept for the record.
`draft` is in progress. `superseded` was replaced by something that shipped and is kept for
its reasoning, with a pointer at the top. `deprecated` is superseded and waiting to be removed.

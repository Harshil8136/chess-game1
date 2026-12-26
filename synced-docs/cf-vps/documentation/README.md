---
title: "Documentation Index and Map"
status: active
audience: [non-technical, ai, technical]
last_verified: 2026-12-25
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

The index of every living document and spec; dated records have [their own](records/README.md). Conventions (folders, front-matter,
what is published) are in [`CONTRIBUTING-DOCS.md`](CONTRIBUTING-DOCS.md). A test fails if a
document under `architecture/`, `security/`, `features/`, `operations/` or `reference/` is
missing from this index.

**Published or private.** Documents marked **P** are copied to the public docs mirror and
contain no identifiers. Everything else is private, so links to it do not resolve on the mirror.

## Start here

| If you want | Read |
|---|---|
| How the parts fit and where trust changes | [`architecture/OVERVIEW.md`](architecture/OVERVIEW.md) **P** |
| Who can do what | [`security/PERMISSIONS.md`](security/PERMISSIONS.md) **P** | The capability catalog, roles, floors, grants, fresh sign-in, the agent\'s own red lines, and where each rule is enforced |
| What is recorded and alerted | [`security/AUDIT-PIPELINE.md`](security/AUDIT-PIPELINE.md) **P** |
| What to resume, current state | [`program/HANDOFF.md`](program/HANDOFF.md) |
| How to ship a change | [`operations/DEPLOY.md`](operations/DEPLOY.md) **P** |
| What to do when it breaks | [`runbooks/README.md`](runbooks/README.md) |

## Architecture

| Doc | What it is |
|---|---|
| [`architecture/OVERVIEW.md`](architecture/OVERVIEW.md) **P** | Components, request path, trust boundaries, data stores |
| [`architecture/FLOWS.md`](architecture/FLOWS.md) | Diagrams: the guards, the signed call, action tickets, the terminal, the busy gate, the audit record, every switch |

## Security

| Doc | What it is |
|---|---|
| [`security/PERMISSIONS.md`](security/PERMISSIONS.md) **P** | The capability catalog, roles, floors, grants, fresh sign-in, the agent\'s own red lines, and where each rule is enforced |
| [`security/AUDIT-PIPELINE.md`](security/AUDIT-PIPELINE.md) **P** | Sources, classes, local record, R2 copy, redaction, what reaches Sentry |

## Features

| Doc | What it is |
|---|---|
| [`features/CONSOLE.md`](features/CONSOLE.md) **P** | Every console page and the capability it needs |
| [`features/ACTIONS.md`](features/ACTIONS.md) **P** | The controlled actions, the enforcement chain from the console to the root script, and the Worker's action tickets |
| [`features/JOBS.md`](features/JOBS.md) **P** | Server jobs: the busy gate every job waits on, the queue, a job's manifest and secrets, jobs with staged input, the Jobs page |
| [`features/CODE-AUDIT.md`](features/CODE-AUDIT.md) | Two parts of the code tests: the audit that reads the code in nine phases, and the portal used in Chrome |
| [`features/CODE-TESTS.md`](features/CODE-TESTS.md) | The nightly job that tests the Oltrem code for hours: what it runs, its keys, and its report |
| [`features/SALES-BOT.md`](features/SALES-BOT.md) | The sales job: what a run does, its limits, dry run and live, its report |
| [`features/RESTORE-TESTS.md`](features/RESTORE-TESTS.md) **P** | A backup copy unlocked, rebuilt and checked in a sealed container: who may run one, the checks, the lab key |
| [`features/CLAUDE.md`](features/CLAUDE.md) | Claude on the server: who may start it, the two actions, the unit that stops itself |
| [`features/BROWSER.md`](features/BROWSER.md) | The sealed Chrome for Claude: the box, its limits, the site list, what was checked (not installed yet) |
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
| [`program/HANDOFF.md`](program/HANDOFF.md) | One screen: what is true now, what is open, what to do next |

## Runbooks

| Doc | What it is |
|---|---|
| [`runbooks/README.md`](runbooks/README.md) | Symptom to runbook table |
| [`runbooks/break-glass.md`](runbooks/break-glass.md) | SSH does not work |
| [`runbooks/disk-full.md`](runbooks/disk-full.md) | The audit disk or system disk is full and sudo refuses |
| [`runbooks/tunnel-down.md`](runbooks/tunnel-down.md) | The console says the agent did not answer |
| [`runbooks/cloudflared-upgrade.md`](runbooks/cloudflared-upgrade.md) | Upgrade cloudflared by hand (it never updates itself) |
| [`runbooks/second-console.md`](runbooks/second-console.md) | The console in the Oltrem portal: its parts, keys, and how to cut it off |
| [`runbooks/restore-app-database.md`](runbooks/restore-app-database.md) | Open an old app database copy (nothing makes new ones) |
| [`runbooks/agent-rollback.md`](runbooks/agent-rollback.md) | A new agent release misbehaves |
| [`runbooks/audit-rule-change.md`](runbooks/audit-rule-change.md) | Changing audit rules after the lock |
| [`runbooks/compromise.md`](runbooks/compromise.md) | Suspected compromise |
| [`runbooks/rebuild.md`](runbooks/rebuild.md) | Rebuild the server |
| [`runbooks/key-rotation.md`](runbooks/key-rotation.md) | Replace a key or token |
| [`runbooks/ubuntu-26.04-upgrade.md`](runbooks/ubuntu-26.04-upgrade.md) | The Ubuntu 26.04 upgrade, with findings |

## Specs (dated design)

Active: these say what is being built or is the plan of record.

| Doc | What it is |
|---|---|
| [`specs/2026-09-29-cf-vps-design.md`](specs/2026-09-29-cf-vps-design.md) | The plan of record: architecture, phases P0 to P7, capabilities |
| [`specs/2026-12-25-clean-rebuild-design.md`](specs/2026-12-25-clean-rebuild-design.md) | The clean rebuild of the server: what stays, what goes, and the order |
| [`specs/2026-12-25-repo-makeover-design.md`](specs/2026-12-25-repo-makeover-design.md) | The repository makeover: the threads, what each owns and when it is done |

Built, replaced or ended, kept for their reasoning; the living page beside each says how it works now.

| Doc | Now in |
|---|---|
| [Log storage](specs/2026-09-30-log-storage-design.md) | [`LOG-STORAGE`](features/LOG-STORAGE.md) |
| [Jobs and the admission queue](specs/2026-10-07-jobs-and-admission-queue-design.md) (superseded) | [`JOBS`](features/JOBS.md) |
| [Console redesign](specs/2026-10-08-console-redesign-design.md) | [`DESIGN-SYSTEM`](reference/DESIGN-SYSTEM.md) |
| [Job controls and the Jobs page](specs/2026-10-08-job-controls-and-jobs-page-design.md) | [`JOBS`](features/JOBS.md) |
| [The Terminal's live connection](specs/2026-10-16-terminal-live-connection-design.md) | [`CONSOLE`](features/CONSOLE.md) |
| [Private app groups](specs/2026-11-04-private-app-groups-design.md) | [`ACTIONS`](features/ACTIONS.md), [`API-ROUTES`](reference/API-ROUTES.md) |
| [CRM trial](specs/2026-11-29-crm-trial-design.md), [its Reset button and People tab](specs/2026-11-29-crm-reset-and-people.md) | ended 2026-12-05 |

## Records (dated, frozen)

Change records, rulings, incidents and executed plans have [their own index](records/README.md).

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

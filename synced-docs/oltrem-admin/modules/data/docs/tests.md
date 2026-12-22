---
title: "@oltrem/data: tests"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/data/test]
---

# @oltrem/data: tests

> Part of [the @oltrem/data README](../README.md).

## Tests

In the Workers runtime, every service answered from a script.

| File | What it holds |
| --- | --- |
| `dialects.test.ts` | Each dialect's address, headers, query, answers, cursors, probes and refusals |
| `supabase.test.ts` | The Management API and a project's users, buckets, files and health; the routes' permissions and audit marks |
| `warnings.test.ts` | What each service's answer needs a look for |
| `usage.test.ts` | Neon, Turso and Upstash usage (only GETs and the API key sent); `data.services` through the routes |
| `supabase-sign-in.test.ts`, `airtable-sign-in.test.ts` | Token renewal (kept only over the credential it was opened from), refusals said, pasted tokens never renewed |
| `edits.test.ts` | Editing on a fake libSQL server running each statement on D1: keys, locked columns, Undo, Owner-only delete, 30-day copies, audit without values |
| `editors.test.ts` | Neon's and Supabase's editors: keys, read-only batches, put-back, views and locked columns refused |
| `call.test.ts` | Timeouts, redirects, bad or over-2 MB answers, IP addresses and `localhost` never called |
| `detect.test.ts` | Each service told from a paste, with refusals saying what to paste |
| `overview.test.ts` | A Supabase project at a glance: the verdict, worst first |
| `module.test.ts` | The routes beside IAM and providers: permissions, connecting, rows, Check now's cooldown, key rules, renames, removal |
| `counts.test.ts`, `glance.test.ts` | Counting per service, what is new, numbers kept; who sees questions and closed tables, how often a press counts, the daily run, a key for another host |
| `pages.test.ts` | Every page against the API's answers, a reader's view, failures staying on their page |

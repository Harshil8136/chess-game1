---
title: "@oltrem/providers: texts, tasks and people"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [modules/providers/src/work-schema.ts, work-call.ts, work.ts, work-routes.ts, work-steps.ts, held.ts, sees.ts, definitions/]
---

# @oltrem/providers: texts, tasks and people

> Part of [the @oltrem/providers README](../README.md).

Three kinds of service do one piece of work at a time: `sms` sends a text, `tasks` adds a task to a
board, `people` adds a person to a list or CRM. The work is data in `transport.work`, so a new
service is a definition and one case in `test/work-cases.ts`, with no code.

| `transport.work` | What it says |
| --- | --- |
| `calls` | One to four calls in order, with `{{job.x}}` (the cleaned inputs), `{{place}}`, `{{part.0}}` and `{{made.id}}` from the call before; `only` makes one depend on a place or on notes; `acceptedWhen`, `refusedAt` and `alsoDone` read the answer; `link` is the page to open |
| `places` | The lists that name where it can go, up to three levels, `needed` or not, and what to do when there are none. Read with the check (`LIST_CALLS`, `LISTED_MAX`), kept in `last_probe`; `stay` keeps those seen before |
| `to`, `max` | A text goes to a `phone`, a `place` or the `account`; a longer one is refused before any call |
| `said`, `fixes`, `note` | Where a refusal says why, what to do about it, and the one line to know first |

## Never twice

`providers_work` (migration `0306`) gets its row before the call, under the form's or the
automation step's own key; the same key again finds it. It ends `done`, `refused` (nothing was done,
may be tried again), `waiting` (429 or no connection) or `unsure` (no clear answer: never tried again
by itself, unless the service takes the same work twice as one). Numbers and addresses are taken out
of the kept words, and rows go after `WORK_KEPT_DAYS` (90). A 401 marks the connection's own check
failed. Nobody who left a list is put back on it. A connection sends at most `TEXTS_A_DAY` (200) texts
a day, whoever asks.

## Held while the key is wrong

An automation's piece that meets a 401 is kept (`held.ts`, migration `0309`): its input sealed with
the company's data key, until `until` (`HELD_HOURS`: a text 24 hours, a task or person a week). Once
a check passes, `release` does the most urgent first, `RELEASE_BATCH` (8) a go, each once, the rest
hourly; one past its time ends `refused`, and a busy service leaves it waiting. By hand nothing is held. `DELETE /instances/:id/work/:work`
takes one out.

## On the record it was for

An automation's piece keeps the `record` its event was about (migration `0313`). `servicesOf`
(core-module) reads them back with the record's saves to Google Drive, and `ServicesStrip` (core-ui)
puts them on one line of an invoice's and a quote's page, with card payments: fixed words, never the
recipient or what was sent.

## What the page says of it

`sees.ts` reads what leaves and comes back from the calls themselves; `test/sees.test.ts` fails on an
input nobody described.

By hand it is Try it on the service's page (`POST /instances/:id/do`); an automation has three steps,
`providers.text`, `providers.task` and `providers.person`, run as whoever published it, who must still
hold `providers.manage`. A client's own page of texts (`/crm/contacts/:id/texts`, `crm.edit`) goes
through the same desk. Around any text to a phone the CRM is asked (`texts`, `TextDesk`): it refuses a
number marked Do not contact, or whose last word of it was Stop, until they text Start or that entry
is removed, and once the text went it puts it on that client's timeline, whoever sent it.

## Tried against

Stand-ins built from each service's own documents (`test/work-cases.ts`); no real account yet.

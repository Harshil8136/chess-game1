---
title: "@oltrem/iam: errors and tests"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/iam/src/errors.ts, modules/iam/test]
---

# @oltrem/iam: errors and tests

> Part of [the @oltrem/iam README](../README.md).

## Errors

The module owns `KIT-E-2000` to `2099` (`src/errors.ts`). Another Access application's sign-in is
the core's `KIT-E-0401`; a missing grant, request, approval, review or invitation the core's
`KIT-E-0404`.

| Code | When |
|---|---|
| `KIT-E-2001` | A bad capability list |
| `KIT-E-2002` | An unknown or inactive account |
| `KIT-E-2003` | A bad scope tree (over four levels, a loop, two roots) |
| `KIT-E-2004` | A dangerous action without a fresh sign-in |
| `KIT-E-2005` | An address the door let in with no active account here |
| `KIT-E-2006` | A sign-in that was ended (by hand, by its end time, by a block or switch off) |
| `KIT-E-2007` | A change beyond the actor's standing |
| `KIT-E-2008` | A change to one's own access |
| `KIT-E-2009` | Ending the last Owner |
| `KIT-E-2010` | A grant or change that does not fit the rules |
| `KIT-E-2011` | A second person's approval missing |
| `KIT-E-2012` | An approval that does not fit |
| `KIT-E-2013` | A review closed with grants undecided |
| `KIT-E-2014` | A second company |
| `KIT-E-2015` | An invitation that cannot be used (unknown, used, withdrawn, a week old) |
| `KIT-E-2016` | An invitation taken with another address |
| `KIT-E-2017` | A sign-in while the account is blocked, with the time it ends |
| `KIT-E-2018` | A grant, override or group for an API key's account |
| `KIT-E-2019` | A second open review at one location |

## Tests

Inside the Workers runtime against the real migrations, one file per subject under `test/`; each
file's opening comment says what it proves.

The plan's `can()` timing budget is measured on the sandbox: the test runtime does not advance its
clock during a check.

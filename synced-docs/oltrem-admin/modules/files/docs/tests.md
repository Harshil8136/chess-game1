---
title: "@oltrem/files: tests"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [modules/files/test]
---

# @oltrem/files: tests

> Part of [the @oltrem/files README](../README.md).

## Tests

Under `test/`, in the Workers runtime, through the pipeline beside IAM; each file's first lines say
what it proves. `stores.test.ts` runs against an in-memory S3 bucket (`fake-s3.ts`) that answers only
signed calls. `draw`, `pdf` and `two.test.ts` in `packages/screens` run in a real browser.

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
signed calls. `draw.test.ts` in `packages/screens` places remarks in a real browser. The client
template's screens test runs an upload, a folder, a move, a link and a customer share.

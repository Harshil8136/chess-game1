---
title: "@oltrem/files: tests"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/files/test]
---

# @oltrem/files: tests

> Part of [the @oltrem/files README](../README.md).

## Tests

Under `test/`, in the Workers runtime, through the pipeline beside IAM:

| File | What it proves |
|---|---|
| `files.test.ts` | The manifest; names and depth; places and what each person sees; downloads, `Range`, the upload limit; rename, move, links, trash, restore, purge; audit without content; the storage check; customer shares |
| `access.test.ts` | The Manage access rules on their own |
| `safety.test.ts` | Zips, PDFs and names read on their own |
| `stores.test.ts` | Against an in-memory S3 bucket (`fake-s3.ts`) that answers only signed calls: signing, the six checks, uploads kept, opened, copied and purged per location; a service down (`KIT-E-2410`); a connection in use (`KIT-E-2411`); Move ten a press; Bring in once |
| `pages.test.ts` | The pages against API answers: customer shares, Copy, Undo, links, the file manager, the access review, Keep, copies, Limits and Storage forms |

The client template's screens test runs an upload, a folder, a move, a link ended by the trash, and a customer share downloaded from the account page.

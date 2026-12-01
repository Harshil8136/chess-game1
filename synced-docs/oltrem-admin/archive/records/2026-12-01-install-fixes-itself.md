---
title: "The install fixes what stops it, and a kit file out of step is refused"
status: record
owner: vendor
last_verified: 2026-12-01
sources: [the owner's install window and his ask of 2026-12-01 03:57 UTC; this commit]
---

# The install fixes what stops it, and a kit file out of step is refused

**Changed.** A stopped install is read for its cause and fixed before one more try: a kit file
that does not match its fingerprint takes the newest kit, a bad download clears pnpm's cache, a
network drop waits 5 then 20 seconds, a file in use waits 10; a full disk or an unknown cause
stops with what to do. `npm install`, every start and `npm run update` share it. The deps gate
now refuses a packed file whose fingerprint in `pnpm-lock.yaml` or `vendor/mail/oltrem-mail.json`
does not match. **Why.** On 30 November a refreshed Mail file kept its old fingerprint: every
clean install stopped, and the start file's first install never looked for the fixed kit.

**Before → after.** A stop said "fix what is above" → the install fixes the known causes itself.
A lockfile out of step with a packed file reached GitHub → `pnpm verify` refuses it.

**Checked.** `pnpm verify` (summary in the commit); the gate refuses the lockfile of e7130bf and
passes today's; the fixes tested with pnpm, git and the clock stood in for. Not checked: a real
stopped install on Windows.

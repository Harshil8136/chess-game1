---
title: "Key Shield: catch, slow and stop a stolen API key"
status: record
owner: vendor
last_verified: 2026-12-06
sources: [modules/iam/src/keys.ts, modules/iam/src/todo.ts, packages/core-http/src/app.ts, packages/screens/src/access.tsx]
---

# Key Shield: catch, slow and stop a stolen API key

**Changed.** The owner (2026-12-06) asked how a stolen key is checked, blocked and verified, and
chose batch 1 of the plan, "extremely lightweight": a good key's call does no extra database work.

| | Before | Now |
|---|---|---|
| A typo or a made-up key | a database lookup and a row each | new keys end `_<crc32>`: refused before the lookup |
| Wrong keys from one address | unthrottled, a row each | the limiter (`badkey|<ip>`, 60 a minute); past it 429 for 60 s, no lookup, one row |
| Used from another country | not noticed | learned (`seen.places`); a new one is a row and an email, or pauses the key (`placeLock`) |
| A thief testing keys found | not noticed | a decoy key never works; any call is a row, an email and Needs you |
| A leak | Rotate, then Pause, by hand | This key leaked: no-overlap secret, sign-ins ended, paused, in one press |
| Keys forgotten in systems | no end by default | Make a key picks 90 days; the maker is emailed 14 days before |

Emails come from the daily `iam.tidy`, which each alert wakes (a 15-minute job would have added
96 runs a day, past the 380 the day-of-ticks test allows): one indexed read of the audit log, the
latest alert of each kind a key, a decoy at most once an hour. No table, job, variable, binding
or dependency was added.

**Review pass 1** (codebase and free-plan threads): Rotate and This key leaked share one
`newSecret`; one `alarm` records and wakes `iam.tidy` (`TIDY_JOB`), so `autoPause` stays generic;
one wrong-keys 429; past 12 countries a key learns and writes nothing more per call.

**Owner's asks, same night.** Limits say per what (Recipients per email, Emails a day, Records
read a day; choices are numbers). With keys, the same Connect an AI app list sits beside them
(shared side column, no new markup); Make a key's tick and step numbers sit clear. P1535-P1537.
Then (05:45Z): while Stop all AI was on, keys still said Active. It is now Pause AI access /
Resume AI access; AI keys read AI paused, a Halted band leads the keys pages with Resume as its main
button for an Owner or the Vendor, and others are told to ask their Owner. P1545-P1547.
VPS key storm (107,731 calls): every check held, but each wrong-key call wrote an audit row
(59,088, 62 MB). Refusals now fold to one row a minute per address, proven key and code.
Claude's connector given `/hooks/api` signed in, then every call was refused as a program's
(403); the API's own address now answers as the AI door too.

**The 80-call test** (06:28Z): the key paused but said nothing of why. A paused key's page now
leads with why and Refused calls: the rule, counts by error, where from, the last calls. It climbs
on its own: 30 more refusals blocks it, a new country or 3 networks flags it as likely stolen
(only This key leaked clears it); each step emails. No table. Outside refusals: 5 rows a
minute all together, 200 a day, then one an hour (about 7 rows written each). A paused key's secret is refused from memory for a minute, no lookup; past 5,000 calls a day a
key pauses itself (a portal makes about 2,000), so a lost key cannot spend the day's requests;
one number for every key for now (a key's limits could hold its own later). P1550-P1551. P1548-P1549.
Edge block (his yes, 11:26Z): the fleet gives the portal's key Zone WAF Edit on its zone; one
custom rule then refuses Blocked and Flagged keys before the Worker. P1552.

**Verified.** `pnpm verify` green. Tests: checksum typo refused and old keys working, a new
country marked then pausing, a decoy refused and alerting, leaked, the 14-day email, the wrong-key
slowdown. Phone tests P1531-P1534.

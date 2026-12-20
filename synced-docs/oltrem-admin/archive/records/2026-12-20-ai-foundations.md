---
title: "AI foundations: round 16, push A"
status: record
owner: vendor
last_verified: 2026-12-20
sources: [this commit; the round 16 hand-off AI-INTEGRATION-BUILD.md, sections 4, 8, 17 and 20]
---

# AI foundations: round 16, push A

**Changed.** A new add-on, [`@oltrem/ai`](../../modules/ai/README.md) (plane 41, errors 4700),
off at first: one door every AI call passes, Workers AI by default, other providers only with a
key in Integrations, every call through AI Gateway, and spending limits reserved before each
call in one batch a trigger refuses past a cap. Each portal gets a second D1 database, `AI_DB`
(migrations from `0001`), made, migrated and backed up by the deploy; the deploy also makes the
gateway `<worker>-ai` and fills `ai.gateway_id`. Integrations gained nine AI providers with a
key check. **Why.** The owner picked AI built in, free first, with limits that cannot be passed.

**Before → after.** No AI in the portal → the door, meters, call log and settings, with no page
yet (the panel and six pages are push B).

**Checked.** Tests: the meter (50 calls at once against a $0.10 cap, exactly 14 pass), the door
(free and paid roads, streams, fallbacks, limits), the CLI's two databases, the gateway and the
backup; a security review's fixes (an unreadable paid answer charged in full, text outside ASCII
held a token a character, a provider's refusal kept as status and type only, the block list on
the free fallback); `pnpm verify` in the commit message. Phone tests P2480-P2483. Not checked: a live call
on Cloudflare (Workers AI, the gateway's create body, Unified Billing's model names), the
providers' check addresses other than OpenRouter's and xAI's, and a restore of the AI database
(the restore and drill still copy only the main one).

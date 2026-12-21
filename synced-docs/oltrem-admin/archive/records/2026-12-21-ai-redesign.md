---
title: "AI redesign: round 16 push E, and the round 21 look"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit; the owner's verdict on the Ask AI panel and AI pages, 21 Dec]
---

# AI redesign: round 16 push E, and the round 21 look

**Changed.** Ask AI now reads through the same tools the API-keys door gives outside AI apps
(guide, list_endpoints, read, the find and list tools), in process and as the signed-in person:
read only, never a change tool or what_changed, sections in `ai.modules_off` and the AI and MCP
sections refused, at most 6 calls, 40 KB and 100 rows a turn, results fenced as data. The door's
shape moved out of core-http `app.ts` into `mcp-portal.ts`, shared by keys and people
(`person-door.ts`). Reading records is on by default (`ai.data_access`, `ai.data.read` for
everyone); contact details stay masked; money shows only to a role that reads invoices, quotes
or expenses. The default free model is GLM 4.7 Flash (tool calling, 131k context). The panel and
the Assistant page share one chat script (empty state with suggestions, answers with sources,
Do it cards, history, a model menu with the slots' models from `/boot`). Usage, Logs, Models,
Knowledge and Settings were redesigned (tiles with meters, outcome chips, slot cards with a
Change dialog, a library table, grouped settings with a Halted band).
AI is on from the start for every new portal (it left the parts off at first; the three live
portals already had it on, their AI databases made and set up), and the sweep job sleeps 6 hours
while nothing is unfinished.
**Why.** The owner judged the panel and every AI page "extremely horrible" and asked for the
API-keys tools; he chose records on by default (card, 06:08Z) and asked that every portal get Workers AI with no
step (08:29Z).

**Before → after.** Home-made search and read, records off → the door's own tools, records on
within each person's rights. Old panel and pages → one chat, redesigned pages.

**Checked.** Module and core-http tests; a template test runs a real ask through the door with a
stand-in model; screenshots at phone and computer, light and dark; `pnpm verify` in the commit
message. Phone tests P2760-P2765. Not checked: a live model choosing tools on Cloudflare. Left:
Knowledge has no Remove (no delete route); Logs shows a short id, not a name.

**Round 21 (the owner's pick from the picker thread, 10:01Z).** The AI mark is a set of drawn
marks (`core-ui/src/ai-marks`, generated `AI_MARKS`; `settings.ai_mark`, default Genesis core
spark) with CSS-only motion for idle, working, done and problem (`/ui/ai-motion.js` only swaps
states). The panel is an aside that pushes the page on a computer (open, a rail, closed; width by
its edge) and a sheet from below on a phone; it loads its chat lazily (`/ui/ai.js` 5 KiB shell,
`ai-chat.js`, `ai-text.js`, sheet `ai-panel.css`). `/ask` streams NDJSON (steps, tokens, blocks,
done with usage) when asked; `/boot` adds the first name, the models menu, today's neurons and
three suggestions. Activity replaces Usage and Logs (`/api/ai/activity`); Limits sits under the
Settings tab; Appearance has an AI tab (mark, motion, steps, how answers arrive, model shown).
No "free" anywhere: the provider's logo and "Workers AI allowance". Checked: module and template
tests, screenshots of Activity, Assistant and Appearance at phone and computer with test calls.
Not checked: a live stream on Cloudflare. Phone tests P2760-P2765.

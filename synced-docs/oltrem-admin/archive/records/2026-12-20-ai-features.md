---
title: "AI features: round 16, push C"
status: record
owner: vendor
last_verified: 2026-12-21
sources: [this commit; the round 16 hand-off AI-INTEGRATION-BUILD.md, sections 9, 10, 15 to 18]
---

# AI features: round 16, push C

**Changed.** Phase 1 features. Automations: the AI step runs (round 15's `AutomationAi`), and
each automation has AI helpers (Describe it gives a draft that passes the schema and checks,
never saved; Explain; Suggest). CRM contacts and deals: Summarise and Suggest a next step, with
"Add this task". With "AI may read records" on, the chat may search and read the portal's own GET
routes as the person (six calls, masked unless personal access is on and held). With
`ai.actions.run`, a reply may carry Do it cards: summary, method, route and the body it sends,
with Do it, Practice and Skip; a change runs in process as the person and its audit row says
`via: ai`. The panel gained the model chip (quick, writer, thinker) and History. A daily job
refreshes model lists and prices (New and Retiring on the Models page), reading the price file
at the brand CDN, which a weekly GitHub Action builds (the owner's Actions-minutes rule).
Fix found in production: a page's read-replica bookmark (the main database's) was handed to AI_DB
too, which refused it, so AI said "AI is being set up" on page loads; the bookmark is now `DB`'s alone.
**Why.** The owner's approved scope for push C.

**Before → after.** AI answered from guides only → AI helps in Automations and CRM, may read
records and propose changes a person presses.

**Checked.** A security review, fixed before the push: an encoded `..` refused in every route a
card or tool names; cards honour the MCP door's held fields (CRM owner, stage, status), never
answer an approval, never touch a section in `ai.modules_off`, and money, mail and campaign
changes go to Approvals; untrusted text cannot close the data fence and an AI step's prompt sits
in the system message; CRM summaries hide contact values without personal access; the AI helpers
need `ai.assistant.run`; the price file must be https, under 100 KB, entries checked, alerts
capped. `pnpm verify` in the commit message. Phone tests P2520-P2529. Not checked: a live model
answer on Cloudflare (locally Workers AI needs a sign-in). Left: Mail's Draft reply and Summarise
need an option in the Mail package (oltrem-mail); a held card is not run again after its yes.

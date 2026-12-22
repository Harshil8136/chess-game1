---
title: "Every Email and Campaigns page redrawn"
status: record
owner: vendor
last_verified: 2026-12-22
sources: [modules/email/src, modules/campaigns/src, modules/mail/src/inbox-pages.tsx, modules/mail/src/mailbox-parts.tsx]
---

# Every Email and Campaigns page redrawn

**Changed.** The layout and the way to act on every page of Email and Campaigns; no table, no send
path and no consent rule. New files hold what grew too long: `deliverability-tabs.tsx`,
`domains-page.tsx`, `service-rows.tsx`, `mailbox-parts.tsx`. A list has its own address,
`/campaigns/lists/:id`; `/email/lists/:id` and `?tab=audience&group=` go there.
**Why.** The owner: Audience was "very broken", and the pages' "design, how it looks, how to
interact all looks wrong".

| Page | Before | After |
|---|---|---|
| Inbox | three-line cards, a yellow box over them | one line a mail, one slim warning line |
| Conversation, reply | boxes in boxes, two toolbars | one column, a reply bar that opens |
| Campaigns | tiles over a list | a table, the day's room in one line |
| Builder | six cards one under another | a checklist beside the live preview |
| Audience | loose tables, four buttons on the folder row | Lists and Groups side by side, then People |
| Import | one long form | three numbered steps, then the result in counts |
| Deliverability | one long page and two others | four tabs |
| Email settings | cards of forms | sections with a menu beside them |
| Mailboxes, Labels | forms above the list | the list, a button, a menu on each row |

**Checked.** `pnpm verify`; every page in a filled local portal at 1440 and 390 px, light and dark.
Not checked: a real provider's answer on these pages, and a phone in the hand.

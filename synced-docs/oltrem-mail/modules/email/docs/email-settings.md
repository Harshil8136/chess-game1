---
title: "@oltrem/email: the Email settings page"
status: living
owner: vendor
last_verified: 2026-12-20
sources: [modules/email/src/settings-page.tsx, modules/email/src/settings-sections.ts, modules/mail/src/settings-sections.ts]
---

# @oltrem/email: the Email settings page

> Part of [the @oltrem/email README](../README.md). Phase 4 of the email rebuild: one page, `/email/settings`.

Left, the sections (a sideways chip row on a phone); each scrolls the page to its anchor. On top,
until it is done, "Setup: N of 6 done" with the steps that are left.

| Section | Anchor | What it holds |
|---|---|---|
| Sending services | `#services` | One row for each connected service: name, role tag (Main for the active one, Backup for a failover), status word. A row opens the Email services page |
| Domains and addresses | `#domains` | The sending domains with their state, and the settings `email.from_address`, `email.from_name`, `email.undo_seconds`, each with its own Save |
| Mailboxes and forwarding | `#mailboxes` | Only when the mail add-on is in the Worker: each mailbox with its address, who reads it, its copy and auto-reply; a forwarding copy to Gmail warns that Gmail may refuse forwarded spam and offers notifications |
| Rules and blocking | `#rules` | Only with the mail add-on: the rules, the blocked senders and the labels rules put on; editing stays on the mailboxes page |
| Quick replies and signatures | `#replies` | Links to Templates and to each address's signature |
| Campaign defaults | `#campaigns` | Every setting of the campaigns module, from the kit's settings list |
| AI helpers | `#ai` | Each helper a switch, off and disabled, "Coming soon", with the caps (50 calls a day for the portal, 10 for each person). Nothing is saved and nothing runs |

## The checklist

Computed, never stored (`setupSteps`): a service is active; every sending domain passes; a sending
address is set; every domain's replies check passes; `quotes.business_details` holds a street and
a city; every domain's DMARC check passes with the policy quarantine or reject. A state the page
could not read counts as not done. The band is gone when all six are.

## What it reads

Two requests: `GET /api/email/health` (the services and each domain's stored checks, no provider or
DNS asked) and `GET /api/settings/values` (the kit's settings, once). A setting saves through
`PUT /api/settings/values/:key`, one write for each change, only for keys of `email.` and
`campaigns.`. A row a person may not change shows disabled with "Contact your administrator".
The page draws no folder pane, so the pane's own requests are not made.

## How an add-on adds a section

The email module never imports the add-on. The add-on calls, as it loads (the way it calls
`addMailFolders`):

```ts
addSettingsSection('mailboxes', async (api) => ({ rows: [{ name, hint, state, word, href, warn }], manage }));
```

`section` is `services`, `mailboxes`, `rules` or `replies`; a source returns `SettingsRow`s, links
and whether the person may manage, or `null` to add nothing. Mailboxes and Rules are drawn only
when something is contributed to them. Each source costs the requests it makes, only while the page
is open: the mail add-on's two sections share one read of the mailboxes and one of the rules.

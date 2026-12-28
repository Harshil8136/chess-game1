---
title: "@oltrem/email: the Email settings page"
status: living
owner: vendor
last_verified: 2026-12-28
sources: [modules/email/src/settings-page.tsx, modules/email/src/settings-sections.ts, modules/email/src/settings-frame.tsx, modules/mail/src/settings-sections.ts]
---

# @oltrem/email: the Email settings page

> Part of [the @oltrem/email README](../README.md). One page, `/email/settings`.

Every page under it wears one frame (`inSettings`, `src/settings-frame.tsx`): a row of the
settings' parts, this one marked, the page's own button at its end. An add-on puts its pages there
with `addSettingsParts`. On the first page, until it is done, "Setup: N of 6 done".

On the left (on a phone, on top) stands what a customer sees: the sending name and address as an
email, followed as they are typed (`/ui/ems.js`), who sends it, and if inboxes trust its domain. The
parts stand beside it, their names in the margin and one line between two of them:

| Part | Anchor | What it holds |
|---|---|---|
| Who your email comes from | `#from` | `email.from_address`, `email.from_name`, `email.undo_seconds` |
| Sending services | `#services` | One row for each connected service: name, role tag (Main for the active one, Backup for a failover), sent today, status word |
| Domains | `#domains` | The sending domains with their state and how many checks pass |
| Mailboxes and forwarding | `#mailboxes` | Only with the mail add-on: each mailbox, who reads it, its copy and auto-reply |
| Rules and blocking | `#rules` | Only with the mail add-on: the rules, blocked senders and rule labels; changed on the mailboxes page |
| Limits | `#limits` | `email.hourly_limit`, `email.keep_months` |
| Campaign defaults | `#campaigns` | Every setting of the campaigns module |

## Saving

One Save floats at the bottom centre: the kit's `SaveLine` with `/ui/sl.js` and
`/ui/lf.js`. Each setting is a form of its own (`k:<key>` its type, `v:<key>` its value), so Save
sends only what changed, Undo sends the old value back, and a refused value stays marked with its
reason. Its post is answered in JSON when it carries `x-oltrem-part`, with a page without scripts.

## The checklist

Computed, never stored (`setupSteps`): a service is active; every sending domain passes; a sending
address is set; every domain's replies check passes; `quotes.business_details` holds a street and
a city; every domain's DMARC check passes with the policy quarantine or reject. A state it
could not read counts as not done. The band is gone when all six are.

## What it reads

Three requests: `GET /api/email/health` (the services and each domain's stored checks, no provider or
DNS asked), `GET /api/settings/values` (the kit's settings, once) and `GET /api/email/usage` (sent
today). A setting saves through
`PUT /api/settings/values/:key`, one write for each change, only for keys of `email.` and
`campaigns.`. A row a person may not change shows disabled with "Contact your administrator".

## How an add-on adds a section

The email module never imports the add-on. The add-on calls, as it loads (the way it calls
`addMailFolders`):

```ts
addSettingsSection('mailboxes', async (api) => ({ rows: [{ name, hint, state, word, href, warn }], manage }));
```

`section` is `services`, `mailboxes` or `rules`; a source returns `SettingsRow`s
and whether the person may manage, or `null` to add nothing. Mailboxes and Rules are drawn only
when something is contributed to them. Each source costs the requests it makes, only while the page
is open: the mail add-on's two sections share one read of the mailboxes and one of the rules.

## What customers see

The kit's page `/settings/customers-see` lists the letters and pages customers get. The client file
names them in the option `views` (`CustomerView`): each module draws its own with invented data, by
the code that makes the real one, and only parts that are on are listed. A letter carries its `id`
(`invoices.sent`), the customer's `first` name, and `written` when a person wrote its `say`.

The company's own words are one setting, `email.letter_words`: by letter, a greeting (`title`), `say`
and a last line (`end`), 300 characters each, `{first name}` the one blank. `compose` puts them in
the drawn letter and in its plain copy (`letter-words.ts`), where they are escaped like the rest. An
empty line is left out; an empty greeting is the standard one.

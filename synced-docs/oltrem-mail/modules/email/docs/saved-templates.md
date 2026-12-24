---
title: "@oltrem/email: saved templates and saved lists"
status: living
owner: vendor
last_verified: 2026-12-23
sources: [modules/email/src/templates.ts, design.ts, sanitize.ts, lists.ts, people.ts, clean.ts]
---

# @oltrem/email: saved templates and saved lists

> Part of [the @oltrem/email README](../README.md).

## Saved templates

Letters and designs the company builds on Email, Designs (Campaigns' Designs tab, `/campaigns?tab=designs`; `/email/templates` answers 301), kept in D1 (unlike
the typed templates, which are code). A row filters them (all, for Write, for campaigns, with code,
archived); one opens to Edit, Preview (phone, desktop, dark) and Versions.

- **Where used** (`uses`, migration `0054`): `everyday` (Write), `bulk` (campaigns) or `both`; a
  campaign refuses a Write-only one. A design's `purpose` (newsletter, offer, onboarding, sales; migration `1036`) is the Designs chips. A **letter** is a quick reply (shared, or `personal`: only its author sees it, migration `1033`, `owner`): subject and words with Write's
  marks. A **design** for Write has a **message** block (or `{{message}}` in pasted HTML) where
  Write's words go; checks warn when a campaign design has one; Write-only designs carry no campaign footer. Write counts uses (`used_count`, `used_at`), most used first.
- **Code.** A code block (HTML, cleaned like pasted HTML) is added or changed only with
  `email.templates.html`; others see it locked (move or remove, never change or copy). On Write it needs `email.write.code`.

| Part | What it does |
| --- | --- |
| Blocks | Banner (the logo on the company's colour), heading, text, button, image, two columns, figures (`Label: value` lines), divider, space; 40 at most, each kind's fields and limits as data in `BLOCK_FIELDS`. `renderDesign` builds phone and dark-mode table HTML, a hidden preview line, the bulk footer and plain text. Every value escaped |
| An email's own | A written email may carry `design` {preheader, accent, blocks} and no template (`POST /written`, `/write`; `draft-design.ts`): no code, pictures only at the portal's address, every fault named by block and field. Left out, a draft keeps it; `null` goes back to words. It lies in `email_written.fields` |
| Pasted HTML | With `email.templates.html`. `sanitizeEmailHtml` drops scripts, frames, forms, SVG and their content, unknown tags (keeping words), unlisted attributes and `on...` handlers; links must be http(s), mailto, tel, `#` or a merge field, images https or small inline. Unsafe CSS declarations go (`cleanCss`); font `@import`s, safe Outlook conditionals, ids and `xmlns` stay. |
| Merge fields | `{{first_name}}` or `{{first_name\|there}}` in the subject, preview line and every block; other tools' spellings (Mailchimp, Brevo, Liquid, `{x}`, `${x}`, `%x%`) name the same field (`fieldSpellings`). Values are escaped into HTML. `readList` and `merge` live in `src/people.ts` (re-exported by `@oltrem/campaigns`) |
| The checks | On every view, with sample values: subject, preview line, words, Gmail's 100 KB cut, whole https links and images, every image described. Each `pass`, `warn` or `fail` (fix before sending to many) |
| Versions | Each changing save is a version (30 kept, `VERSIONS_KEPT`); the same person's saves within ten minutes of an untested version change it. An old one previews and comes back as new. A save over a newer version is `KIT-E-1509`; a refused save keeps what was typed, and Test and Copy save it first |
| The preview | `GET /templates/:id/preview`, a page that runs nothing and loads only https images, framed with `sandbox` |
| The test | Sent at once to the signed-in person, from their default bulk sender; kept as `email.template-test` with its reports. It marks the version tested |
| Archive | Never deleted; it can come back |

`createEmail(...).templates.design` hands a send a template's current or named version. Audited:
`email.template-add`, `-save`, `-copy`, `-archive`, `-restore`, `-revert`, `-test`.

## Saved lists

The people bulk mail goes to, on Campaigns, Audience (`/campaigns?tab=audience`; `/email/lists` answers 301).

| Part | What it does |
| --- | --- |
| The page | Lists and groups as rows with when each was last used; everyone is one line; people show on a search or a press. **New group** is one sentence (`group-rule.ts`): who, since when, and what more; it counts at each pick, then **Write to them** or **Keep as a group** |
| Filling a list | A CSV (1 MB, `readCapped`; `readList` finds the address column by heading or by values; other columns are merge fields; past 30 the needed first, the rest named) or typed or pasted addresses (`typedCsv`: lines, commas, semicolons or tabs, `Name <address>`). Adds, updates repeats, or replaces all. 50,000 people a list (`LIST_PEOPLE_MAX`) |
| Adding, on the page | **Contacts** and **Add contacts**: **From your contacts** (the CRM or Customers, by right), **Upload a file** (`GET /lists/sample`), **Paste addresses**, **From your email** (`GET /lists/:id/suggestions`). Each asks **Permission to email them** |
| The reason | Asked at every import: `asked`, `customers` or `other` with a note. Each person keeps it, with who and when |
| What an import says | Added, updated, repeated and refused, the first 20 refused, how many are on the do-not-mail list, the merge fields |
| The do-not-mail list | Read at every send; such a person stays, shown as never mailed with why. Counts are at most 15 minutes old |
| Cleaner lists | A likely typo of a big service (`gmial.com`) or a fake ending (`.con`) is corrected and named (`likelyDomain`, `src/clean.ts`; `fix=0`: kept). Shared inboxes (`info@`) are marked and mailed; no-reply ones left out. The job `email.servers` looks up each new domain's mail servers, 5 a run, again after 30 days (`SERVERS_FRESH_MS`); a domain with none or a null MX marks its people `unreachable`. |
| Finding and tidying | By address start or name, 50 a page; **Remove** asks first; forget an address on every list; archive, restore or delete a list |
| A refused paste | Keeps what was typed (`KIT-E-1514`) |
| Downloading | A CSV with merge fields, reason and do-not-mail flag, with `email.lists.export` and a fresh sign-in; audited |

`createEmail(...).lists.people` hands a send its people a page at a time. Audited:
`email.list-add`, `-update` (with `changes`), `-import`, `-remove-person`, `-forget`, `-archive`,
`-restore`, `-remove`, `-export`.

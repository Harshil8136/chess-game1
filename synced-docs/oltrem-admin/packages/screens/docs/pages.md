---
title: "@oltrem/screens: the pages, Home to forms"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/screens/src/screens.tsx, start.tsx, look-page.tsx, looks.ts, parts.tsx, section-settings.tsx, records.tsx, forms.tsx]
---

# @oltrem/screens: the pages, Home to forms

> Part of [the @oltrem/screens README](../README.md).

## The pages

| Path | Shows | Reads |
| --- | --- | --- |
| `/` | The Vendor before a company exists: the company form, its first Owner the one setup named (`GET /api/iam/setup-people`). Anyone else: Home built from the parts that are on, never empty (`HomeBody`). Head: date, greeting, the day in one sentence (`daySentence`, rules, no AI), up to three count pills to pages, and period chips Today, 7 days, This month, Quarter (`?period=`, 7 days by default). Up to four tiles (`HomeTiles`: a figure, a note against the same days last period, ten bars; first selected; the pencil opens the tile picker, kept in the person's prefs `tiles`); a chart of the selected tile this period against last; Needs you with up to two buttons a row, shown only if the person holds the capability (`/do/needs-you`) and See all; Today (calendar readers, by time) beside a side list (new clients, files); one health line (`HealthLine`, Status to `/health`); the setup card while a step is open (`SetupCard`: X of Y, a meter, the next step with Start; `POST /do/get-started`; Hide). A new portal with nothing to show reads "Welcome to your portal": the big setup card (next three steps, the kind of business inside it) and the health line. What changed (`audit.since`, **Mark as seen**, `POST /do/seen`) | `/api/iam/me`, then each module's `onboarding`, `todo` and its figures `GET /api/<module>/home[/<id>]?period=` together; `/api/users/me/seen`, `/api/audit/since?at=`, `POST /api/users/me/prefs` |
| Any module page, `/records`, `/forms` | Before the company exists: the company form (the Vendor) or "This portal has no company yet"; the portal's own pages still open | `/api/iam/me`, `/api/iam/setup-people` |
| `/search?as=json&q=` | The palette's JSON after a 250 ms pause, two letters on: sections (name, line, `keywords`), settings, roles, locations, then each module that searches as the person. Each `NAV` entry's `actions` show under Actions (five before typing); `?open=<id>` opens a page's dialog once | each `/api/<module>/search` |
| `/look` | **Appearance**, four tabs, no reload: own picks show at once and in the live preview, kept on Save (`oltremPrefsSet`); for everyone waits in a bar until Publish (`PUT /api/settings/look/…`, `look.lock` for a Lock); the Menu tab saves `PUT /api/settings/menu`. `GET /look/logo-colours`; `/ui/look.js`, `/ui/look.css` | `/api/iam/me?holds=` |
| `/notifications?show=&before=` | All or Unread, Mark all read, 30 a page, each module's channels; `/notifications/:id` marks read and opens; Keep portal emails in your main inbox (`gmail-filter.xml`, `portal-contact.vcf`, `POST /notifications/primary-test`) | `/api/users/me/notifications`, `.../choices`, `GET /api/email/primary`, `POST /api/email/primary/test` |
| `/settings/home` | Settings home, the set's first tab, for `settings.read`: search and a tile for each area the person may open (People and access, Look and brand, Apps, Features, Health, System), and beside them Needs you and Working (features off, with Turn on). Nothing is read from the database that All settings does not read | `/api/iam/me`, memory |
| `/settings/section/:id?show=changed&q=` | A section's Settings tab (`section-settings.tsx`), last in its row: its parts' options and extras, then a card of settings per part with the Settings page's rows, Save bar, Changed and search (no figures or jump list under eight); then **Set up**, the pages opened under it (`under`). Forms send `to`. Shown to an Owner, the Vendor, or anyone who may open a page under it | `/api/settings/values`, `/api/settings/parts` |
| `/settings/parts?q=` | Features, for `settings.parts` holders: search; one card, a group per area ("n of m on"), switches that act at once (`/ui/features.js`: one PUT per 1.5 s of presses, Undo toast, one dialog before a switch-off that takes others); extras indented; core parts folded; no script: a form (`?also=`) | `/api/settings/parts`, `PUT` |
| `/start?kind=&done=` | Set up for your business, for `settings.parts` holders: kinds as chips (Services by appointment, Shop, Office, Field team, Something else); then each optional module as a ticked chip (what the kind uses); what the press also makes (roles Admin and Member, the starter list), and **Set up the portal for this**. One save, then what is missing is made; again makes nothing twice and deletes nothing; a failed step is named; under 30 queries. Then the next steps | `GET`, `PUT /api/settings/parts`, `/api/iam/roles`, `/api/iam/capabilities`, `/api/records/lists` |
| `/setup/company` | The first Owner's invitation link with Copy; a refusal keeps what was typed (`companyRefusal`) | `POST /api/iam/tenant` |
| `/accept?token=` | The invitation and Accept (to `/?done=joined`); a refusal shows its title, detail and next step; an unusable or other-address invitation offers no Accept but a way to sign in as someone else (`SignOutToSwitch`) | `POST /api/iam/invitations/accept` |
| `/records` | Visible lists with records and location; Create list where allowed | `/api/records/lists` |
| `/records/new` | Name, location, a starting shape (blank, contacts, tasks, stock, orders, equipment) | `/api/records/lists` |
| `/records/:id?q=&field=&value=&sort=&dir=&page=` | Records searched, narrowed by chips, sorted, paged; add and Add from a spreadsheet | `/api/records/lists/:id`, `items` |
| `/records/:id/items/:item` | One record with who added and changed it; change and Remove | `.../items/:item` |
| `/records/:id/fields` | The designer (`field-designer.tsx`, shared with Forms): fields with up, down, Remove; Add a field; name and location; Remove an empty list | `/api/records/lists/:id` |
| `/forms` | Visible forms with new answers and whether open; Make a form where allowed | `/api/forms/forms` |
| `/forms/new` | Name, location, a starting shape (contact us, quote request, feedback, sign-up, blank) | `/api/forms/forms` |
| `/forms/:id?view=&mine=&q=&page=` | The inbox: status chips with counts (to do, new, open, done, all, Unread), unread in bold, the person's own, search, paged; Try, design, download | `/api/forms/forms/:id`, `entries` |
| `/forms/:id/entries/:entry` | One answer; Take it, Let it go, Mark new, open or done; notes and email replies; Remove; read for the team on view (`data-seen`), Mark unread | `.../entries/:entry`, `.../read` |
| `/forms/:id/design` | The website code, a new address, fields, settings (name, line, open, after-send page, who is told, location), Remove | `/api/forms/forms/:id` |
| `/forms/:id/try` | The form as a website shows it | `/hooks/forms/:key` |

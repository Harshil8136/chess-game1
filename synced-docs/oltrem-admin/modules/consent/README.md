# @oltrem/consent

Website consent: what each visitor answered in the privacy box of the company's websites (all,
essential only, parts), a record nobody can change, with the box's version. An
optional add-on, off at first; not Email's marketing consent. Pages under Customers.

`createConsent<Env>({ index, bindings, webApps })`: no new binding, secret or job. Bit plane 53, at the
company: `consent.read` (see), `consent.manage` (websites, keys, boxes) and `consent.export` (print,
save, download; audited; at first the Owner's only).
Errors `KIT-E-56xx`.

## The box

A website keeps its own box, or shows the one made here. Refuse and accept look the same.

- Each save is a new version, never changed after; every record names the version its visitor saw.
  Who, when and what changed is in the audit log (`consent.site-box`).
- `GET /hooks/consent/<page key>/box` is the box as one script. It reads KV, never the database; a
  change shows in about 10 minutes.

## Connecting a website

`/consent/websites/new`, then `/websites/:id/set-up`: address, whose box, the code for its kind
(`kinds.ts`, `steps.ts`), the check. Kept in `consent_sites.setup` (`PATCH /sites/:id/set-up`).

- `POST /sites/:id/look` reads the home page once a press (saved host or its www, https, 200 KB,
  5 seconds apart): proof of the code, not of whose website it is.
- GitHub: an issue the person sends, or a task for an AI tool; no access, never the server key.

## What a website sends

`POST /hooks/consent/<page key>`, or `/hooks/consent/server` with `Authorization: Bearer <server key>`
(addresses end up in logs). No sign-in, JSON as plain text (no `content-type` from a browser):

| Field | What it is |
|---|---|
| `answer` | `all`, `essential` or `some`: the only one needed |
| `parts` | with `some`, what was allowed, such as `["analytics"]` |
| `id` | the website's id of this answer: sent again, it is kept once |
| `ref` | the visitor's random reference, the same at each change of mind |
| `before` | the answer before, for one this portal never had |
| `seconds`, `page` | until answered; the page, only its path kept |
| `words` or `version` | what a website's own box said, or the version of the box made here |
| `at`, `country`, `region`, `device`, `system`, `browser`, `network`, `robot`, `ray` | only with the server key |

| | The page's key | The server key |
|---|---|---|
| Where | in the page, so anyone can read it | a secret of its server, shown once as `address#key`, kept as a hash |
| Takes | one answer a call from that website (`Origin`); time, place and device are the edge's | `{"answers": [...]}`, up to 50, oldest first, at most 400 days back |
| A UTC day | 1,000 answers, 2 new texts; 20 an hour from one address, counted in memory | 2,000 answers |

The portal takes 4,000 a day, the last 1,000 from visitors only.
`{"test": true}` keeps no record. 202 kept; 400, 413, 422 no answer; 403 another website; 404 no such key; 429 too many.
A script can pose as a browser; a new key ends it.

Never kept: a name, an email, an IP address (whole or part), a city, the browser's full text.

## What goes with a record

- Kept as it comes in: `robot` (`known` to Cloudflare, a `program`, or from a `hosting` company; `''`
  no sign), and the internet company (`network`), only where analytics is allowed.
- Read once the whole record is opened, `/records/:id/seen` (`webApps`): its visits in PostHog, while the latest answer allows
  analytics, for `analytics.read`; and what Cloudflare did with request `ray`, for 30 days.
- PostHog knows an answer by its `id`, as `record` on `consent_record` (the box made here) or
  `privacy_choice` (a website's own); else by its page and second.

## How it is kept

| Part | What it is |
|---|---|
| Records | `consent_records`, one row an answer; two years, then the log archive (`logs`) |
| Versions | `consent_wordings`: each box or text once a website, numbered |
| Totals | `consent_daily`: one row a day and kind of answer: no graph reads the records; kept |
| Websites | `consent_sites`: at most 30 in use; a removed one takes no more, records stay |
| Cost | a visitor reads no row; an answer reads one and writes about seven; a page is one batch |

`GET /overview` (`days` 7 to 365), `/records` (`.csv`, 2,000 a file, the next by `x-next`),
`/records/:id` (`by/<number>` in PostHog), its `/paper` to print, `/sites`; changes are `POST` or `PATCH` under `/sites/:id`.

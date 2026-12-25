# @oltrem/consent

Website consent: what each visitor answered in the privacy box of the company's websites (all,
essential only, or parts), kept as a record nobody can change, with the version of the box shown. An
optional add-on, off until switched on; not Email's marketing consent, nor the requests of
`@oltrem/privacy`. Pages (`/pages`): `/consent`, `/records`, `/websites`, under Customers.

`createConsent<Env>({ index, bindings, webApps })`: no new binding, secret or job. Bit plane 53, at the
company: `consent.read` (see, download) and `consent.manage` (the websites, their keys and boxes).
Errors `KIT-E-56xx`.

## The box

A website keeps its own box, or shows the one made here (Websites, Edit the box): words, buttons,
place, light or dark, colour. Refuse and accept always look the same.

- Each save is a new version, never changed after; every record names the version its visitor saw.
  Who, when and each word before and after are in the audit log (`consent.site-box`).
- `GET /hooks/consent/<page key>/box` is the box as one script. It reads KV, never the database, and
  Cloudflare and the browser keep it 5 minutes, so a change shows within about 10.

## What a website sends

`POST /hooks/consent/<page key>`, or `/hooks/consent/server` with `Authorization: Bearer <server key>`
(an address ends up in logs). No sign-in, JSON as plain text (no `content-type` from a browser):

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

The portal takes 4,000 a day in all, the last 1,000 from visitors only.
`{"test": true}` marks the website as working and keeps no record. 202 kept; 400, 413, 422 not an answer; 403 another website; 404 no such key; 429 too many.
A script can pretend to be a browser, up to the limits: a new key ends that, and a text not the
website's can be set aside.

Never kept: a name, an email, an IP address (whole or part), a city, the browser's full text.

## What goes with a record

- Kept as it comes in: `robot` (`known` to Cloudflare, a `program`, or from a `hosting` company; `''`
  no sign), and the internet company (`network`), only where analytics is allowed.
- Read when a record is opened, `/records/:id/seen` (`webApps`, the company's own connections): its visits in PostHog, one query, only while the visitor's latest answer allows
  analytics and for `analytics.read`; and what Cloudflare did with request `ray`, for 30 days.
- PostHog knows an answer by its `id`, as `record` on the event `consent_record` (the box made here
  sends it) or `privacy_choice` (a website's own), only when analytics was allowed.

## How it is kept

| Part | What it is |
|---|---|
| Records | `consent_records`, one row an answer; two years, then the log archive (`logs`) |
| Versions | `consent_wordings`: each box or text once a website, numbered |
| Totals | `consent_daily`: one row a day and kind of answer, so no graph reads the records; kept for good |
| Websites | `consent_sites`: at most 30 in use; a removed one takes no more and its records stay |
| Cost | a visitor reads no row; an answer is one read and about seven rows written; a page is one batch |

`GET /overview` (`days` 7 to 365), `/records` (`.csv`, 2,000 a file, the next by `x-next`; the page joins them),
`/records/:id` and its `/paper` to print, `/sites`; changes are `POST` or `PATCH` under `/sites/:id`.
Nobody counts who saw a box, so there is no rate of answering.

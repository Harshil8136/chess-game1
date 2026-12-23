---
title: "Where the build differs from the plan's revisions"
status: record
owner: vendor
last_verified: 2026-11-02
sources: [docs/plan.md]
---

# Where the build differs from the plan's revisions

Where the build differs from the letter of a revision, each approved by the owner that day:

| Revision | As written | As built | Why |
|---|---|---|---|
| 1 | Free mode on a 401 or 403 | Only when the answer names the plan or the missing right | An error must not choose a mode (R-10) |
| 2 | Two fields for every provider | Plus one or two for Mailjet, Amazon SES, SMTP | They cannot work with one key |
| 3 | `/api/mail/webhooks/:provider` | `/hooks/email/<provider instance>/<token>` | `/api/` is behind sign-in |
| 3 | Signing secret in the token registry | Sealed in the database (KEK) | The registry holds names only |
| 5 | Sanitized body in D1 | Read from R2 and cleaned on the phone | D1's shared 500 MB |
| 5 | Attachments by R2 byte range | The whole message on a tap, parsed on the phone | An attachment's place is known only by reading up to it |
| 7 | `allow-popups allow-popups-to-escape-sandbox` | Plus `allow-same-origin`, never `allow-scripts` | The portal reads the frame's height |
| 7 | Message-ID on every route | Ours only where the route allows; the route's id stored | Cloudflare refuses one we set |

Also confirmed: Rules Edit plus DNS Edit with the guided tap on a 403; the subdomain toggle and
parent-zone lookup; 128 KB on arrival and 256 KB on open with "Load full message & attachments";
the `ResizeObserver`; the frame's link and form lockdown.

# @oltrem/vps

Server console: the Vendor's own server, opened inside the portal. **Only the Vendor's own portal is
built with it**: the fleet adds it there (`VENDOR_ADDONS` in the CLI), no list or Parts page can, and
the size gate refuses a client bundle that holds any of it.

The console is a private Worker, `oltrem-server-console`, with no address of its own, made in
another repository and run beside the portal in the Vendor's account. A release of the Vendor's portal
looks for it and binds it as `SERVER_CONSOLE` when it is there; the page says "Not connected yet" while
it, or the key both hold, is missing. This module draws no part of the console: it is the door to it.

## Routes

Under `/api/vps`, bit plane 56, one capability, `vps.use`, with the Vendor's floor.

| Route | What it does |
|---|---|
| `GET /state` | Whether the console is connected |
| `GET`, `POST /app/…`, up to four names deep | A page, a file, a reading, a live connection or a change, passed on to the console and back |

`/server-console` is the console, edge to edge under the portal's bar and in the portal's own colours
and font. It writes the page it is on into the address (`?at=jobs`), so a reload opens that page
again. Before a change that matters it asks for a sign-in of the last 10 minutes and offers Sign in
again itself.

## The door (`src/console.ts`)

- **Who**: the Vendor, signed in at a browser. Every other way in (an API key, an AI app) and a person
  the permission was lent to are refused, whatever else they hold.
- **What goes on**: ten request headers by name, never a cookie; who asks (`x-vps-actor`), the request's
  id, and a signature over the method, the address, the actor and the id (HMAC-SHA-256 with
  `vps.console_key`, good for a minute). The console answers nothing unsigned.
- **From where**: a change or a live connection starts on the portal's own page.
- **How long**: each call says its sign-in is good for 130 s more (`until`); after a sign-out the server
  closes an open terminal, log or screen by then.
- **What is kept**: each change, one audit row, `vps.change`, in the console's own words; readings and the
  keys typed in an open terminal are not (the server keeps its own record of those).
- **What comes back**: no cookie, framed by the portal alone, built files kept by the browser.

Error codes `KIT-E-5901` (not connected) and `KIT-E-5902` (no answer: a change may still run).

## The key

`vps.console_key`, kept sealed and hidden once saved, the Vendor's to change; the console Worker holds the same value
as its secret `CONSOLE_SIGNING_KEY` (docs/reference/tokens.md). Change both together: while they differ
the console refuses every request. Emptied, the door is shut.

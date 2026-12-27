# @oltrem/clients

Client portals: what the Vendor sees of every client's portal. **Only the Vendor's own portal is built
with it**: the fleet adds it there (`VENDOR_ADDONS` in the CLI), no list or Parts page can, and the size
gate refuses a client bundle that holds any of it. No level or price here: this file is public.

## Routes

Under `/api/clients`, both capabilities with the Vendor's floor.

| Route | Capability | What it does |
|---|---|---|
| `GET /portals` | `clients.read` | Every portal, the worst first, with why, and each error of the kit once with the portals it was in |
| `GET /usage` | `clients.read` | The month of each client against normal use, by day, and its rough cost |
| `POST /portals/:id/services` | `clients.costs` | What a service costs a month, or that the client pays it; audited |
| `PUT /levels` | `clients.costs` | What normal use covers, the prices beyond it (empty at first) and what happens there; more counts at once, a lower level or higher price from the 1st; audited |
| `POST /portals/:id/stop` | `clients.costs` | One client's own choice, or it goes on until the 1st; audited |
| `POST /portals/:id/bills/:month` | `clients.costs` | That month's extra use, once it has ended: an invoice draft of its own, or lines on the monthly one (its own from the 4th when none waits); never twice; audited |
| `DELETE /portals/:id/bills/:month` | `clients.costs` | Calls off a draft not made yet |
| `GET /portals/:id/notice/preview` | `clients.costs` | The usage letter as it will arrive (`src/letter.ts`), read when it opens |
| `POST /portals/:id/notice` | `clients.costs` | Sends it to the typed contact; a second that day asks first; never an AI app; audited |

`/portals` shows Health, each problem with its cure (`CURES`), and, with `?view=usage`, Usage
and cost. Nothing goes out, slows or stops without a press.

Past an amount the client goes on and is charged, or its AI and bulk email wait until the 1st;
everything else always goes on (`src/stops.ts`, `client_stops`). The fleet writes the choice into the
client's portal (`settings.plan_stop`), which holds itself to it. The fleet's figures (docs/reference/fleet.md, step 11) are `fleet_client:*` and `fleet_run` in `oltrem_meta`;
its copy of each portal's security events is `clients_security_log` (90 days: person ids, no name or email). Typed figures in `client_costs`, `client_levels`, `client_prices` and `client_bills` (bills, last notice, and the contact, which a privacy request finds).

## The job

`clients.watch`, while the setting of that name is on: every 15 minutes it asks 20 clients' `/healthz`
(down after two misses; one behind a sign-in page is not judged) and raises each problem once, until it
ends: no answer or email not sending (critical), a failed update, use near or past normal (warning). It also makes the drafts asked for.

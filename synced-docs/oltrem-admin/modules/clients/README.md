# @oltrem/clients

Client portals: what the Vendor sees of every client's portal. **Only the Vendor's own portal is built
with it**: the fleet adds it there (`VENDOR_ADDONS` in the CLI), no list or Parts page can, and the size
gate refuses a client bundle that holds any of it. No level or price here: this file is public.

## Routes

Under `/api/clients`, both capabilities with the Vendor's floor.

| Route | Capability | What it does |
|---|---|---|
| `GET /portals` | `clients.read` | Every portal, the worst first, with why, and each error once with its portals |
| `GET /board`, `GET /newest` | `clients.read` | The page's one answer, and the last run's time |
| `GET /usage` | `clients.read` | Each client's month against normal use, and its rough cost |
| `POST /portals/:id/services` | `clients.costs` | What a service costs a month, or that the client pays it; audited |
| `PUT /levels` | `clients.costs` | What normal use covers, its prices and what happens there; more counts at once, a lower level or higher price from the 1st; audited |
| `POST /portals/:id/stop` | `clients.costs` | One client's own choice, or it goes on until the 1st; audited |
| `POST /portals/:id/bills/:month` | `clients.costs` | That month's extra use, once it has ended: a draft of its own, or lines on the monthly one (its own from the 4th); never twice; audited |
| `DELETE /portals/:id/bills/:month` | `clients.costs` | Calls off a draft not made |
| `GET /portals/:id/notice/preview` | `clients.costs` | The usage letter as it will arrive (`src/letter.ts`), read when it opens |
| `POST /portals/:id/notice` | `clients.costs` | Sends it to the typed contact; a second that day asks first; never an AI app; audited |

`/portals` has four views (`?view=usage|releases|settings`, else Health), drawn as
lines, waves or petals (`portals-*.js`) from `/portals/model`; `/github` leads to its releases. Nothing goes out, slows or stops without a press.

Past an amount the client goes on and is charged, or its AI and bulk email wait until the 1st;
everything else always goes on (`src/stops.ts`, `client_stops`). The fleet writes the choice into the
client's portal (`settings.plan_stop`), which holds itself to it. The fleet's figures (docs/reference/fleet.md, step 11) are `fleet_client:*` and `fleet_run` in `oltrem_meta`;
its copy of each portal's security events is `clients_security_log` (90 days, person ids only). Typed figures in `client_costs`, `client_levels`, `client_prices` and `client_bills` (bills, last notice, and the contact, which a privacy request finds).

## The job

`clients.watch`, while the setting of that name is on: every 15 minutes it asks 20 clients' `/healthz`
(down after two misses; a sign-in page is not judged) and raises each problem once, until it
ends: no answer or email not sending (critical), a failed update, use near or past normal (warning). It also makes the drafts asked for.

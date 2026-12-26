# @oltrem/iam

Permissions for a client Worker: who may do what, where, as data a client's Owners manage themselves.
`createIam` builds it all: the tables, the capability registry the modules fill when the Worker
starts, the compiler from grants to one small map, the check, the sessions that carry it, the
governed writes (each refused unless the actor could stand behind it), the handover from the Vendor
to the first Owner, and the routes under `/api/iam`. `right.ts` gives one right asked for in
Approvals; `createPlacedStoreBase` is the base of a store whose rows belong to a place (`rowAt`
gives one row by its id, or refuses), `placesFor` a person's places with what they may do at each; `actAs` (`act-as.ts`) gives an automation the rights a person
has now, and `RecordStep` is a step a module offers it.

## Contents

This README is split by section, so each part can be read whole.

| Part | Sections |
|---|---|
| [model-in-one-paragraph](docs/model-in-one-paragraph.md) | The model; declaring capabilities; compiling and checking |
| [sessions-and-the-authorizer](docs/sessions-and-the-authorizer.md) | Sessions, devices, blocks, sign-in comparison; the authorizer |
| [governance](docs/governance.md) | The grant rules; the Vendor, invitations and the handover |
| [care-on-the-tick](docs/care-on-the-tick.md) | Care on the tick; Needs you; the door and who gets in; API keys |
| [routes](docs/routes.md) | The routes; permission names; tables |
| [errors](docs/errors.md) | Errors |

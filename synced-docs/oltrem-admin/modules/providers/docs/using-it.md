---
title: "@oltrem/providers: Using it"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [modules/providers/src; split from modules/providers/README.md]
---

# @oltrem/providers: Using it

> Part of [the @oltrem/providers README](../README.md).

## Using it

```ts
import { createApp } from '@oltrem/core-http';
import { createIam } from '@oltrem/iam';
import { createProviders } from '@oltrem/providers';

const bindings = (env: Env) => ({ kv: env.CACHE, db: env.DB });
const iam = createIam<Env>({ bindings, audience: (env) => env.ACCESS_AUD });
const providers = createProviders<Env>({ bindings, sessions: iam.sessions, kek: (env) => env.KEK });
const app = createApp<Env>({
  modules: [iam.module, providers.module],
  startup: iam.startup,
  session: iam.sessions.hook,
  authorize: iam.sessions.authorize,
});
```

`createProviders` returns the `registry` and the module manifest, on the IAM module's sessions,
authorizer and audit. The envelope is built from the `KEK` secret on the first request that needs it:
without the secret, `KIT-E-1301` only when a credential is stored or read. A Worker that mounts the
module lists `KEK` in `secrets.required` (`oltrem doctor`, CF-SEC-02); its recipe is `KEK_RECIPE`.

`tell(env, tenantId, note)` passes a wish for a missing service on (`tellKeepers` of `@oltrem/iam`);
without it nobody is told.

---
title: "@oltrem/core-ui: using it"
status: living
owner: vendor
last_verified: 2026-11-26
sources: [packages/core-ui/src/index.ts, cx.ts, test]
---

# @oltrem/core-ui: using it

> Part of [the @oltrem/core-ui README](../README.md).

## Using it

```ts
@import '@oltrem/core-ui/theme.css';
```

```tsx
import { Button, ChipRow, FormField, Input } from '@oltrem/core-ui';

<ChipRow label="Modules" chips={modules.map((m) => ({ label: m.name, href: m.href, current: m.id === current }))} />
<FormField id="email" label="Email" error={errors.email}>
  <Input type="email" name="email" autocomplete="email" />
</FormField>
<Button type="submit" variant="primary" size="form">Save</Button>
```

Every word is the caller's. `cn()` (also `cx`) joins class names
with `clsx`. There is no class merger (tailwind-merge cost 8.4 KB and about 18 ms of CPU on a first
page), so a caller never passes a class that fights a primitive's; looks are `cva` tables such as
`buttonVariants({ variant, size })`. New screens follow `.claude/skills/ui-design-system` and
`.claude/skills/preact-ui`.

A page outside the sign-in: `publicDocument`; `setCompany` gives it its look.

No address or message in a URL (V14.2.1): `prefill` and `addHref` put them after `#`;
`/ui/prefill.js` fills the form.

# Self-promote to admin → field allowlist

```ts
// ❌ Whole body into the update: { "role": "admin" } works
const body = await req.json();
await db.user.update({ where: { id: session.user.id }, data: body });
```

```ts
// ✅ Only named fields can change; strict schema rejects the rest
import { z } from "zod";
const ProfileUpdate = z.object({
  name: z.string().trim().min(1).max(100),
  avatarUrl: z.string().url().optional(),
}).strict(); // zod v4: z.strictObject({...})

const data = ProfileUpdate.parse(await req.json());
await db.user.update({ where: { id: session.user.id }, data });
```
Also enforce at the database layer (policies/column privileges) so direct DB writes can't set `role`/`plan`/`balance`. Verify by attempting self-promotion both ways.

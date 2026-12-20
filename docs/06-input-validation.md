# 6. Missing input validation

**Plain words:** Your forms check input in the browser; your server believes whatever arrives. Attackers don't use your form — they send raw requests with anything inside.

**How an attacker uses it:** Negative prices, 10 MB "names", unexpected fields (`role: "admin"`), script tags stored and shown to others (XSS), oversized uploads that fill your storage.

**Check:** Every API body/query/param: is there a server-side schema with types, lengths, ranges, allowed values? Uploads: type + size limits?

**Fix:**
```ts
import { z } from "zod";
const Body = z.object({
  name: z.string().trim().min(1).max(100),
  quantity: z.number().int().min(1).max(99),
}).strict(); // unknown fields rejected — blocks role/balance smuggling
// zod v4: use z.strictObject({...}) instead of .strict()
const parsed = Body.safeParse(await req.json());
if (!parsed.success) return badRequest(parsed.error);
```
Render user content escaped (frameworks do this by default — never use `dangerouslySetInnerHTML` / `v-html` with user data unsanitized).

**Verify:** Send malformed/oversized/extra-field requests — clean 400s, nothing stored. Normal form still submits.
**Skip if:** No forms/APIs accept input — mark N/A.

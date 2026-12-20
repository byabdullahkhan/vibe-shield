# 12. Self-editable role / plan / balance fields

**Plain words:** Your profile update accepts `name` and `avatar` — and, quietly, `role`, `plan`, `credits` too, because AI passed the whole request body into the database update. Any user promotes themselves to admin or free premium.

**How an attacker uses it:** Sends `PATCH /api/profile { "role": "admin" }` with their normal session. Done.

**Check:** Update endpoints spreading request bodies (`...body`) into DB writes; database policies letting users update their own row without column restrictions.

**Fix:**
```ts
// ✅ Allowlist fields explicitly; everything else is ignored/rejected
const { name, avatarUrl } = ProfileUpdate.parse(body); // .strict() schema
await db.user.update({ where: { id: session.user.id }, data: { name, avatarUrl } });
```
Database layer too: Supabase column privileges / policies, Firebase rules rejecting changes to protected fields. Role changes happen only through an admin-only server path.

**Verify:** Attempt self-promotion via API and direct DB write — both refused; normal profile edit works.
**Skip if:** No accounts/roles/plans — mark N/A.

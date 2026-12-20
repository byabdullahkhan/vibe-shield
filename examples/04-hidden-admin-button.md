# Hidden admin button → server-side role check

```tsx
// ❌ "Security" = not rendering the button. The API still obeys anyone.
{user.role === "admin" && <button onClick={deleteUser}>Delete user</button>}
```

```ts
// ✅ app/api/admin/delete-user/route.ts — check on the server, every time
export async function POST(req: Request) {
  const session = await getSession(req);
  if (!session) return new Response("Unauthorized", { status: 401 });
  if (session.user.role !== "admin")
    return new Response("Forbidden", { status: 403 });
  const { userId } = AdminDelete.parse(await req.json());
  await db.user.delete({ where: { id: userId } });
  return Response.json({ ok: true });
}
```
Keep the hidden button too (clean UI) — it just isn't the lock. Verify by calling the API as a normal user.

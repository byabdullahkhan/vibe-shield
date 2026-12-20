# IDOR invoice → ownership in the query

```ts
// ❌ Any logged-in user, any invoice: /api/invoices/124
export async function GET(_req, { params }) {
  const { id } = await params; // Next.js 15+: params is a Promise
  const invoice = await db.invoice.findUnique({ where: { id } });
  return Response.json(invoice);
}
```

```ts
// ✅ Owner scoped; 404 hides existence
export async function GET(req, { params }) {
  const { id } = await params;
  const session = await getSession(req); // your auth provider's session helper
  if (!session) return new Response("Unauthorized", { status: 401 });
  const invoice = await db.invoice.findFirst({
    where: { id, userId: session.user.id },
  });
  if (!invoice) return new Response("Not found", { status: 404 });
  return Response.json(invoice);
}
```
Verify as user B requesting user A's invoice → 404.

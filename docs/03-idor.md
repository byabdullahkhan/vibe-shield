# 3. IDOR / BOLA — other people's data by changing an ID

**Plain words:** Your site shows `/invoice/123`. A user changes it to `/invoice/124` and sees a stranger's invoice. The site checked "is someone logged in?" but never "does this belong to *them*?"

**How an attacker uses it:** Walks IDs one by one and harvests every record — names, addresses, orders, private files.

**Check:** Every route/API taking an ID. Does the server compare the record's owner with the logged-in user? Is `userId` trusted from the client?

**Fix:**
```ts
// ❌ Logged in ≠ allowed
const invoice = await db.invoice.findUnique({ where: { id } });

// ✅ Ownership in the query itself; user id from the session, never the client
const invoice = await db.invoice.findFirst({
  where: { id, userId: session.user.id },
});
if (!invoice) return new Response("Not found", { status: 404 }); // 404, not 403: don't confirm it exists
```
Admins: explicit server-side role check, then unscoped query.

**Verify:** As user B, request user A's record by page and by API — 404 both times. Own records still load.
**Skip if:** No per-user records exist — mark N/A.

# 2. Open database rules (Supabase RLS / Firebase)

**Plain words:** Supabase/Firebase let the browser talk straight to your database. The *rules* are the only lock. AI builders often create tables and skip the lock, so the public key in your site becomes a read/write key for everyone's data.

**How an attacker uses it:** Copies your public key + project URL from the site, then queries tables directly — all users, emails, orders. Can also edit/delete if writes are open.

**Check:** Supabase → every table: is RLS enabled, and do policies scope rows to the owner? Firebase → rules file: any `allow read, write: if true`? Any use of `service_role` / Admin SDK in user-facing code?

**Fix (Supabase):**
```sql
alter table public.orders enable row level security;
create policy "own rows: select" on public.orders
  for select using (auth.uid() = user_id);
create policy "own rows: insert" on public.orders
  for insert with check (auth.uid() = user_id);
create policy "own rows: update" on public.orders
  for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own rows: delete" on public.orders
  for delete using (auth.uid() = user_id);
-- intentionally public data: public SELECT only, writes owner-only
```

**Fix (Firebase):**
```js
match /orders/{id} {
  allow read, update, delete: if request.auth != null && request.auth.uid == resource.data.userId;
  allow create: if request.auth != null && request.auth.uid == request.resource.data.userId;
}
```

**Verify:** Logged-out query returns nothing private. Second test user cannot read/edit first user's rows. Your app still loads its own data.
**Skip if:** No database (static site) — mark N/A.

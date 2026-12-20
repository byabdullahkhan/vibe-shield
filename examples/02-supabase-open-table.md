# Supabase open table → RLS owner policies

```sql
-- ❌ What AI often leaves: table exists, RLS off.
-- The public anon key can now read/write every row.
create table public.orders (id uuid primary key, user_id uuid, total numeric);
```

```sql
-- ✅ Lock it to owners
alter table public.orders enable row level security;

create policy "select own" on public.orders
  for select using (auth.uid() = user_id);
create policy "insert own" on public.orders
  for insert with check (auth.uid() = user_id);
create policy "update own" on public.orders
  for update using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
create policy "delete own" on public.orders
  for delete using (auth.uid() = user_id);
```
Verify logged-out and as a second user. Never use `service_role` in user-facing code.

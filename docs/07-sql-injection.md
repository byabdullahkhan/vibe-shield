# 7. SQL injection

**Plain words:** If user text is glued into a database query, the text stops being data and becomes commands. A crafted "name" can read or delete whole tables.

**How an attacker uses it:** Types `' OR '1'='1` into search/login and walks past checks, or extracts tables row by row.

**Check:** Search for query strings built with `+`, template literals `${...}` inside SQL, or raw-query escape hatches fed by input.

**Fix:**
```ts
// ❌ Text becomes commands
await db.query(`SELECT * FROM users WHERE email = '${email}'`);

// ✅ Parameterized: text stays data
await db.query("SELECT * FROM users WHERE email = $1", [email]);
// ORM equivalent: db.user.findUnique({ where: { email } })
```
Dynamic table/column names: pick from a fixed allowlist in code, never from input.

**Verify:** Classic payloads in every text field return no extra rows and no errors leaking SQL. Normal search/login still work.
**Skip if:** No SQL database — mark N/A (still validate input, doc 06).

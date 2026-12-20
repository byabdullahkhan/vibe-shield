# 25. Mass assignment & excessive data exposure

**Plain words:** Two mirror-image bugs. Mass assignment: the app saves *every* field the client sends, including ones the form never showed. Excessive data exposure: the API returns *every* field it has, including ones the screen never shows. Attackers read the JSON, not the UI.

**How an attacker uses it:**
- Adds `"role": "admin"`, `"isVerified": true`, `"balance": 99999`, or `"ownerId": "<victim>"` to a profile/order update; the ORM happily writes them (extends §12 to every model, not just roles).
- Calls `GET /api/users/me` or a list endpoint and finds `passwordHash`, reset tokens, internal notes, other users' emails/phone numbers in the response — the frontend just didn't display them.
- Guesses related records through nested includes (`?include=author`) that serialize whole objects.

**Check:** Search for updates that spread the request body (`update({ ...req.body })`, `Object.assign(user, req.body)`, ORM `create(req.body)`), and inspect real API responses in dev tools for fields the UI never shows. Check every serializer/`select` — especially auth, user, order, and admin-adjacent endpoints.

**Fix:**
- Allowlist writable fields per endpoint with a schema (§6): parse the body into exactly the fields that endpoint may change, drop everything else.
- Allowlist readable fields per response: select/serialize only what the client needs. Never return password hashes, tokens, secrets, or internal flags — to anyone, including the owner.
- Separate public, owner, and admin views of the same record; default to the smallest.
- Treat IDs of related objects as sensitive when they enable enumeration (§3).

```ts
// ❌ Everything sent gets saved; everything stored gets returned
await db.user.update({ where: { id }, data: req.body });
return Response.json(user);

// ✅ Explicit in, explicit out
const data = profileSchema.parse(req.body); // { displayName, bio } only
const user = await db.user.update({
  where: { id },
  data,
  select: { id: true, displayName: true, bio: true, avatarUrl: true },
});
return Response.json(user);
```

**Verify:** Send extra fields (`role`, `balance`, `ownerId`) on every update endpoint and confirm they are ignored; read every API response and confirm no hashes, tokens, or other users' private fields appear.
**Skip if:** There is no API returning records and no user-editable data — rare; still check any JSON your pages embed.

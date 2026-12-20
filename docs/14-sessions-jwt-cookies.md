# 14. Sessions, JWTs & cookies

**Plain words:** Login tokens are keys to accounts. Weak settings — tokens readable by scripts, never expiring, signatures unchecked — turn one small bug into full account takeover.

**How an attacker uses it:** Steals a token via XSS from `localStorage`, forges an unsigned JWT (`alg: none`), or replays an old token forever.

**Check:** Cookie flags; where tokens are stored; JWT verification (signature, expiry, issuer/audience); token lifetimes; logout actually invalidating sessions.

**Fix:**
```ts
// Session cookie
{ httpOnly: true, secure: true, sameSite: "lax", path: "/", maxAge: 60 * 60 * 24 * 7 }
```
- Prefer provider-managed auth (Supabase Auth, Firebase Auth, Clerk, NextAuth/Auth.js) over hand-rolled sessions.
- JWTs: verify signature + `exp` + `iss`/`aud` server-side with the provider's library; reject `alg: none`; short access lifetime, rotating refresh tokens.
- Logout revokes/expires the session server-side where the provider supports it.

**Verify:** Cookie shows HttpOnly/Secure/SameSite in devtools; tampered/expired token is rejected. After logout, the old cookie/token no longer works — note stateless JWTs can't always be revoked instantly, so short expiry + refresh rotation is the mitigation there.
**Skip if:** No login at all — mark N/A.

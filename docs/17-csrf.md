# 17. Cross-site request forgery (CSRF)

**Plain words:** CSRF tricks a logged-in user's browser into sending a request to your site from another site. The browser helpfully attaches cookies, so your server may think the user meant it.

**How an attacker uses it:** A victim visits a malicious page while logged into your app. That page auto-submits a form to `/settings/email`, `/transfer`, or `/admin/delete`. If the only proof is a cookie, the action can succeed without the victim clicking anything on your site.

**Check:** List every state-changing request authenticated by cookies: profile changes, payments, deletes, invites, password/email changes, admin actions. Confirm `GET` requests never change data. Inspect cookie `SameSite` settings and whether forms/APIs require an unpredictable CSRF token or strict origin check.

**Fix:**
- Set session cookies `HttpOnly; Secure; SameSite=Lax` at minimum; use `SameSite=Strict` where the login flow allows it. Remember `Lax` still permits some top-level `GET` navigation, so state changes must not happen on `GET`.
- For cookie-authenticated writes, require a per-session CSRF token (framework middleware or synchronizer token) and verify it server-side.
- Also verify `Origin`/`Referer` against your own allowlisted origins for sensitive writes. Treat missing/invalid origin as failure for browser requests.
- APIs using an `Authorization: Bearer` header are usually not CSRF-exposed because other sites cannot set that header silently — but if cookies also authenticate the same endpoints, CSRF protection still applies.
- Re-authenticate before especially sensitive changes (email, password, payout details, MFA settings).

```ts
// Cookie baseline (framework syntax varies)
cookies.set("session", token, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
});

// Sensitive write: token + origin must both pass
if (!validCsrfToken(req) || !allowedOrigin(req.headers.get("origin"))) {
  return new Response("Forbidden", { status: 403 });
}
```

**Verify:** From a different local origin, submit a form/fetch to a test state-changing endpoint with the victim logged in. It must fail (403 or missing-cookie behavior) and make no change. The same action from your real UI must still work.
**Skip if:** No cookie authentication and no ambient credentials authenticate writes — document how requests are authenticated instead.

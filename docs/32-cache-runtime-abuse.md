# 32. Cache poisoning, prototype pollution & ReDoS

**Plain words:** Three quieter attacks: tricking a shared cache into serving one user's page (or an attacker's page) to everyone; polluting JavaScript's object prototype so later code misbehaves; and feeding a regex input that makes it spin forever, freezing the server.

**How an attacker uses it:**
- **Web cache deception:** requests `your-site/account/settings.css` — the server returns the private settings page, the CDN caches it by extension, and the attacker (or anyone) fetches the cached private page without logging in.
- **Cache poisoning:** smuggles an unkeyed header/host value into a cached response so subsequent visitors get attacker content or redirects.
- **Prototype pollution:** sends `{"__proto__": {"isAdmin": true}}` into a merge/assign helper; every object in the process now inherits `isAdmin`, bypassing checks or crashing the app.
- **ReDoS:** submits a long crafted string to a vulnerable regex (email/URL validators are classics); CPU pins at 100% and the service stalls for everyone.

**Check:** Review CDN/host cache rules: what is cached, keyed by what, and are authenticated/personalized responses marked private? Search for deep-merge/assign of user JSON (`_.merge`, custom extend, `Object.assign` into config), and for regexes with nested quantifiers run on unbounded input.

**Fix:**
- Authenticated and personalized responses: `Cache-Control: private, no-store` (or at minimum `private`); never cache by file extension alone — cache only known static paths/assets. Vary or key correctly on anything that changes the response; ignore/strip untrusted forwarded headers at the edge.
- Reject `__proto__`, `constructor`, and `prototype` keys in user JSON before merging; prefer schema-parsed allowlisted objects (§6, §25) over generic deep merges; use `Object.create(null)` maps or `Map` for user-keyed data; keep merge libraries patched (§20).
- Bound input length before regex validation; avoid nested-quantifier patterns on user input; prefer parser-based validation (URL/email parsers) over heroic regexes; add request timeouts so one request can't pin a worker.
- Load/edge protections: request size caps, timeouts, and rate limits (§11) blunt all three.

**Verify:** Fetch a private page with a fake static extension while logged in, then logged out — it must not be served from cache. Send a `__proto__` payload and confirm a fresh object shows no polluted property. Send a long adversarial string to validators and confirm response time stays bounded.
**Skip if:** No CDN/shared cache, no merging of user JSON, and no regex validation of unbounded input — still confirm cache headers on authenticated pages.

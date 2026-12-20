# 11. Missing rate limiting

**Plain words:** Without limits, a bot can try a million passwords, create ten thousand accounts, or burn your AI budget — all for free, all night.

**How an attacker uses it:** Credential stuffing on login, OTP spam, scraping, running up per-call API costs through your endpoints.

**Check:** Login, signup, password reset, OTP, search, and any AI/expensive endpoint: per-IP and per-account limits present?

**Fix:** Use your platform/provider limiter or a small middleware (e.g. Upstash Ratelimit, express-rate-limit). Sensible starts: login ~5–10/min/IP plus progressive delays per account (careful: offices/schools share one IP, so per-account limits matter more than strict per-IP ones); reset/OTP 3/hour/account; AI endpoints capped per user per day. Return `429` with `Retry-After`. Behind a proxy, key on the real client IP your platform provides — don't trust raw `X-Forwarded-For` from the open internet.

Login deserves the full treatment — per-account failure counting, growing waits/lock, CAPTCHA after repeated failures, counter reset on success, and an owner alert — detailed in [doc 21, Authentication hardening](21-auth-hardening.md). Do not implement login limits in one place only and assume the other is covered; verify both.

**Verify:** Hammer the login endpoint in a test — 429s/waits appear and the doc 21 login-attempt behavior (lock/backoff, challenge, alert, reset on success) is confirmed; normal single login still works.
**Skip if:** No auth and no expensive endpoints — still consider a global API limit; otherwise N/A.

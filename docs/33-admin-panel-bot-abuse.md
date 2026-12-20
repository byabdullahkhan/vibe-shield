# 33. Admin panel hardening & bot abuse

**Plain words:** The admin panel is the master key, and bots are the tireless workforce attacking everything public — signup, login, forms, prices. Both need deliberate defenses, not just a hidden URL.

**How an attacker uses it:**
- Finds `/admin` (wordlists try it first), then password-sprays the one admin account, or rides a normal user's session because admin checks are missing (§4) or admin actions lack re-authentication.
- Bots create fake accounts, spam forms/comments, scrape content/prices, stuff credentials (§29), and burn paid quotas (email, SMS, AI — §36).
- Automated abuse inflates costs and poisons data (fake reviews, fake signups) even without a breach.

**Check:** Locate every admin surface (pages, API routes, provider dashboards). Confirm server-side role checks (§4), MFA/passkeys for admins (§21), and audit logging of admin actions (§22). Review public forms/endpoints for bot controls and abuse signals in logs.

**Fix:**
- Admin: separate strong auth (passkeys/MFA required), least-privilege roles (support ≠ super-admin), re-authentication for destructive/financial actions, session timeout shorter than normal users, and an IP allowlist or VPN/identity-aware proxy where practical. Never rely on an obscure URL.
- Audit-log every admin action with actor and target (§22); alert on role grants, exports, and deletions.
- Bots: rate limits (§11) plus progressive friction — honeypot fields (invisible to humans, filled by bots), time-to-submit checks, CAPTCHA/challenge only after suspicious signals (not on every human), email/phone verification before value is granted.
- Protect expensive actions (send email/SMS, AI calls, exports) with per-account quotas and cost alerts (§22, §36).
- Scraping: auth or rate limits on valuable data endpoints (§28); accept that public content can be copied — protect what's actually sensitive.

**Verify:** A non-admin session gets refused by every admin route/API; admin login requires MFA; a scripted burst of signups/form posts triggers limits/challenges while a normal human flow stays smooth.
**Skip if:** No admin surface and no public forms/accounts — the rate-limit and quota parts still apply to any public endpoint.

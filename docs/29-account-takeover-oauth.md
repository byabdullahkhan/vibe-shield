# 29. Account takeover extras & OAuth pitfalls

**Plain words:** Beyond password guessing (§21), attackers steal accounts through the seams: reused passwords from other breaches, reset links that leak or can be poisoned, sessions that never rotate, and "Sign in with Google/GitHub" flows wired up wrong.

**How an attacker uses it:**
- **Credential stuffing:** tries email/password pairs leaked from other sites at scale; one reused password opens the account.
- **Session fixation:** plants a known session ID before login; if the app keeps it after login, the attacker shares the session.
- **Token leakage:** reset/session tokens in URLs end up in logs, analytics, referrer headers, and browser history; tokens in error messages or support screenshots.
- **Reset poisoning:** the reset email builds its link from the request `Host` header, so a forged host sends the victim a reset link pointing at the attacker's site, harvesting the token.
- **OAuth pitfalls:** loose redirect-URI matching sends codes to attacker sites; missing `state` enables login CSRF; auto-linking accounts by unverified email lets an attacker pre-register the victim's email and inherit their social login.
- **Enumeration & timing:** "email not found" vs "wrong password", or measurably slower responses for real accounts, tells attackers which emails to target.

**Check:** Review login, signup, reset, and OAuth callback code/config. Confirm: reset links use a fixed configured origin; tokens are hashed, expiring, single-use (§21); session ID rotates on login and privilege change; OAuth redirect URIs are exact-match allowlisted; `state` (and PKCE where applicable) is verified; account linking requires verified email or re-authentication; auth responses are identical in wording (and roughly in timing) whether or not the account exists.

**Fix:**
- Breached-password screening and MFA/passkeys (§21) are the stuffing defense; add bot controls on auth endpoints (§33).
- Rotate session IDs on login, password change, and role change; invalidate other sessions on credential change (§14, §21).
- Build all email links from a fixed site origin in config — never from request headers. Keep tokens out of URLs where possible; where unavoidable, make them short-lived, single-use, and scrub them from logs/analytics (§9).
- OAuth: exact redirect-URI allowlist (no wildcards/substring), verify `state`, use PKCE for public clients, validate ID-token issuer/audience/expiry, and only auto-link when the provider email is verified — otherwise require the user to log in first and link explicitly.
- Identical generic responses for login/signup/reset regardless of account existence; avoid early-return timing differences on password verification.

**Verify:** Request a reset with a forged `Host` header (link must still use your real domain); reuse a reset token (refused); log in and confirm the session ID changed; start OAuth with a tampered redirect URI and missing `state` (both refused); compare responses for real vs fake emails (indistinguishable).
**Skip if:** The app has no accounts, no email links, and no social login.

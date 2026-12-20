# 21. Authentication hardening (professional level)

**Plain words:** A login form is a front door attackers can knock on forever. Professional sites make guessing expensive, recovery safe, and stolen passwords less useful.

**How an attacker uses it:** Tries leaked email/password pairs, guesses weak passwords, abuses password reset, enumerates which emails have accounts, or keeps using an old session after the password changes.

**Check:** MFA/passkeys available? Breached/weak passwords rejected? Login throttling and lockout/backoff? Reset tokens random, hashed, single-use, and expiring? Responses reveal whether an email exists? Email verification before sensitive actions? Sessions revoked after password/email/MFA changes?

**Fix:**
- Offer passkeys/WebAuthn and/or TOTP MFA, especially for admins. Require MFA for privileged accounts where the product allows it; provide recovery codes and store them hashed.
- Reject passwords found in known breaches using your auth provider's feature or a k-anonymity breach check (never send/store the plain password for checking). Favor long passphrases over arbitrary complexity rules.
- **Limit login attempts so nobody can keep trying every kind of password (brute force).** Count failed logins **per account** and **per IP address**, server-side — browser-only counters do not count. A sensible starting pattern: after about 5 failed attempts for one account, add a short lock or growing wait (for example 1 minute, then 5, then 15) before the next try; apply a separate, looser per-IP limit to slow one machine attacking many accounts. After repeated failures, require a CAPTCHA/challenge before more password tries. A successful login resets the account's failure counter. Email the account owner when repeated failures look like an attack, with time and approximate location/device if available, and a safe "secure my account" path. Do not make the lock so harsh that the real owner is shut out: avoid permanent lockout, keep a verified recovery path, and remember schools/offices/mobile networks share one IP — so per-account limits and challenges matter more than a strict per-IP block that could punish a whole building. This builds on the general limits in [doc 11](11-rate-limiting.md); login is where they matter most.
- Password reset: generate a high-entropy token, store only its hash, expire it quickly, invalidate after one use and after a newer reset request, and notify the account email. Login, signup, and reset responses should not reveal whether an account exists.
- Verify email ownership before sensitive actions. On password, email, or MFA changes, revoke other sessions/refresh tokens and notify the user.
- Protect account-recovery and support flows as strongly as login; support staff should never ask for passwords or one-time codes.

**Verify:** Login attempts are limited: make repeated wrong-password tries on a test account and confirm the wait/lock and CAPTCHA/challenge appear, the owner alert is sent, a correct login after the wait works and resets the counter, and a different account from the same shared IP is not unfairly blocked. Also test a known breached test password rejection, reset-token reuse/expiry, generic responses for existing vs non-existing emails, and old-session rejection after password change. Normal login, MFA, and recovery still work.
**Skip if:** The product has no accounts or authentication of any kind.

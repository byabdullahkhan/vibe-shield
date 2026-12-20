# 15. Passwords & encryption

**Plain words:** If your database leaks (doc 02) and passwords are readable, attackers log into your users' email/bank with the same password. Encryption is the seatbelt for the day something else fails.

**How an attacker uses it:** Takes a leaked database (doc 02) and tries the same email+password on Gmail, banking, and shopping sites — password reuse does the rest. Plain-HTTP pages get read or modified on public Wi-Fi.

**Check:** How are passwords stored? Any plain-text or home-rolled hashing? HTTP anywhere? Sensitive fields stored raw? Secrets in env/secret manager only?

**Fix:**
- Passwords: only via auth provider or a modern password hash (argon2/bcrypt) with per-user salt. Never plain text, never MD5/SHA-1, never your own scheme, never logged/emailed.
- In transit: HTTPS/TLS everywhere with a valid auto-renewing certificate; HTTP → HTTPS redirect; HSTS once HTTPS works on every hostname in scope (start without `includeSubDomains`/`preload` unless you are certain). Secure cookies only over HTTPS.
- Full security-header set: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` disabling unused camera/microphone/geolocation/etc., and frame protection (`X-Frame-Options: DENY` / CSP `frame-ancestors`) unless embedding is a feature. CSP itself: start report-only, review violations, then enforce — an untested strict CSP breaks scripts, payments, and embeds.
- At rest: rely on provider/database encryption; for especially sensitive fields add application-level encryption with keys in a secret manager — and only if you can manage key rotation. Half-done custom crypto is worse than provider defaults.
- Backups encrypted and access-controlled like production.

**Verify:** Database shows only password hashes; `http://` redirects to `https://`; certificate is valid/auto-renewing; response headers show the full set above; CSP report-only violations reviewed before enforcement; no secrets outside env/secret manager.
**Skip if:** Provider auth + HTTPS already enforced — tick verified, note the provider.

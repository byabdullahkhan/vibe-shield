# ✅ Vibe Shield Checklist

Tick each box only after you've *verified* it, not just changed code. Written for non-developers: if you can't tick it yourself, ask your AI to prove it and show you.

## Keys & secrets
- [ ] No API key, password, or token anywhere in frontend code or the public repo
- [ ] `.env` files are in `.gitignore` (with `!.env.example` exception); only `.env.example` (names, no values) is committed
- [ ] Every key that was ever exposed has been **rotated** (replaced) at the provider
- [ ] `NEXT_PUBLIC_` / `VITE_` variables contain only truly public values

## Database
- [ ] Supabase: Row Level Security ON for every table, with owner-scoped policies
- [ ] Firebase: no rule says `allow read, write: if true`
- [ ] `service_role` / Admin SDK never used in user-facing requests
- [ ] Logged-out test: private data cannot be read
- [ ] Two-user test: user B cannot read/change user A's rows

## Who can see what
- [ ] Changing an ID in the URL does **not** show another user's record
- [ ] Server derives the user from the session, never from a client-sent `userId`
- [ ] Admin actions check the admin role **on the server**, every request
- [ ] Users cannot edit their own `role` / `plan` / `balance` / `credits`

## Leftovers & exposure
- [ ] No `/debug`, `/test`, seed, or reset routes reachable in production
- [ ] Error pages show a generic message, not stack traces or SQL
- [ ] Logs contain no passwords, tokens, or secrets

## Inputs & APIs
- [ ] Every API input validated on the server (type, length, allowed values)
- [ ] No SQL built by string concatenation; parameterized queries only
- [ ] CORS allowlists your own origins; no `*` with credentials
- [ ] Login / signup / reset / AI endpoints are rate-limited

## Payments & files
- [ ] Webhooks verify the provider signature before trusting the payload
- [ ] Duplicate webhook events can't double-credit an account
- [ ] Private uploads live in private buckets behind signed URLs
- [ ] Uploads limited by type and size; stored names are random

## Login & data protection
- [ ] Session cookies: `HttpOnly` + `Secure` + `SameSite`
- [ ] JWTs verified server-side (signature, expiry); `alg: none` rejected
- [ ] Passwords hashed by the auth provider (bcrypt/argon2), never plain text
- [ ] HTTPS everywhere; HTTP redirects to HTTPS
- [ ] HTTPS/TLS everywhere with HSTS after HTTPS is proven
- [ ] Full security headers set (CSP tested, nosniff, referrer policy, permissions policy, frame protection)

## Browser attacks & uploads
- [ ] User content is escaped; raw-HTML sinks never receive unsanitized user data (XSS)
- [ ] Rich text, if any, is sanitized with a narrow allowlist; `javascript:` links rejected
- [ ] Cookie-authenticated writes require CSRF token and/or strict origin check; `GET` changes nothing
- [ ] Uploads are content-checked, size/count capped, random-named, private, and never executable
- [ ] Server-side URL fetching blocks private/metadata addresses; redirects allowlisted

## Dependencies, accounts & recovery
- [ ] Lockfile committed; frozen installs; dependency audit reviewed; update automation on
- [ ] Every AI-suggested package verified as real and intended before install
- [ ] MFA/passkeys available (required for admins where possible); breached passwords rejected
- [ ] **Login attempts limited:** repeated wrong passwords trigger per-account wait/lock + CAPTCHA/challenge, owner gets an alert, success resets the counter, and shared-IP users are not unfairly blocked (verify by failing a test login repeatedly)
- [ ] Reset tokens are hashed, expiring, and single-use
- [ ] No account enumeration in login/signup/reset responses
- [ ] Sessions revoked after password/email/MFA changes
- [ ] Audit logs + alerts cover auth, role, export, delete, error, and downtime events
- [ ] Encrypted automated backups exist and a restore has been tested
- [ ] Incident runbook says how to revoke sessions/keys and rotate secrets fast

---

All boxes ticked? Your site is no longer an open door. Re-run this list after every big AI-generated feature — new code brings new holes.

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
- [ ] No source maps (`.map` files) shipped to production — they hand attackers your original source code; keep them private or upload them only to your error tracker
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
- [ ] No default credentials anywhere — every admin, database, dashboard, and demo account password that shipped with a tool or template has been changed
- [ ] **Login attempts limited:** repeated wrong passwords trigger per-account wait/lock + CAPTCHA/challenge, owner gets an alert, success resets the counter, and shared-IP users are not unfairly blocked (verify by failing a test login repeatedly)
- [ ] Reset tokens are hashed, expiring, and single-use
- [ ] No account enumeration in login/signup/reset responses
- [ ] Sessions revoked after password/email/MFA changes
- [ ] Audit logs + alerts cover auth, role, export, delete, error, and downtime events
- [ ] Encrypted automated backups exist and a restore has been tested
- [ ] Incident runbook says how to revoke sessions/keys and rotate secrets fast

## Injection, files & data shaping
- [ ] NoSQL queries type-checked; operator objects (`{"$ne": null}`) cannot log anyone in
- [ ] No shell command, `eval`, or template ever receives user input as instructions
- [ ] User input is never used as a file path; `../` traversal and zip-slip fail
- [ ] XML parsers have external entities disabled (XXE); no unsafe deserialization of user data
- [ ] Updates allowlist writable fields — extra `role`/`balance`/`ownerId` fields are ignored
- [ ] API responses allowlist readable fields — no password hashes, tokens, or others' private data

## Money, logic & APIs
- [ ] Prices/totals/discounts computed on the server; negative or tampered amounts refused
- [ ] One-time benefits are atomic — parallel duplicate requests redeem/spend exactly once
- [ ] Workflow steps cannot be skipped or replayed (no ship-before-pay, no double refund)
- [ ] Entitlements granted only on verified payment confirmation, never the browser redirect
- [ ] Card data never touches your server or logs; refunds capped at amount paid
- [ ] Lists paginated with a server maximum; GraphQL introspection off in production, depth/complexity limited
- [ ] Old API versions retired or locked to the same standard as current ones

## Accounts, browser & domain
- [ ] Session ID rotates on login; reset links built from a fixed domain, never the `Host` header
- [ ] OAuth redirect URIs exact-match allowlisted; `state`/PKCE verified; safe account linking
- [ ] Login/signup/reset responses reveal nothing about whether an account exists
- [ ] Pages refuse framing (`frame-ancestors`/`X-Frame-Options`) unless embedding is a feature
- [ ] Third-party scripts minimized, pinned/SRI where supported, off auth/checkout pages where possible
- [ ] SPF + DKIM + DMARC published and enforced; spoofed mail from your domain fails
- [ ] No dangling DNS records; every subdomain points at a resource you still control

## Cache, runtime, admin & bots
- [ ] Private pages are `private, no-store` and never served from shared cache
- [ ] `__proto__` payloads cannot pollute objects; regex validation is length-bounded (no ReDoS)
- [ ] Admin panel: MFA required, least-privilege roles, re-auth for destructive actions, audit-logged
- [ ] Bots meet rate limits, honeypots/challenges, and verification before value is granted

## Privacy, history & AI
- [ ] Only needed personal data collected; account deletion really deletes; data export works
- [ ] Personal data kept out of URLs, logs, and analytics; cookie consent honored where required
- [ ] Full git history scanned for secrets; anything ever committed has been rotated
- [ ] No private keys inside shipped mobile/desktop apps; public keys restricted by app/scope
- [ ] AI features: prompt injection cannot reach system instructions, others' data, or tool actions
- [ ] AI output sanitized like user content; AI endpoints rate/token limited with budget alerts


## The Hacker Round — attack your own site
Your AI becomes the attacker (your site only, test accounts only, no real user data touched). Every attack that gets through gets fixed and re-tried until it fails. Done = one complete clean pass.
- [ ] Logged out: every private page/API/admin/debug route refuses; private data cannot be read
- [ ] Two users: user B cannot read, edit, or delete user A's data by changing IDs, tokens, or payloads
- [ ] Privilege: a normal user cannot self-promote (`role`/`isAdmin`/`plan` fields) or call admin routes
- [ ] Auth: brute-forcing a test account triggers wait/lock + CAPTCHA + owner alert; tampered JWTs and reused reset tokens are rejected
- [ ] Injection: SQL/NoSQL payloads, stored/reflected XSS, and disguised uploads are all inert
- [ ] Money & logic: tampered prices/quantities refused; coupons/benefits redeem exactly once, even in parallel; payment step cannot be skipped
- [ ] Exposure: no `.env`/`.git`/backups reachable; API responses leak no hashes, tokens, or others' data; errors stay generic
- [ ] AI features (if any): prompt injection cannot reach system instructions or others' data; AI output renders inert; quota limits trigger
- [ ] Loop closed: every successful attack was fixed and the exact same attack re-run and seen failing
- [ ] Final pass clean: full playbook re-run, nothing got through, test accounts/data cleaned up (or honestly marked simulated if the site couldn't be run)

---

Not every box applies to every site — no login means login boxes are N/A, no payments means payment boxes are N/A. Mark those N/A and tick everything that does apply. All applicable boxes ticked? Your site is no longer an open door. Re-run this list after every big AI-generated feature — new code brings new holes.

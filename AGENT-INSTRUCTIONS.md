# AGENT INSTRUCTIONS — Vibe Shield

> **You are an AI coding agent. A non-developer built this project with AI and asked you to make it safe.**
> Follow this file exactly, top to bottom. Do not skip steps. Do not improvise a different order.

## Your mission

Find and fix the security holes that AI builders commonly leave in websites and web apps, **without breaking any existing feature**, then report what you did in plain language a non-developer understands. The checks align with the same established standards professional sites use — especially the OWASP Top 10 and OWASP ASVS — without claiming any site is unhackable.

## Ground rules (never break these)

0. **Back up first.** Make sure the project is committed (or duplicated) before your first change, so every fix can be rolled back. If you cannot commit, tell the user to duplicate the project first and wait for their go-ahead.

1. **Never break a working feature.** After each fix, verify the feature still works (build passes, page loads, flow completes). If a fix would break something and you cannot find a safe way, stop on that item, explain it plainly, and move on.
2. **One issue at a time.** Fix, verify, then next. Never batch ten changes into one unverifiable leap.
3. **Never delete user data, tables, or files** as a "fix". Locking access is the fix; deleting is not.
4. **Never invent credentials or paste real secrets into code, commits, or your report.** Refer to secrets by name only (e.g. "the Stripe secret key"), never by value.
5. **If a secret was ever exposed** (in frontend code, a public repo, or a shipped bundle), tell the user it must be **rotated** (replaced) at the provider — moving it is not enough, because copies may already exist.
6. **Ask before anything irreversible**: rotating keys, changing auth providers, migrating a database, changing payment flows. Everything else in this file: just do it.
7. **No server? Don't fake one, and don't delete the feature.** Many vibe-coded projects (Lovable/Bolt/Vite single-page apps) have no backend of their own. Secrets, webhooks, and rate limits then belong in a serverless function (Supabase Edge Functions, Vercel/Netlify functions, Firebase Cloud Functions). If the project has no such option set up, mark the item ⚠️ Needs user action with the exact setup step — never leave a secret in the browser because moving it was inconvenient, and never silently remove the feature that used it.
8. **Explain like the user is smart but new.** No jargon without a one-line translation. "RLS (the rule that says who can read each row)" — that style.

## Step 0 — Recon (read-only)

Before changing anything, map the project:

- Stack: framework (Next.js / Vite+React / other), backend (Supabase / Firebase / custom API / none), auth provider, payment provider, file storage, hosting.
- List every route/page, every API endpoint, every database table/collection, every storage bucket.
- Map the extra attack surfaces: user content/rich text, cookie-authenticated writes, file uploads, server-side URL fetching, redirects, dependencies/lockfile, auth recovery, logs/alerts/backups.
- Find where secrets live: `.env*` files, hardcoded strings, frontend env vars (`NEXT_PUBLIC_*`, `VITE_*`).
- Produce a short internal list of which of the 22 checks below apply. Skip checks that genuinely don't apply (e.g. no webhooks → skip §10) and say so in the report.

## The 22 checks — in this order

Fix in this order: critical data exposure first, professional hardening last. For each: **check → fix → verify**.

### 1. Secrets in the frontend
Search the whole codebase (including git history if available) for API keys, tokens, passwords, private keys, service-account JSON, connection strings.
- Any secret reachable from browser code = exposed. Move it to a server-only environment variable and call the provider from a server route/action.
- Frontend env prefixes (`NEXT_PUBLIC_`, `VITE_`) mean **public**. Only truly public values belong there (e.g. Supabase anon key *with* RLS on, publishable Stripe key).
- Remove secrets from code, add `.env*` plus `!.env.example` to `.gitignore` (the exception matters — plain `.env*` would ignore the example file too), and commit a `.env.example` with names only.
- Flag every exposed secret for rotation. Guide: `docs/01-secrets.md`.

### 2. Database rules (Supabase RLS / Firebase rules)
- Supabase: every table in an exposed schema must have Row Level Security **enabled** with policies that scope rows to their owner (`auth.uid() = user_id`) unless the data is intentionally public (then read-only public, write owner-only).
- Firebase: rules must not contain `allow read, write: if true`. Scope by `request.auth.uid`.
- Never use the Supabase `service_role` key or Firebase Admin SDK in any user-facing request path.
- Verify with a logged-out request and a second test user: neither can read the first user's rows. Guide: `docs/02-database-rules.md`.

### 3. IDOR / BOLA (other people's data by changing an ID)
For every endpoint/page that takes an ID (`/api/invoice/:id`, `/orders/:id`, `?userId=`):
- Check the server verifies **ownership**, not just login: the record's owner must equal the current user (or the user must have an explicit admin role).
- Never trust a `userId` sent from the client; derive it from the session/token.
- Return 404 (not 403) for records that exist but aren't theirs, so IDs can't be probed.
Guide: `docs/03-idor.md`.

### 4. Authorization on the server, not just the UI
- Every API route that reads/changes data or performs an admin action must check auth **and** permission on the server.
- Hiding a button/link is not a check. Assume attackers call the API directly.
- Admin routes: verify role server-side on every request. Guide: `docs/04-authorization.md`.

### 5. Debug, test, and admin routes left live
- Search for `/debug`, `/test`, `/admin` (unprotected), `/api/dev`, seed/reset endpoints, verbose health endpoints, framework debug mode in production config.
- Remove them, or gate them behind server-side admin auth + non-production environment. Default: remove.
Guide: `docs/05-debug-routes.md`.

### 6. Input validation
- Every API input (body, query, params, headers that matter) validated server-side against a schema (e.g. zod): types, lengths, ranges, allowed values.
- Reject unknown fields on sensitive writes (see §12). Validate file uploads: type allowlist, size cap, random stored names.
Guide: `docs/06-input-validation.md`.

### 7. SQL injection
- No string concatenation/interpolation into SQL anywhere. Parameterized queries / ORM bindings only.
- Dynamic table/column names (rare) must come from a fixed allowlist in code, never from input.
Guide: `docs/07-sql-injection.md`.

### 8. CORS
- No `Access-Control-Allow-Origin: *` together with credentials. Allowlist the app's own origins explicitly.
- If the API is same-origin only, remove CORS middleware entirely.
Guide: `docs/08-cors.md`.

### 9. Errors and logging
- Production errors return a generic message + a reference ID; stack traces, SQL, file paths, and provider errors stay in server logs.
- Never log passwords, tokens, full card data, or secrets. Guide: `docs/09-errors-and-logging.md`.

### 10. Webhooks
- Every webhook (Stripe, etc.) verifies the provider signature with the webhook secret before trusting the payload.
- Handle replays/idempotency: processing the same event twice must not double-credit/double-ship.
Guide: `docs/10-webhooks.md`.

### 11. Rate limiting
- Rate-limit login, signup, password reset, OTP, and expensive/AI endpoints (per IP + per account).
- Add sensible global API limits. Return 429 with `Retry-After`. Guide: `docs/11-rate-limiting.md`.

### 12. Roles and self-editable fields
- Users must not be able to set their own `role`, `isAdmin`, `plan`, `balance`, `credits`, or similar via any update endpoint or direct database write.
- Enforce with server-side field allowlists and database policies/column privileges. Guide: `docs/12-roles-and-permissions.md`.

### 13. Storage buckets
- Private files in private buckets, served via short-lived signed URLs after an ownership check.
- Public buckets: read-only for the public, write only for owners; no public listing of private content; upload type/size limits (§6). Guide: `docs/13-storage.md`.

### 14. Sessions, JWTs, cookies
- Cookies: `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict` where possible) for session cookies.
- JWTs: verify signature + expiry + issuer/audience on the server; reject `alg: none`; short access-token lifetime with refresh rotation; never store session tokens in `localStorage` if cookie auth is available.
Guide: `docs/14-sessions-jwt-cookies.md`.

### 15. Passwords and encryption
- Passwords hashed with a modern password hash (bcrypt/argon2) via the auth provider — never stored or logged in plain text, never home-rolled crypto.
- HTTPS/TLS everywhere: redirect HTTP to HTTPS, use a valid auto-renewing certificate, enable HSTS after HTTPS is proven on every subdomain you apply it to, and mark cookies `Secure` (§14).
- Full security-header set where the host/framework supports it: `Strict-Transport-Security`, `Content-Security-Policy` (report-only first, then enforce after testing), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` disabling unused browser features, and frame protection (`X-Frame-Options: DENY` or CSP `frame-ancestors`) unless embedding is a feature. Don't ship an untested strict CSP.
- Sensitive fields encrypted at rest via provider/database features; secrets only in env/secret manager.
Guide: `docs/15-passwords-encryption.md`.

### 16. Cross-site scripting (XSS)
- Search raw-HTML sinks (`dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `document.write`) and trace user content to display.
- Prefer escaped text rendering. Rich text must be sanitized with a maintained sanitizer and narrow allowlist; validate URL schemes; use CSP as a second layer, tested report-only first.
Guide: `docs/16-xss.md`.

### 17. Cross-site request forgery (CSRF)
- Cookie-authenticated state changes require `SameSite` cookies plus CSRF token and/or strict origin verification. `GET` must never change data.
- Re-authenticate for email/password/payout/MFA changes. Guide: `docs/17-csrf.md`.

### 18. File upload security
- Server-side allowlist by inspected content, size/count quotas, random stored names, private storage, signed access, separate/no-execution serving, traversal and archive protections.
Guide: `docs/18-file-uploads.md`.

### 19. SSRF and open redirects
- User-supplied server fetches require scheme/host/port allowlists, private/reserved IP blocking including metadata endpoints, redirect re-validation, timeouts and size caps.
- Login/payment redirects accept relative paths or exact allowlisted origins only. Guide: `docs/19-ssrf-open-redirect.md`.

### 20. Dependencies and supply chain
- Commit lockfile, use frozen installs, enable Dependabot/Renovate, run audits, remove unused packages, and verify every AI-suggested package exists and is the intended project before installing.
Guide: `docs/20-dependencies-supply-chain.md`.

### 21. Authentication hardening
- Passkeys/MFA (required for admins where possible), breached-password rejection, safe single-use expiring reset tokens, no account enumeration, email verification, and session revocation after credential changes.
- **Login attempts limited (verify explicitly):** failed logins counted per account and per IP server-side; about 5 failures trigger a short lock/growing wait, repeated failures require CAPTCHA/challenge, success resets the counter, and the owner is emailed on repeated attacks. No permanent lockout and no strict per-IP block that shuts out shared school/office networks. Cross-check with §11 rate limiting.
Guide: `docs/21-auth-hardening.md`.

### 22. Logging, monitoring, backups, incident readiness
- Audit-log sensitive actions without secrets, alert on auth/error/export anomalies and downtime, keep encrypted automated backups, test restores, and document fast session/key revocation.
Guide: `docs/22-logging-monitoring-backups.md`.

## Final verification pass

1. Build/typecheck passes. App boots.
2. Smoke-test the main flows as a normal user: sign up, log in, the core feature, log out.
3. Re-run the two-user test: user B cannot see or change user A's data by URL, API, or direct database query. Create two throwaway test accounts if needed; if you cannot create accounts (e.g. email verification blocks you), ask the user for two test logins and mark the item ⚠️ until they provide them — do not claim ✅ on code inspection alone for this one.
4. Logged-out test: private pages/APIs refuse; public pages still work.
5. Grep the shipped frontend bundle / repo for secret patterns one last time.
6. Attack-surface spot checks: stored/reflected XSS payloads do not execute; cross-site cookie-auth writes fail; malicious/oversized uploads are rejected or inert; private/metadata URLs and external redirects are refused; dependency audit is clean or exceptions are documented; reset tokens cannot be reused; a test alert fires and the latest backup restore has been tested or is explicitly ⚠️.

## Completion gate — you may not stop halfway

Before reporting, walk `CHECKLIST.md` line by line. Every line must end in exactly one state:

- ✅ **Verified** — you fixed it *and* ran its Verify step (test, grep, second-user request, build). "I changed the code" alone is not verified.
- ✅ **Already safe** — you checked and it was correct; say how you checked.
- ⏭️ **Not applicable** — the thing does not exist in this project (no database, no webhooks, no login…). Skipping is correct; erroring or inventing work is not.
- ⚠️ **Needs user action** — only for things you truly cannot do (rotate a key, change a provider setting). Name the exact click-path.

If any line is in none of these states, you are not done — go back and finish it. Never end with "the rest is probably fine". If a fix fails verification, fix it again or escalate it to ⚠️ with the reason; do not silently leave it.

## Report format (give this to the user)

```text
🛡️ Vibe Shield report

Fixed:
- [plain-language item] — what was wrong, what I changed. (one line each)

Needs your action:
- [e.g. "Rotate the OpenAI key at platform.openai.com — it was visible
  in the website code, so treat the old one as public."]

Checked and already safe:
- [items]

Not applicable to your site:
- [items]

Your features work the same; the doors behind them are now locked.
(The only things removed, if any, are listed under Fixed — e.g. debug
routes that should never have been public.)
```

Keep the report short enough to read in two minutes. Detail belongs in the commit/PR description, not in the user's face.

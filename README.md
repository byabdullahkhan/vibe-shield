<div align="center">

<img src="docs/banner.svg" alt="Vibe Shield — your AI left the doors open, lock them" width="100%">

# 🛡️ Vibe Shield

**Your AI built your website in an hour. It also left the doors open. Send this repo to your AI and let it lock them.**

[![License: MIT](https://img.shields.io/badge/license-MIT-2ee6a8?style=flat-square)](./LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-22b8f0?style=flat-square)](./CONTRIBUTING.md)
[![Made for vibe coders](https://img.shields.io/badge/made_for-vibe_coders-10161f?style=flat-square)](https://github.com/byabdullahkhan/vibe-shield)
[![Works with AI builders](https://img.shields.io/badge/works_with-Lovable_%7C_Bolt_%7C_v0_%7C_Cursor_%7C_Replit-10161f?style=flat-square)](#faq)

</div>

Vibe Shield is a security fix kit for vibe-coded websites — sites built with Lovable, Bolt, v0, Cursor, Replit, Claude Code, or any AI builder. You don't need to know what "RLS", "IDOR", or "CORS" mean. Your AI does. This repo gives it exact instructions based on the same established standards professional sites follow, especially the OWASP Top 10 and OWASP ASVS — and then, like top companies do after the standard checklist, your AI runs a **Hacker Round**: it attacks your own site like a penetration tester, fixes whatever gets through, and retries until a complete pass finds nothing new.

---

## ⚡ How to use it — 3 steps to start

| Step | What you do |
|------|-------------|
| **1. Copy the link** | Copy this repo's URL (or copy [`AGENT-INSTRUCTIONS.md`](./AGENT-INSTRUCTIONS.md) into your project). |
| **2. Paste it to your AI** | Give it to the same AI that built your site, with the prompt below. |
| **3. It fixes, attacks & reports** | Your AI scans, fixes hole by hole, verifies each fix, then attacks your own site like a hacker (test accounts only) and fixes whatever gets through — and reports in plain language. |

**Copy-paste prompt for your AI:**

```text
Read the AGENT-INSTRUCTIONS.md file in this repository:
https://github.com/byabdullahkhan/vibe-shield

Follow it exactly. Scan my whole project, find every security issue it
lists, fix them one by one, verify each fix, then run the Hacker Round:
attack my own site like a pentester (test accounts only), fix whatever
gets through, and retry until a full pass is clean. Do not break any
existing feature, and at the end give me a plain-language report of what
you found, what you changed, and anything that needs my action.
```

That's it. The instructions tell the AI what to scan, in what order, how to fix each issue for common stacks (Next.js, Vite/React, Supabase, Firebase), what never to touch, and how to prove each fix actually landed. Anything your project doesn't have is marked N/A and skipped — no errors, no invented work, no stopping halfway.

## The problem

AI builders are great at making things *work*. They are not great at making things *safe*. The same holes show up again and again in AI-built sites:

- 🔑 **Your API keys are sitting in the browser** — anyone pressing F12 can steal them and spend your money.
- 🗄️ **Your database is wide open** — Supabase/Firebase rules were never locked, so anyone can read or delete every user's data.
- 👤 **Changing a number in the URL shows someone else's account** — `/invoice/123` → `/invoice/124`, and now you're looking at a stranger's invoice.
- 🚪 **The admin page is only hidden, not locked** — the button is invisible, but the door behind it is open to everyone.
- 🧪 **Test/debug pages shipped to production** — leftover routes that dump your data or skip login entirely.

None of this needs a "hacker". It needs a curious visitor and five minutes.

## 🔓 → 🔒 What gets fixed

| # | Hole (open door) | After Vibe Shield (locked) | Guide |
|---|------------------|----------------------------|-------|
| 1 | Secrets in the frontend — your keys are public | Keys live on the server only | [docs/01-secrets.md](docs/01-secrets.md) |
| 2 | Open database rules — anyone reads/writes all data | Row-level rules: users see only their own data | [docs/02-database-rules.md](docs/02-database-rules.md) |
| 3 | IDOR / BOLA — change an ID, see someone else's data | Every record checked against its owner | [docs/03-idor.md](docs/03-idor.md) |
| 4 | Authorization only in the UI — hidden button, open API | Server checks permission on every request | [docs/04-authorization.md](docs/04-authorization.md) |
| 5 | Debug & admin routes live | Test routes removed or locked | [docs/05-debug-routes.md](docs/05-debug-routes.md) |
| 6 | No input validation — app believes anything | Inputs validated and rejected when wrong | [docs/06-input-validation.md](docs/06-input-validation.md) |
| 7 | SQL injection — typed text becomes DB commands | Parameterized queries everywhere | [docs/07-sql-injection.md](docs/07-sql-injection.md) |
| 8 | Wide-open CORS — any site calls your API as your user | Only your own domains allowed | [docs/08-cors.md](docs/08-cors.md) |
| 9 | Verbose errors reveal internals | Safe error messages, details in logs only | [docs/09-errors-and-logging.md](docs/09-errors-and-logging.md) |
| 10 | Unsigned webhooks — fake "payment succeeded" | Signatures verified before trusting | [docs/10-webhooks.md](docs/10-webhooks.md) |
| 11 | No rate limiting — bots hammer login & APIs | Limits on login and sensitive endpoints | [docs/11-rate-limiting.md](docs/11-rate-limiting.md) |
| 12 | Self-editable role fields — users promote to admin | Roles changeable only by admins, server-side | [docs/12-roles-and-permissions.md](docs/12-roles-and-permissions.md) |
| 13 | Open storage buckets — uploads public/overwritable | Private by default, signed access | [docs/13-storage.md](docs/13-storage.md) |
| 14 | Weak sessions & JWTs — logins forgeable/immortal | Secure cookies, expiry, verified signatures | [docs/14-sessions-jwt-cookies.md](docs/14-sessions-jwt-cookies.md) |
| 15 | Passwords readable, data unprotected | Hashed passwords, TLS, full security headers | [docs/15-passwords-encryption.md](docs/15-passwords-encryption.md) |
| 16 | XSS — attacker script runs in visitors' browsers | Escaped output, sanitized rich text, CSP layer | [docs/16-xss.md](docs/16-xss.md) |
| 17 | CSRF — another site acts as your logged-in user | SameSite cookies, CSRF tokens, origin checks | [docs/17-csrf.md](docs/17-csrf.md) |
| 18 | Unsafe uploads — scripts, huge files, path tricks | Content-checked, private, random-named uploads | [docs/18-file-uploads.md](docs/18-file-uploads.md) |
| 19 | SSRF & open redirects — server fetches attacker URLs | Allowlists, private-IP blocking, safe redirects | [docs/19-ssrf-open-redirect.md](docs/19-ssrf-open-redirect.md) |
| 20 | Risky dependencies — outdated or invented packages | Lockfile, audits, update automation, name checks | [docs/20-dependencies-supply-chain.md](docs/20-dependencies-supply-chain.md) |
| 21 | Weak account protection — guessing & reset abuse | MFA/passkeys, breach checks, safe recovery | [docs/21-auth-hardening.md](docs/21-auth-hardening.md) |
| 22 | No alarms or recovery — breach found too late | Audit logs, alerts, tested backups, runbook | [docs/22-logging-monitoring-backups.md](docs/22-logging-monitoring-backups.md) |

| 23 | Injection beyond SQL — NoSQL operators, shell, eval, templates | Types enforced, no user text as instructions | [docs/23-injection-beyond-sql.md](docs/23-injection-beyond-sql.md) |
| 24 | Path traversal, XXE, unsafe deserialization | Paths confined, entities off, JSON only | [docs/24-path-traversal-parsers.md](docs/24-path-traversal-parsers.md) |
| 25 | Mass assignment & data exposure — extra fields in, secrets out | Allowlisted fields in and out | [docs/25-mass-assignment-data-exposure.md](docs/25-mass-assignment-data-exposure.md) |
| 26 | Business-logic abuse & race conditions | Server-side amounts, atomic one-time benefits | [docs/26-business-logic-race-conditions.md](docs/26-business-logic-race-conditions.md) |
| 27 | Payment tampering — pay $0.01, get premium | Server totals, verified confirmation, idempotency | [docs/27-payment-security.md](docs/27-payment-security.md) |
| 28 | API & GraphQL abuse — dumps, nested queries, old versions | Pagination caps, depth limits, retired versions | [docs/28-api-graphql-abuse.md](docs/28-api-graphql-abuse.md) |
| 29 | Account takeover seams & OAuth mistakes | Fixed-origin resets, exact redirects, no enumeration | [docs/29-account-takeover-oauth.md](docs/29-account-takeover-oauth.md) |
| 30 | Clickjacking & rogue third-party scripts | Frame protection, minimized pinned scripts | [docs/30-clickjacking-third-party-scripts.md](docs/30-clickjacking-third-party-scripts.md) |
| 31 | Email spoofing & subdomain takeover | SPF/DKIM/DMARC, dangling DNS removed | [docs/31-email-dns-security.md](docs/31-email-dns-security.md) |
| 32 | Cache poisoning, prototype pollution, ReDoS | Private responses uncached, keys rejected, bounded regex | [docs/32-cache-runtime-abuse.md](docs/32-cache-runtime-abuse.md) |
| 33 | Weak admin panel & bot abuse | MFA admin, audit log, honeypots and quotas | [docs/33-admin-panel-bot-abuse.md](docs/33-admin-panel-bot-abuse.md) |
| 34 | Privacy over-collection & undeletable data | Minimum data, real deletion and export | [docs/34-privacy-data-protection.md](docs/34-privacy-data-protection.md) |
| 35 | Secrets in git history & shipped app keys | History scanned, leaked keys rotated, no client secrets | [docs/35-git-history-client-secrets.md](docs/35-git-history-client-secrets.md) |
| 36 | AI features — prompt injection & cost abuse | Scoped tools, sanitized output, budget limits | [docs/36-ai-feature-security.md](docs/36-ai-feature-security.md) |

Every guide follows the same shape: **what it is → how an attacker uses it → how to check if you have it → the exact fix → how to verify**, with before/after code.

### 🥷 Then: the Hacker Round

A checklist inspects every lock. Top companies don't stop there — they hire someone to actually try to break in. Vibe Shield's final phase does the same: your AI becomes the attacker against **your own site** — logged-out requests to private routes, user B stealing user A's data, self-promoting to admin, brute-forcing a test login, injection payloads, price tampering, coupon double-redeems, prompt injection — whatever matches what your site actually has. Every attack that succeeds is a hole: it gets fixed, the exact same attack is re-run to prove it now fails, and the round repeats until one complete pass is clean. Strict rules: your site only, test accounts only, real user data never touched, nothing destructive. Full playbook: [docs/37-hacker-round.md](docs/37-hacker-round.md).

## Before / after

```ts
// ❌ Before: secret key shipped to every visitor's browser
const openai = new OpenAI({
  apiKey: process.env.NEXT_PUBLIC_OPENAI_API_KEY,
  dangerouslyAllowBrowser: true,
});

// ✅ After: key stays on the server, browser calls your own API route
// app/api/chat/route.ts  (server only)
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
```

More worked examples in [`examples/`](./examples/).

## The checklist

Want to verify by hand (or make your AI prove it)? [`CHECKLIST.md`](./CHECKLIST.md) is a tick-box list of every fix plus the Hacker Round attacks, written so a non-developer can follow it. The agent instructions end with a completion gate: every line must end as ✅ Verified, ✅ Already safe, ⏭️ Not applicable, or ⚠️ Needs your action — and the Hacker Round must end with one complete clean pass — before the AI may call the job done.

## Who this is for

- You built a site/app with AI and it's live (or about to be).
- You have users, payments, uploads, or private data — or plan to.
- You don't know security vocabulary, and you shouldn't need to.

## FAQ

**Does it work with Lovable / Bolt / v0 / Cursor / Replit / Claude Code?**
Yes. It's plain instructions your AI reads and follows — no install, no plugin, no account. If your AI can read a link or a file in your project, it can use this.

**Will it break my site?**
The instructions forbid breaking features, require one fix at a time with verification after each, and require a plain-language report of every change. Still, commit or back up your project first — that's good practice before any big change, human or AI.

**Is it free?**
Yes, MIT licensed. Use it on personal and commercial projects.

**My site has no database / no login. Still useful?**
Yes — and this is built in, not an afterthought. Not every website has all 36 things: one has payments, another doesn't; one has login, another doesn't. The AI first inventories what your site actually has (login? payments? uploads? database? AI features?), runs only the checks that apply, and marks the rest N/A with a reason — it never stops, never errors, and never invents a feature to complete a check. Everything your site *does* have gets secured, and the final report states how many checks applied and how many were N/A. Even a small site benefits: the secrets, debug-route, error, header, and third-party-script checks apply to almost every website.

**Is this a guarantee my site is secure?**
No, and be suspicious of anything that promises that. These 36 checks align with established professional standards (OWASP Top 10 / ASVS) and fix the known holes AI builders repeatedly leave, and the Hacker Round then tries to break in for real — but no checklist and no pentest makes a site unhackable. What you get is evidence: these attacks were tried, and they now fail. For payments at scale or sensitive data, get a professional review too.

**Wait — my AI is going to hack my site?**
Only your own site, only with test accounts it creates, and only to find holes before someone else does — the same thing companies pay penetration testers for. It never touches real users' data, never attacks third-party services, and never does anything destructive. If your site can't be run in a test environment, the round becomes a code-level simulation and the report says so honestly instead of faking results.

## Sister repo

Security locked? Now make it look like a human built it: **[✨ Unslop](https://github.com/byabdullahkhan/unslop)** — the UI/UX fix kit for vibe-coded websites.

## Contributing

Found a hole AI builders keep leaving that isn't listed? Open an issue with: the pattern, a minimal bad example, and the fix. Keep the plain-language style — if a non-developer can't understand it, rewrite it. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

MIT — use it, fork it, ship safer sites. See [LICENSE](./LICENSE).

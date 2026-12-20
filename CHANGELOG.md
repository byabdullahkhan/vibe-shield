# Changelog

## v1.1.0 — 2026-12-20

Professional-hardening expansion: 15 → 22 checks, aligned with established
standards professional sites follow (OWASP Top 10 / OWASP ASVS). No claim of
being unhackable; the goal is closing the known doors properly.

- New guides 16–22: XSS, CSRF, file upload security, SSRF & open redirects,
  dependencies/supply chain, authentication hardening (MFA/passkeys,
  breached-password checks, safe recovery), and logging/monitoring/backups
  with incident readiness.
- Upgraded guide 15 with the full security-header set and TLS/HSTS guidance;
  guide 01 now includes a step-by-step secret-rotation procedure.
- `AGENT-INSTRUCTIONS.md`, `CHECKLIST.md`, `README.md`, banner, and
  `SECURITY.md` updated consistently to 22 checks; recon and final
  verification now cover uploads, redirects, dependencies, recovery, alerts,
  and restore testing.
- New examples: XSS comment and unsafe file upload before/after pairs.

## v1.0.0 — 2026-12-20

First public release.

- `AGENT-INSTRUCTIONS.md`: step-by-step security fix protocol for AI agents —
  recon, 15 checks in critical-first order, verification after every fix,
  completion gate, plain-language report.
- 15 guides in `docs/`: secrets, database rules/RLS, IDOR, server-side
  authorization, debug routes, input validation, SQL injection, CORS,
  errors/logging, webhooks, rate limiting, self-editable roles, storage
  buckets, sessions/JWT/cookies, passwords/encryption.
- `CHECKLIST.md`: tick-box verification list for humans and agents.
- `examples/`: 5 before/after pairs (secret in frontend, open Supabase
  table, IDOR invoice, hidden admin button, self-promote admin).
- Banner, FAQ, community files (issue/PR templates, contributing guide,
  code of conduct, security policy).

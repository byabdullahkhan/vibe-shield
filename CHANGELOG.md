# Changelog

## v1.3.0 — 2026-12-20

The Hacker Round: after the 36 standard checks, the AI becomes the
attacker against the owner's own site — the same checklist-then-pentest
order top companies use. Still no claim of being unhackable; the claim
is evidence: these attacks were tried, and they now fail.

- New guide 37: authorized self-pentest playbook with strict rules of
  engagement (owner's site only, test accounts only, real user data
  never touched, nothing destructive, honest ⚠️ simulation when the
  site cannot be run). Attack classes: logged-out, two-user,
  privilege escalation, auth (brute-force/lockout proof, token
  tampering, reset abuse), injection, business logic, data exposure,
  and AI-feature attacks — each mapped to the site's actual features
  under the same applicability rule.
- Loop rule: every successful attack is fixed via the matching check,
  the exact attack is re-run and seen failing, and the round repeats
  until one complete clean pass. The completion gate now requires
  that clean pass; the report logs every attack and its result.
- `AGENT-INSTRUCTIONS.md` (phase order: recon → 36 checks → Hacker
  Round → final verification → completion gate → report),
  `CHECKLIST.md`, and `README.md` updated. Checks stay 36; the Hacker
  Round is a phase on top, not a 37th check. Security-only rule
  unchanged: the round changes no design or UX.

## v1.2.0 — 2026-12-20

Full known-attack-catalogue expansion: 22 → 36 checks, still OWASP-aligned
and still no claim of being unhackable — the aim is covering the known ways
attackers break into websites, with honest framing.

- New guides 23–36: injection beyond SQL (NoSQL/command/code/templates),
  path traversal/XXE/deserialization, mass assignment & excessive data
  exposure, business-logic abuse & race conditions, payment security,
  API/GraphQL abuse, account-takeover extras & OAuth, clickjacking &
  third-party scripts, email/DNS security (SPF/DKIM/DMARC, subdomain
  takeover), cache poisoning/prototype pollution/ReDoS, admin-panel &
  bot abuse, privacy basics, git-history & client-app secrets, and AI
  feature security (prompt injection, unsafe output, cost abuse).
- Applicability rule made explicit and prominent: recon inventories what
  the site actually has (login? payments? uploads? database? AI?), only
  applicable checks run, the rest are marked N/A with reasons, work never
  stops, and no feature is invented to complete a check. The report now
  states applied vs N/A counts out of 36.
- `AGENT-INSTRUCTIONS.md`, `CHECKLIST.md`, `README.md`, banner,
  `CONTRIBUTING.md`, and `SECURITY.md` updated consistently to 36 checks.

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

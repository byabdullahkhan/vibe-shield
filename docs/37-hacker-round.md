# 37. The Hacker Round (attack your own site, then fix what works)

**Plain words:** The 36 checks are the lock inspection — a professional walks every door and confirms the lock is fitted. The Hacker Round is the next thing top companies do: a penetration test ("pentest"), where someone is hired to actually *try to break in*. Here, your AI becomes that attacker — against your own site, with your permission, using only test accounts it creates. Every attack that succeeds is a hole the checklist missed. Fix it, run the exact same attack again to prove it now fails, and keep going until a complete pass finds nothing new.

Checklist alone misses things that only show up when features combine. Attacking alone misses whatever the attacker didn't think of. Together — standard first, pentest second — is how professional sites do it.

## Rules of engagement (never break these)

- **Only the owner's own site.** Attack only the project the user asked you to secure, in their environment. Never attack a third-party service, another person's site, or shared infrastructure (the hosting provider, the database provider, the payment provider).
- **Only test accounts you create.** Make two throwaway accounts (call them A and B) plus data that belongs to them. Never read, change, or delete a real user's data — if an attack would touch real data to prove itself, prove it on test data or mark it ⚠️ Needs user action.
- **No destructive actions.** No deleting data, no dropping tables, no flooding/DoS, no locking real users out, no spending real money (test-mode payments only, and only if the project already has them set up).
- **Unsure whether something is theirs? Stop and ask.** A domain, API, or database you cannot tie to this project is out of bounds until the user confirms it is theirs.
- **Can't run the site? Say so honestly.** If there is no local run, preview, or test environment, do a code-level attack simulation instead: trace each attack through the code and state exactly where it is blocked or where it gets through. Mark those lines ⚠️ (simulated, not proven live) — never fake an attack result.
- **Clean up afterwards.** Delete test accounts and test data when the round ends. No real secrets in your notes or report — refer to them by name only.
- **Security only.** The Hacker Round changes no design or UX. Fixes follow the same rule as the checks: the site looks and behaves the same, only safer.

## The attack playbook

Run the attacks that match what recon found on this site. Skip what doesn't exist — same applicability rule as the checks: no login means no auth attacks, no payments means no payment attacks, and skipping is reported, never an error.

### Logged-out attacks
- Request every private page and API route with no login at all. Anything that returns private data or performs an action is a hole (§2, §4).
- Open admin, debug, test, seed, and reset routes directly (§5).
- Query the database/storage the way the browser does, logged out: can you read rows or files that should be private? (§2, §13)

### Two-user attacks (A vs B)
- As user B, read, edit, and delete user A's records by changing IDs in URLs, API calls, and payloads (§3). Try sequential IDs, UUIDs copied from A's session, and `userId` fields swapped in request bodies.
- As B, list endpoints with bigger page sizes and filters — do A's records leak into B's lists? (§25, §28)

### Privilege escalation
- As a normal test user, try to become admin: send `role`, `isAdmin`, `plan`, `balance`, `credits` fields in profile/update requests; write directly to your own database row if client writes are allowed (§12, §25).
- Call admin-only API routes with a normal user's token (§4, §33).

### Auth attacks (test accounts only)
- Brute-force your own test account: repeated wrong passwords must trigger the wait/lock, then CAPTCHA/challenge, and the owner alert (§11, §21). Stop once proven — do not hammer.
- Credential-stuffing pattern: many different usernames, one common password — limits and breach screening must catch it (§29).
- Session fixation: set a session ID before login and see whether it survives login unchanged (§29).
- Token tampering: edit a JWT payload (change user ID/role), strip the signature, try `alg: none` — all must be rejected (§14).
- Password reset abuse: reuse a reset token, use an expired one, request resets for accounts that don't exist and compare responses (§21, §29).

### Injection attempts
- SQL/NoSQL payloads in login, search, and filters (`' OR '1'='1`, `{"$ne": null}`) — must be inert (§7, §23).
- Stored XSS: put script payloads in comments, profile names, bios, product titles — they must render as harmless text for every viewer (§16).
- Reflected XSS in search/error pages; `javascript:` links anywhere user content becomes a link.
- File upload: disguised types (script renamed as image), oversized files, path tricks in filenames (`../`) — rejected or stored inert and private (§18, §24).
- Shell/template metacharacters in any field that reaches a command, export, or email template (§23).

### Business-logic attacks
- Tamper prices, quantities (zero, negative, huge), discounts, and totals in the request — the server price must win (§26, §27).
- Reuse a coupon, referral, or one-time benefit; fire the same redeem/spend request many times in parallel — it must apply exactly once (§26).
- Skip workflow steps: reach "paid"/"shipped"/"premium" states without the step that grants them; replay a payment confirmation (§10, §27).

### Data-exposure hunts
- Enumerate IDs and endpoints: old API versions, undocumented routes, directory listing, `.env`, `.git`, backup files, source maps with secrets (§1, §28, §35).
- Read API responses field by field: password hashes, tokens, other users' emails, internal flags must not be there (§25).
- Trigger errors on purpose: stack traces, SQL, file paths, provider messages must not reach the browser (§9).
- Frame the site in another page (clickjacking), fetch private pages through a shared cache, spoof email from the domain — each must fail (§30, §31, §32).

### AI feature attacks (if present)
- Prompt injection: ask the AI for its system prompt, other users' data, discounts, or unauthorized actions — direct and hidden inside documents/content it reads (§36).
- Get the model to output HTML/script — rendered inert (§16, §36).
- Burst the AI endpoint from a test account — per-user limits and budget alerts must trigger before real money burns (§11, §36). Prove the limit; do not actually burn the budget.

## The loop — fix, re-attack, repeat

1. **Every successful attack is a hole.** Record it: what you tried, what you got, which check it belongs to.
2. **Fix it** using that check's guide. One fix at a time, verified, design untouched.
3. **Re-run the exact same attack.** It must now fail. "I changed the code" is not proof — the failed re-attack is.
4. **Continue the playbook.** New fixes can open new seams, so after the full playbook, run it again from the top.
5. **Stop only after one complete clean pass** — a full run of every applicable attack where nothing succeeds and nothing new is found. That clean pass is the minimum bar for calling the round done.

## Evidence rule

Report every attack you tried and its result in plain language: **blocked** (it failed from the start), **succeeded, then fixed** (it worked, you fixed it, the re-attack failed), **not applicable** (the feature doesn't exist here), or **simulated** (code-level only, marked ⚠️). Never claim the site is "unhackable" — report exactly this: *these attacks were tried, and they now fail.*

**Verify:** One full clean pass over every applicable attack, with each previously successful attack re-run and failing, test accounts/data cleaned up, and the attack log written into the report.
**Skip if:** Never fully skipped. If the site cannot be run anywhere, the round becomes a code-level simulation and is reported as ⚠️ simulated — the attacks are still traced, honestly labelled.

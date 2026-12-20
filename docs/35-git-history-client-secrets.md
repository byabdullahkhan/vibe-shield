# 35. Secrets in git history & client app keys

**Plain words:** Deleting a secret from the latest commit does not delete it — git history keeps every old version, and anyone with the repo (or a fork/clone) can read it. The same applies to mobile/desktop apps: anything shipped to users' devices can be extracted.

**How an attacker uses it:**
- Clones the public repo and greps history (`git log -p`, secret scanners) for keys committed months ago and "removed" later; bots do this within minutes of a push.
- Unpacks your mobile/desktop app or Electron bundle and extracts embedded API keys, then uses them at your expense or against your backend with your app's privileges.
- Finds `.env` backups, database dumps, or config files committed by accident.

**Check:** Scan full history with a secret scanner (gitleaks/trufflehog or GitHub secret scanning) — not just the current tree. List every key embedded in shipped clients and what it can do. Confirm push protection/secret scanning is enabled on the host where available.

**Fix:**
- **Rotate first:** every secret ever committed or shipped is treated as public — replace it at the provider (§1 rotation procedure), then clean up. History rewriting (git filter-repo) is optional cosmetics after rotation; forks/clones may retain copies forever.
- Enable secret scanning + push protection on the repo host; add a pre-commit scanner locally.
- Client apps: no private keys, ever. Use per-user tokens from your auth (§14), restrict public API keys by bundle ID/package + API scope where the provider supports it, and put privileged calls behind your server (§1, §7 ground rule).
- Keep `.env*` ignored with the `!.env.example` exception (§1); never commit dumps/backups; store them encrypted with access control (§22).

**Verify:** History scan comes back clean (or every finding is rotated and documented); the shipped app bundle contains no private keys; a test commit containing a fake secret is blocked by push protection where enabled.
**Skip if:** No git repo and no shipped client — the frontend-bundle part is already covered by §1; still scan any repo you publish.

# 30. Clickjacking & third-party script risk

**Plain words:** Two ways other people's pages hurt your users. Clickjacking frames your site invisibly so clicks meant for a decoy land on your buttons. Third-party scripts run with your site's full privileges — if one is compromised or malicious, it owns your page.

**How an attacker uses it:**
- **Clickjacking:** your logged-in settings/checkout page is iframed under a transparent "Claim your prize" layer; the victim's clicks approve transfers, delete data, or grant permissions.
- **Script supply chain:** an analytics/chat/widget script is hijacked at its CDN, or a tag manager account is taken over, and every visitor gets a skimmer/keylogger — classic payment-page theft.
- **Tracker over-collection:** chat/analytics pixels quietly receive form contents, emails, or tokens in page URLs (§29).

**Check:** Confirm frame protection headers exist (§15): CSP `frame-ancestors` (preferred) or `X-Frame-Options`. Inventory every third-party script/tag: who owns it, is it needed, does it load on payment/auth pages, is it pinned with Subresource Integrity (SRI) where the CDN supports it, and does your CSP allowlist match reality?

**Fix:**
- Send `Content-Security-Policy: frame-ancestors 'none'` (or `'self'`/specific partners if embedding is a feature) on every page; keep `X-Frame-Options: DENY/SAMEORIGIN` as a fallback for old browsers.
- Minimize third-party scripts, especially on login/checkout/account pages; load widgets lazily and only where needed.
- Pin script versions and add SRI hashes (`integrity="sha384-..."`) for CDN scripts that support it; a changed file then refuses to run.
- CSP allowlist only the script/connect/frame origins you actually use; start report-only, review, then enforce (§15). Add a CSP report endpoint if you can monitor it.
- Protect tag-manager/analytics accounts with MFA (§21) — they are production deploy access in disguise.
- Never put tokens or personal data in URLs that third parties can read via referrer/analytics (§29); set `Referrer-Policy` (§15).

**Verify:** Try to iframe your login/settings pages from a test page — the browser must refuse. Check response headers on key pages. Remove or break one third-party script in staging and confirm the page still works and SRI blocks tampered content.
**Skip if:** Nothing to skip for headers — every site should send frame protection. Script inventory is N/A only if the site loads zero third-party scripts.

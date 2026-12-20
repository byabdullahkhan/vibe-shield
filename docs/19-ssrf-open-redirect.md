# 19. SSRF & open redirects

**Plain words:** SSRF (server-side request forgery) means an attacker makes *your server* fetch a URL they choose. Open redirect means your trusted domain forwards visitors to an attacker's site.

**How an attacker uses it:** Supplies a URL pointing at cloud metadata, localhost admin panels, or internal services; your server fetches it with its privileged network position. Or shares `yoursite.com/login?next=https://evil.example` so a phishing link looks trustworthy.

**Check:** Search for server-side `fetch`, HTTP clients, image/PDF importers, webhook testers, link previews, and URL screenshot tools using user input. Search redirect parameters (`next`, `returnTo`, `redirect`, `url`, `continue`) and confirm destinations are constrained.

**Fix:**
- Prefer not fetching arbitrary URLs. If the feature needs it, allowlist schemes (`https:` only where possible), hosts, and ports. Parse with a real URL parser; never validate with substring checks.
- Resolve hostnames and block private, loopback, link-local, multicast, and reserved IP ranges — including cloud metadata addresses — for both IPv4 and IPv6.
- Re-validate every redirect hop, set short timeouts and response-size limits, and do not forward internal headers/cookies/credentials to fetched URLs.
- Beware DNS rebinding: validation and connection should use the same resolved address or an egress proxy/firewall that blocks private destinations.
- Redirects after login/payment should accept only relative paths or exact allowlisted origins. Reject protocol-relative (`//evil.example`) and backslash tricks.

```ts
function safeReturnTo(value: string | null): string {
  if (!value) return "/dashboard";
  // Relative path only; reject //host and /\host forms.
  if (!value.startsWith("/") || value.startsWith("//") || value.startsWith("/\\")) {
    return "/dashboard";
  }
  return value;
}

// Server fetch: allowlist first, then private-IP checks on resolved addresses,
// redirect re-validation, timeout, and a hard response-size cap.
```

**Verify:** Test URLs for localhost, a private IP, a metadata-style address, a public URL redirecting to a private one, and `next=https://evil.example`. All must be refused or safely defaulted. Legitimate allowlisted imports/redirects still work.
**Skip if:** The server never fetches user-supplied URLs and no user-controlled redirect exists — record the search you ran.

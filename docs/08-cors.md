# 8. Over-permissive CORS

**Plain words:** CORS decides which other websites may *read* your API's responses from a visitor's browser. The dangerous setup is reflecting any origin back while allowing credentials — then any site your user visits can call your API as them and read the answers. (`*` with credentials is rejected by browsers, but `*` alone still lets any site read public responses, and AI often "fixes" the browser error by reflecting origins — that's the real hole.)

**How an attacker uses it:** Lures your logged-in user to a malicious page; that page quietly calls your API with their session.

**Check:** CORS config/middleware: `origin: "*"`, reflecting any origin, `credentials: true` alongside either.

**Fix:**
```ts
// ✅ Explicit allowlist of your own origins
cors({
  origin: ["https://your-site.com", "https://www.your-site.com"],
  credentials: true,
})
```
Same-origin API (most Next.js/full-stack apps): delete CORS middleware entirely — you don't need it.

**Verify:** Request from a foreign origin is blocked in browser; your own site works normally.
**Skip if:** No cross-origin API and no CORS config present — tick checked.

# 16. Cross-site scripting (XSS)

**Plain words:** XSS means attacker-written JavaScript runs in another visitor's browser as if your site wrote it. It can steal actions, change pages, or send requests as that user.

**How an attacker uses it:** Saves a comment, profile name, search term, or URL value containing script/event-handler markup. When someone else opens it, the payload runs in your site's origin. This can be stored (saved in the database), reflected (copied from the URL), or DOM-based (unsafe browser code inserts it into the page).

**Check:** Search for `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `outerHTML`, `document.write`, `insertAdjacentHTML`, and user-controlled `href`/`src` values. Trace comments, bios, rich text, markdown, names, error messages, and query parameters to where they are displayed.

**Fix:**
- Prefer framework text rendering (`{comment}` in React, `{{ comment }}` in Vue) so output is escaped by context.
- Never pass user content to raw-HTML sinks. If limited rich text is a real feature, sanitize on save *and* render with a maintained sanitizer such as DOMPurify, using a small tag/attribute allowlist.
- Validate URL fields server-side: allow only expected schemes such as `https:` (and `mailto:` where needed); reject `javascript:` and `data:text/html`.
- Add a Content-Security-Policy as a second layer, starting report-only, then enforcing after testing. CSP reduces damage; it does not replace escaping/sanitizing.

```tsx
// ❌ Stored comment becomes executable HTML
<div dangerouslySetInnerHTML={{ __html: comment.body }} />

// ✅ Normal text is escaped by React
<div>{comment.body}</div>

// ✅ Rich text only: sanitize with a narrow allowlist
import DOMPurify from "dompurify";
const clean = DOMPurify.sanitize(comment.body, {
  ALLOWED_TAGS: ["b", "i", "em", "strong", "p", "br", "ul", "ol", "li", "a"],
  ALLOWED_ATTR: ["href"],
});
<div dangerouslySetInnerHTML={{ __html: clean }} />
```

**Verify:** In a test account, submit harmless markers such as `<img src=x onerror=alert(1)>`, `<svg onload=alert(1)>`, and a `javascript:` link. They must display as text or be stripped, never execute. Confirm normal formatting still works if rich text is supported.
**Skip if:** The app displays no user-controlled content and has no raw-HTML sinks — still record the grep/search you performed.

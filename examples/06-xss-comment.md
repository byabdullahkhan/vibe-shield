# XSS comment → escaped output / sanitized rich text

```tsx
// ❌ A saved comment can run JavaScript in every reader's browser
export function Comment({ body }: { body: string }) {
  return <div dangerouslySetInnerHTML={{ __html: body }} />;
}
```

```tsx
// ✅ Plain comments: let React escape the text
export function Comment({ body }: { body: string }) {
  return <div>{body}</div>;
}
```

If bold/links are a real feature, sanitize with DOMPurify and a narrow allowlist, validate link schemes, and add CSP as a second layer. Verify with a test comment containing `<img src=x onerror=alert(1)>`: it must appear as text or be stripped, never execute. Guide: [`docs/16-xss.md`](../docs/16-xss.md).

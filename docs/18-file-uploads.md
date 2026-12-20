# 18. File upload security

**Plain words:** An upload box is a door for strangers to put files on your system. If you trust the filename or type, they may upload scripts, huge files, private documents, or content that attacks other users.

**How an attacker uses it:** Uploads a web shell disguised as an image, an SVG containing script, a path like `../../config`, a zip bomb, or a 2 GB file. Later the file is executed, served from your trusted domain, extracted unsafely, or used to fill storage and run up bills.

**Check:** Every upload endpoint and bucket: Who may upload? Server-side type/size/count limits? Are filenames trusted? Where are files stored and served from? Can uploaded code execute? Are archives extracted? Are private files guessable or publicly listed?

**Fix:**
- Authenticate and authorize uploads; enforce per-file and per-user size/count quotas server-side.
- Allowlist expected formats and verify content, not just extension or browser-supplied MIME type. For images, decode/re-encode them where practical and strip metadata. Treat SVG as active content: sanitize it or serve it as a download from a separate domain.
- Generate random server-side names (UUID) and store the original name only as display metadata. Never join user input into filesystem paths; reject path separators and traversal.
- Store uploads outside the web root / in private object storage. Serve private files through short-lived signed URLs after an ownership check. Prefer a separate uploads domain so user content cannot act as your app origin.
- Never execute uploads. Disable script execution in upload locations. Scan documents/archives with malware scanning when the product accepts them; enforce extracted-size/file-count limits before unzipping.
- Set safe download headers for untrusted files (`Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`) when inline display is not required.

```ts
const ALLOWED = new Map([
  ["image/png", "png"],
  ["image/jpeg", "jpg"],
  ["application/pdf", "pdf"],
]);

if (file.size > 5_000_000) return badRequest("File too large");
const detected = await detectFileType(file); // inspect bytes, not file.name
const ext = ALLOWED.get(detected);
if (!ext) return badRequest("Unsupported file type");

const key = `uploads/${user.id}/${crypto.randomUUID()}.${ext}`;
await privateBucket.put(key, file); // no public listing, no execution
```

**Verify:** Try a renamed script, double extension, oversized file, SVG with script, and `../` filename in a test account. Each must be rejected or stored inertly under a random private key. A normal allowed upload still opens for its owner and not for another user.
**Skip if:** The product accepts no uploads or user-supplied files anywhere.

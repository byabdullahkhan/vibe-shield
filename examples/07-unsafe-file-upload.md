# Unsafe file upload → validated, private, random-named

```ts
// ❌ Trusts the user's filename/type and stores it publicly
await bucket.upload(`public/${file.name}`, file);
```

```ts
// ✅ Authenticated, size-capped, byte-checked, private, random name
const user = await requireUser(req);
if (file.size > 5_000_000) return badRequest("File too large");

const detected = await detectFileType(file); // inspect bytes, not file.name
const ext = { "image/png": "png", "image/jpeg": "jpg", "application/pdf": "pdf" }[detected];
if (!ext) return badRequest("Unsupported file type");

const key = `uploads/${user.id}/${crypto.randomUUID()}.${ext}`;
await privateBucket.put(key, file, { contentType: detected });
// Serve later via a short-lived signed URL after an ownership check.
```

Verify with a renamed script, an oversized file, an SVG containing script, and a `../` filename: each must be rejected or stored inertly. Guide: [`docs/18-file-uploads.md`](../docs/18-file-uploads.md).

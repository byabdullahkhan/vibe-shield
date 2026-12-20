# 24. Path traversal, file inclusion, XXE & unsafe deserialization

**Plain words:** If a filename or path comes from the user, `../` can walk out of the intended folder and read files that were never meant to be served — `.env`, config, other users' uploads. Related parser bugs let uploaded XML or serialized data run code or read local files.

**How an attacker uses it:**
- **Path traversal / LFI:** `GET /files/../../.env` or `?page=../../../etc/passwd` reads arbitrary files; encoded variants (`%2e%2e%2f`, `....//`) slip past naive filters.
- **RFI:** a page/include parameter accepts a URL, so the server loads and runs attacker code.
- **XXE:** an XML upload (SVG, DOCX, RSS, SOAP) declares an external entity pointing at `file:///etc/passwd` or an internal URL; the parser helpfully fetches it.
- **Insecure deserialization:** user-supplied serialized objects (PHP `unserialize`, Java, Python `pickle`, unsafe YAML) are rebuilt into live objects, leading to code execution or auth bypass.

**Check:** Search for file reads/writes built from input (`readFile(req...`, `sendFile`, `path.join(__dirname, input)`), download/preview endpoints, archive extraction (zip-slip: entries like `../../evil.js`), XML parsers and their options, `unserialize`, `pickle.loads`, `yaml.load` without safe loader, and `JSON.parse` results trusted as class instances.

**Fix:**
- Never use user input as a path. Map an ID to a stored filename server-side, or resolve the final path and verify it stays inside the intended directory before opening it.
- Reject `..`, absolute paths, null bytes, and URL schemes in filename inputs; allowlist extensions for downloads.
- Extract archives entry by entry, verifying each destination stays inside the target folder (zip-slip), with size/count caps (§18).
- Disable DTDs/external entities in XML parsers (the default in most modern parsers — verify, don't assume). Treat SVG as active content: sanitize or serve with a safe content type and CSP sandbox.
- Never deserialize untrusted data with native object serializers. Use JSON with schema validation (§6); sign any serialized state you must round-trip through the client.

```ts
// ❌ User controls the path
res.sendFile(path.join(uploadDir, req.params.name));

// ✅ Resolve and confine to the upload directory
const target = path.resolve(uploadDir, path.basename(req.params.name));
if (!target.startsWith(path.resolve(uploadDir) + path.sep)) return res.status(404).end();
res.sendFile(target);
```

**Verify:** Request `../` variants (plain, URL-encoded, double-encoded), absolute paths, a zip containing `../evil.txt`, and an XML file with an external entity. All must fail safely; normal downloads still work.
**Skip if:** The app never reads files by user-supplied name, accepts no XML/archives, and deserializes nothing but validated JSON.

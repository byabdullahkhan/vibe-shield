# 13. Open storage buckets

**Plain words:** Uploaded files — ID scans, invoices, private photos — often land in a public bucket. Anyone with (or guessing) the URL reads them; sometimes anyone can overwrite or list everything.

**How an attacker uses it:** Lists the bucket, or walks predictable filenames (`invoice-1.pdf`, `invoice-2.pdf`…).

**Check:** Each bucket: public or private? Listing allowed? Write rules? Filenames predictable? Upload type/size limits?

**Fix:**
- Private by default. Serve via short-lived signed URLs issued *after* an ownership check (doc 03).
- Public bucket only for genuinely public assets; public read, owner-only write, no public listing of private content.
- Random stored names (UUID), keep original name as metadata. Validate type/size server-side (doc 06).

**Verify:** Logged-out fetch of a private file URL fails; signed URL works then expires; owner still sees their files.
**Skip if:** No file uploads/storage — mark N/A.

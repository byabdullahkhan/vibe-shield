# 9. Verbose errors & leaky logs

**Plain words:** Detailed error pages are a map of your insides: table names, file paths, library versions, sometimes keys. Attackers read maps.

**How an attacker uses it:** Forces errors on purpose, collects internals, then aims precisely.

**Check:** Production error responses, framework debug flags, `console.log` of tokens/passwords/full request bodies, error trackers capturing secrets.

**Fix:**
```ts
// ✅ Generic outside, detailed inside (server logs only)
catch (err) {
  log.error({ err, ref: requestId });
  return Response.json(
    { error: "Something went wrong.", ref: requestId },
    { status: 500 },
  );
}
```
Never log passwords, tokens, card data, or secrets. Scrub them in error-tracker config too.

**Verify:** Trigger an error in production build — user sees generic message + ref; server log has detail, no secrets.
**Skip if:** Static site with no server — mark N/A.

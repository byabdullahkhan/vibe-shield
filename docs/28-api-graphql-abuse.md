# 28. API & GraphQL abuse

**Plain words:** Your API is a public door even if only your frontend is supposed to knock. Attackers script it directly: scraping everything, asking for huge pages, nesting GraphQL queries until the server falls over, or using an old API version you forgot to lock.

**How an attacker uses it:**
- **Unbounded lists:** `GET /api/users?limit=1000000` or no pagination at all — dumps the table and/or melts the database.
- **GraphQL abuse:** introspection maps your whole schema; deeply nested/circular queries (`author { posts { author { posts ... } } }`) and alias batching amplify one request into thousands of resolver calls.
- **Old versions:** `/api/v1/...` still live without the auth/validation fixes `/api/v2` got; staging/preview APIs with production data.
- **Scraping & enumeration:** sequential IDs plus no rate limit harvests your catalogue, prices, or user list (§11, §33).

**Check:** Inventory every API route and version, including GraphQL. Test maximum page size, response size, query depth/complexity, introspection in production, and whether old versions enforce the same auth (§4) and validation (§6) as current ones.

**Fix:**
- Paginate everything with a server-enforced maximum page size; cap response sizes; require auth for non-public data (§4) and scope fields (§25).
- GraphQL: disable introspection in production (or restrict to admins), enforce depth and complexity limits, timeouts, and per-operation cost; batching/alias limits where your server supports them.
- Rate-limit per user/IP with stricter limits on expensive endpoints (§11); cache public reads at the edge instead of the database.
- Retire old API versions: return `410 Gone`, or apply the same fixes; never leave staging APIs on production data.
- Consistent error shapes that reveal nothing extra (§9); no stack traces or schema hints in production errors.

**Verify:** Request an oversized page (capped), run an introspection query in production (refused), send a deeply nested GraphQL query (rejected by depth/complexity), and call the oldest API version (gone or equally locked).
**Skip if:** The project has no API beyond static pages — note that server actions/RPC endpoints still count as an API.

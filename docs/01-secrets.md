# 1. Secrets in the frontend

**Plain words:** An API key is a password for a paid service. If it sits in website code, every visitor receives a copy. Anyone can press F12, copy it, and spend your money or read your data.

**How an attacker uses it:** Opens your site → views page source / network tab → copies the key → calls OpenAI/Stripe/AWS as you. First sign is often a shocking bill.

**Check:** Search the repo and the built bundle for `sk-`, `apiKey`, `secret`, `service_role`, `BEGIN PRIVATE KEY`, connection strings, and any `NEXT_PUBLIC_` / `VITE_` variable holding a private value. Check git history too — deleting a key from the latest commit does not remove old copies.

**Fix:**
1. Move the secret to a server-only env var (no public prefix).
2. Call the provider from a server route/action; the browser calls *your* route.
3. Add `.env*` and `!.env.example` to `.gitignore` (without the exception, `.env*` ignores the example too), commit `.env.example` with names only.
4. **No server in the project?** (Lovable/Bolt/Vite SPA) The call must move to a serverless function — Supabase Edge Function, Vercel/Netlify function, Firebase Cloud Function. There is no safe way to keep a secret in browser code.
5. **Rotate** every exposed key at the provider. Moving is not enough. Procedure: create the replacement key → deploy it to the server/secret manager → verify the feature works → revoke the old key → check provider logs/billing for misuse → record the date and owner. Repeat on a schedule and immediately when a teammate/integration leaves.

```ts
// ❌ Browser code — key is public
const openai = new OpenAI({ apiKey: process.env.NEXT_PUBLIC_OPENAI_API_KEY, dangerouslyAllowBrowser: true });

// ✅ app/api/chat/route.ts — server only
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
export async function POST(req: Request) { /* validate input, check auth + rate limit, then call */ }
```

**Verify:** Build the site, grep the output bundle for the key pattern — zero hits. Old key revoked at provider. Feature still works end to end.
**Skip if:** No external APIs/keys anywhere — mark "not applicable" in the report, do not error.

# Secret in frontend → server route

```ts
// ❌ components/Chat.tsx (browser) — key shipped to everyone
const openai = new OpenAI({
  apiKey: process.env.NEXT_PUBLIC_OPENAI_API_KEY,
  dangerouslyAllowBrowser: true,
});
```

```ts
// ✅ app/api/chat/route.ts (server only) — browser calls this instead
import OpenAI from "openai";
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export async function POST(req: Request) {
  const session = await getSession(req);
  if (!session) return new Response("Unauthorized", { status: 401 });
  // + input validation (doc 06) + rate limit (doc 11)
  const { message } = await req.json();
  const reply = await openai.chat.completions.create({ /* ... */ });
  return Response.json({ reply });
}
```
Then: rotate the old key — it was public. Verify by grepping the built bundle.

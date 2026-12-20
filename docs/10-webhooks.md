# 10. Webhooks without signature verification

**Plain words:** A webhook is your payment provider phoning your server: "this order is paid." Without signature checks, anyone can make that call and get goods free.

**How an attacker uses it:** Sends a fake "payment succeeded" POST with their order ID. Your site believes it.

**Check:** Every webhook route: does it verify the provider signature with the webhook secret, on the *raw* body, before trusting anything? Is reprocessing the same event harmless?

**Fix (Stripe example):**
```ts
const raw = await req.text(); // raw body, not parsed JSON
const event = stripe.webhooks.constructEvent(
  raw,
  req.headers.get("stripe-signature")!,
  process.env.STRIPE_WEBHOOK_SECRET!,
); // throws on fake/replayed-tampered payloads
if (await alreadyProcessed(event.id)) return ok(); // idempotency
await markPaid(event);
```

**Verify:** Fake unsigned POST is rejected; provider's test event succeeds; sending it twice credits once.
**Skip if:** No webhooks — mark N/A.

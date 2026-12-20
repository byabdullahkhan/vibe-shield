# 26. Business-logic abuse & race conditions

**Plain words:** The code does exactly what it was told — the attacker just uses the feature in an order, quantity, or timing the builder never imagined. No injection needed; the app's own rules are the hole.

**How an attacker uses it:**
- **Price/quantity tampering:** negative quantities, `price: 0.01` in the request, currency switching, or a discount applied repeatedly.
- **Coupon/referral abuse:** redeeming a one-time code many times, self-referral loops, stacking codes that were meant to be exclusive, new-account bonuses farmed with throwaway emails.
- **Workflow skipping:** jumping straight to `/checkout/complete` or calling the "confirm" API without the payment/verification step; changing state out of order (ship before pay, refund twice).
- **Race conditions:** firing 20 parallel requests so a balance check passes 20 times before any deduction lands — double-spend, double-redeem, overselling limited stock, withdrawing the same funds repeatedly.

**Check:** List every place money, credits, stock, quotas, or one-time benefits change. For each ask: who computes the amount (client or server)? Can it go negative? Can it run twice at once? Can steps be skipped or replayed? Is there a unique constraint in the database, or only an `if` in code?

**Fix:**
- Compute prices, discounts, totals, and eligibility **on the server** from stored data; ignore client-sent amounts (§27 for payments).
- Validate ranges server-side: quantity ≥ 1, amounts positive, codes not expired/redeemed (schema in §6 plus state checks).
- Make one-time things atomic in the database: unique constraints (one redemption per user+code), transactions, conditional updates (`UPDATE ... WHERE balance >= amount`), or locks — an `if` check followed by a separate write is a race.
- Enforce workflow state machines server-side: each transition checks the current state and actor; completed steps cannot be replayed.
- Idempotency keys on money/benefit operations so retries and double-clicks apply once (§10, §27).
- Rate-limit and audit benefit-granting endpoints (§11, §22); alert on abnormal redemption patterns.

```ts
// ❌ Check-then-act race: 20 parallel requests all pass the check
if (user.credits >= cost) await spend(user.id, cost);

// ✅ Atomic conditional update: only requests that actually deduct proceed
const res = await db.user.updateMany({
  where: { id: user.id, credits: { gte: cost } },
  data: { credits: { decrement: cost } },
});
if (res.count === 0) return deny("Insufficient credits");
```

**Verify:** Replay the confirm/redeem request, send negative/zero/huge quantities, skip workflow steps, and fire parallel duplicate requests (e.g. 10 at once). Exactly one legitimate effect must occur; balances and stock must never go negative.
**Skip if:** The app has no money, credits, stock, quotas, coupons, or multi-step workflows.

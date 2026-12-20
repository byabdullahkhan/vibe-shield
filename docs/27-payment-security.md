# 27. Payment security

**Plain words:** Money bugs are the ones attackers monetize first. The golden rule: the browser is a liar — amounts, prices, and "paid" status must come from your server and your payment provider, never from the client.

**How an attacker uses it:**
- Edits the checkout request to pay $0.01 for a $100 plan, changes quantity/currency, or swaps in a cheaper product ID while keeping the premium entitlement.
- Calls your "payment success" endpoint directly, or replays a webhook, to get credited without paying (§10).
- Double-submits or races checkout/refund to get charged once and credited twice, or refunded more than paid (§26).
- If card data touches your server, a breach becomes a card breach — with heavy legal liability (PCI DSS).

**Check:** Trace one purchase end to end. Where is the amount computed? What proves payment happened — a client redirect, or a verified webhook/provider API call? Are refunds capped at the amount actually paid, to the original method? Do card numbers ever touch your code, logs, or database?

**Fix:**
- Compute the order total server-side from stored prices; create the payment session/intent on the server with that amount; ignore client-sent totals.
- Grant entitlements only after server-side confirmation: verified webhook signature (§10) or a provider API lookup of the payment — never on the browser's success redirect alone.
- Use the provider's hosted checkout/elements so card data never touches your server; never log or store full card numbers or CVCs.
- Idempotency keys on charge/refund/credit operations; unique constraint per provider payment ID so replays credit once.
- Refunds: server-side, capped at paid amount minus prior refunds, to the original payment method, admin-authorized and audit-logged (§22).
- Reconcile: periodically compare provider records with your orders; alert on mismatches.
- Test mode keys and live keys separated; live secret keys server-only (§1), rotated if ever exposed.

**Verify:** Tamper with amount/quantity/product in the checkout request — the charged amount must still be the server price. Hit the success endpoint without paying — no entitlement. Replay the webhook — credited once. Attempt an over-refund — refused.
**Skip if:** The app takes no payments and grants nothing of value. Donations/tips still count as payments.

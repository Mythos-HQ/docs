# Payments

## In-app purchases

Add products in the portal (one-time unlocks, or consumables like extra lives), ask for the `payments` scope, then:

```js
const items = await Mythos.payments.products();          // [{ sku, title, price_cents, consumable }]
const r = await Mythos.payments.purchase('gold-dice');     // Mythos shows secure Stripe checkout in a new tab
Mythos.on('payments', async () => {                        // fires when the member comes back
  const owned = await Mythos.payments.entitlements();      // [{ sku, consumable, consumed, purchasedAt }]
});
```

On your server: `GET /api/apps/v1/entitlements?user=<appUserId>` and `POST /api/apps/v1/entitlements/consume { user, sku }`.
Webhooks: `payment.completed` and `payment.refunded` (a refund removes the entitlement).

Mythos takes 10%, buyers pay card processing on top, and each sale goes straight to the developer's Stripe balance.

## Paid apps

Set a one-time price per community. Communities pay through Stripe with buyer protection. You receive the price minus a 10% Mythos fee, paid out to your Stripe account after 3 days. Set up payouts in Account → Payments.

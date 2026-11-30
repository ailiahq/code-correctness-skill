# Boundaries

Use this reference when third-party code spreads through the application or the application needs wrappers, owned interfaces, and adapters at external boundaries.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Wrap Third-Party Code
- 02: The Adapter Pattern

---

## Lesson 01: Wrap Third-Party Code

### Source
- Post folder: `post_2026-08-07_12-46-56`
- Post date: `2026-08-07 12:46:56`
- Theme folder: `boundaries`
- Lesson folder: `01-wrap-third-party-code`

### Description
You can't stop a library from changing, but you decide how much of your code it touches. Calling the Stripe SDK directly in `checkout`, exactly as the docs show, gets copied into refunds, receipts, the ledger, reconciliation, webhooks and reports, until one search finds it in nine files. When a new major version removes `stripe.charges`, the build breaks everywhere, and fixing each file only lasts until the next change. Wrap the SDK in one small class that offers what the app needs in its own words, `Payments.charge(order)` and `Payments.refund(paymentId)`, with the SDK details (here `paymentIntents`) hidden inside. Checkout calls `payments.charge(order)`, and the next breaking change touches only the wrapper.

### Hashtags
#cleancode, #code, #programming

### Transcript
There's nothing wrong with this checkout function. It imports the payment SDK and calls it right where the charge happens, exactly like the docs show.

```ts
import Stripe from 'stripe';

const stripe = new Stripe(
  process.env.STRIPE_KEY,
);

export async function checkout(
  order: Order,
) {
  const charge =
    await stripe.charges.create({
      amount: order.total,
      currency: 'usd',
      source: order.card,
    });
  order.markPaid(charge.id);
}
```

So the rest of your codebase did the same thing, everywhere (`billing/refunds.ts`, `billing/receipts.ts`, `finance/ledger.ts`, `finance/reconcile.ts`, `ops/webhooks.ts`, `ops/reports.ts`...). One search and you can see how deep it reaches into your code (a search for `stripe.charges` finds 13 results in 9 files). And it all works, until there's a breaking change from the SDK.

```text
~/shop $ npm install stripe@latest
+ stripe@13.0.0
```

The new major version removes the old charge call and the build breaks everywhere it was used.

```text
checkout.ts   src/billing   Property 'charges' does not exist on type 'Stripe'. ts(2339)
refunds.ts    src/billing   Property 'charges' does not exist on type 'Stripe'. ts(2339)
receipts.ts   src/billing   Property 'charges' does not exist on type 'Stripe'. ts(2339)
ledger.ts     src/finance   Property 'charges' does not exist on type 'Stripe'. ts(2339)
...
```

You can't stop a library from changing, but what you control is how much of your code calls it directly. Fixing every broken file would work, but only until the next change. So instead, you wrap the SDK in one small class that does what your app actually needs—charge an order, refund a payment—and the SDK's details stay hidden inside it.

```ts
export class Payments {
  private stripe = new Stripe(
    process.env.STRIPE_KEY,
  );

  async charge(
    order: Order,
  ): Promise<string> {
    const intent = await this.stripe
      .paymentIntents.create({
        amount: order.total,
        currency: 'usd',
        payment_method: order.card,
        confirm: true,
      });
    return intent.id;
  }

  async refund(
    paymentId: string,
  ): Promise<void> {
    await this.stripe.refunds.create({
      payment_intent_id: paymentId,
    });
  }
}
```

So checkout calls your class instead, in words your app owns.

```ts
await payments.charge(order);
```

When the SDK has a breaking change again, only the wrapper needs to be updated and nothing else in your codebase needs to change. Every third-party library sits at a boundary. Wrap it and you depend on code you own, not code you don't (on screen: your codebase → wrapper → library).

---

## Lesson 02: The Adapter Pattern

### Source
- Post folder: `post_2026-08-09_12-06-50`
- Post date: `2026-08-09 12:06:50`
- Theme folder: `boundaries`
- Lesson folder: `02-the-adapter-pattern`

### Description
Translate at the border, not in the conversation. When the piece you depend on isn't ready, write the interface you wish you had, shaped by your own needs: `Payments.charge(amount, card): Promise<Receipt>`. `checkout` takes a `Payments` argument, so the real call can be written now and tested against a `FakeGateway` that approves every charge, which tests your logic rather than theirs. When the real provider arrives, its API may not match (`PaylinkClient.createCharge({ amountInCents, currency, token })`), and that mismatch must not leak into finished code. Put it in one `PaylinkAdapter implements Payments` that translates dollars to cents and a card to its token; `checkout` doesn't change a single line.

### Hashtags
#cleancode, #programming, #development

### Transcript
Sometimes the piece your code needs isn't ready yet. Maybe because the team responsible hasn't built it, or they haven't finalized the library. Instead of stopping your work, you can write the interface you wish you had. Its shape comes directly from what your own code needs.

```ts
export interface Payments {
  charge(
    amount: number,
    card: Card,
  ): Promise<Receipt>;
}
```

In this case, you provide the amount and card details, then expect a receipt back. Checkout takes it as an argument, and now you can write the real call, even though nothing behind it exists yet.

```ts
import { Payments } from './payments';

export async function checkout(
  cart: Cart,
  card: Card,
  payments: Payments,
) {
  const total = priceOf(cart);
  await payments.charge(total, card);
  return confirmOrder(cart);
}
```

It only has to implement that interface, so a fake that approves every charge is enough for now (`class FakeGateway implements Payments`). The tests pass, and they're testing your logic, not theirs.

```ts
it('charges the card', async () => {
  const order = await checkout(
    cart, card, new FakeGateway(),
  );
  expect(order.paid).toBe(true);
});
```

Once the provider is picked, you can finally build against the real thing (`npm install paylink`). But it may look nothing like the interface you wrote.

```ts
export class PaylinkClient {
  createCharge(params: {
    amountInCents: number;
    currency: string;
    token: string;
  }): Promise<PaylinkCharge>;
}
```

Here it wants cents instead of dollars, and a token instead of the card. That mismatch has to be resolved somewhere, and the one place it must not spread is into the code you've already finished. So it all goes into one new class instead, an adapter that implements your interface and calls theirs.

```ts
class PaylinkAdapter
  implements Payments {
  paylink = new PaylinkClient();

  async charge(amount: number, card: Card) {
    const charge = await this.paylink.createCharge({
      amountInCents:
        Math.round(amount * 100),
      currency: 'usd',
      token: card.token,
    });
    ...
  }
}
```

An adapter is really just a translator, taking what your code says and repeating it the way the provider needs to hear it. Now, if you look back at Checkout, not a single line of it has changed. Write the interface you need, build against it today, and let one adapter connect it to whatever finally ships (on screen: your code calls `charge(amount, card)` on your interface; the adapter calls Paylink's `createCharge(amountInCents, token)`).

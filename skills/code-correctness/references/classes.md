# Classes

Use this reference for class responsibilities and boundaries: names that need "and", methods that belong to another object's data, long functions hiding classes, workflow mixed with implementation detail, refactoring ahead of a real requirement, and splitting classes further than they earn.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Naming Pressure
- 02: Feature Envy
- 03: Hidden Classes
- 04: Policy and Detail
- 05: Prefactoring
- 06: Overengineering

---

## Lesson 01: Naming Pressure

### Source
- Post folder: `post_2026-09-08_12-00-03`
- Post date: `2026-09-08 12:00:03`
- Theme folder: `classes`
- Lesson folder: `01-naming-pressure`

### Description
A class you have to argue a name for is a class you haven't finished designing. Words like `Manager`, `Processor`, `Data` and `Info` are catch-alls you reach for when a class has no single responsibility. `OrderManager` prices orders (`subtotal`, `discount`, `tax`) and talks to the payment gateway (`charge`, `refund`, `statusOf`); renaming it `OrderPricing` makes the name a lie, and the honest name, `OrderPricingAndPayment`, exposes the problem: whenever a name needs "and", the class does more than one thing. Don't rename it; split it where the "and" sits, into `OrderPricing` and `OrderPayment`. A class name measures the code behind it, so if you can't name a class with a single noun phrase, split it until you can.

### Hashtags
None

### Transcript
Words like manager and processor in a class name are almost always a warning sign. They are catch-all words you reach for when a class lacks a single clear responsibility.

```ts
class OrderManager {}
class UserProcessor {}
class ReportData {}
class SessionInfo {}
```

Take this OrderManager.

```ts
class OrderManager {
  subtotal(order: Order): number;
  discount(order: Order): number;
  tax(order: Order): number;
  charge(amount: number): Charge;
  refund(charge: Charge): Refund;
  statusOf(charge: Charge): ChargeStatus;
}
```

Half of it prices an order, and the other half talks to the payment gateway (`charge`, `refund`, `statusOf`). You might try to clean it up by giving it a more specific name like OrderPricing. But that name is a lie, because a class named for arithmetic is still charging cards and issuing refunds. To make the name honest, you have to name both jobs.

```ts
class OrderPricingAndPayment {
```

And that brings us to the real issue: whenever you need an and, the class is doing multiple things. So stop trying to rename it, and split the class right where the and sits.

```ts
class OrderPricing {
  subtotal(order: Order): number;
  discount(order: Order): number;
  tax(order: Order): number;
}

class OrderPayment {
  charge(amount: number): Charge;
  refund(charge: Charge): Refund;
  statusOf(charge: Charge): ChargeStatus;
}
```

With the responsibilities separated, both classes get obvious, honest names. A class name is a measurement of the code behind it, not a label you choose. If you can't name a class with a single noun phrase, split it until you can.

---

## Lesson 02: Feature Envy

### Source
- Post folder: `post_2026-09-17_12-00-05`
- Post date: `2026-09-17 12:00:05`
- Theme folder: `classes`
- Lesson folder: `02-feature-envy`

### Description
When a method depends entirely on another object's data, move the method to the data. `BillingService.amountDue(subtotal, taxRate, payments)` looks like a clean pure calculation, but every argument comes from the same invoice, and when invoices gain a `credit` field, the signature and every caller change. Passing the whole `invoice` shortens the list but raises the real question: why does this method live on `BillingService` at all? A function that takes most of its arguments from one object is trying to be part of it. Move `amountDue()` onto `Invoice`, the arguments disappear, and callers just ask `invoice.amountDue()` without knowing any internals. The fix for a long argument list may be a different home, not a shorter list.

### Hashtags
None

### Transcript
At first glance, there is nothing wrong with this method. It takes 3 arguments, runs a pure calculation, and returns the result.

```ts
class BillingService {
  amountDue(
    subtotal: number,
    taxRate: number,
    payments: Payment[],
  ) {
    const tax = subtotal * taxRate;
    const paid = sum(payments);
    return subtotal + tax - paid;
  }
}
```

But look closer, and you notice every argument is coming from the same invoice.

```ts
const due = billing.amountDue(
  invoice.subtotal,
  invoice.taxRate,
  invoice.payments,
);
```

That cost becomes obvious the moment invoices gain a new field, like a credit (a fourth parameter `credit: number`, `- credit` in the return, and `invoice.credit` added at every call). In response, it might seem like the problem is the growing argument list, and the fix is to simply pass the entire invoice.

```ts
class BillingService {
  amountDue(invoice: Invoice) {
    const tax = invoice.subtotal * invoice.taxRate;
    const paid = sum(invoice.payments);
    return invoice.subtotal + tax - paid - invoice.credit;
  }
}

const due = billing.amountDue(invoice);
```

But if all the data belongs to the invoice, why is this method on BillingService? Because when a function takes most of its arguments from another object, it is trying hard to be part of that object. So move the method onto Invoice, and all those arguments disappear on their own.

```ts
class Invoice {
  amountDue() {
    const tax = this.subtotal * this.taxRate;
    const paid = sum(this.payments);
    return this.subtotal + tax - paid - this.credit;
  }
}

const due = invoice.amountDue();
```

Now the caller simply asks for what is due, without needing to know a single internal detail. When a function needs a lot of arguments, the fix might not be a shorter list, but a different home.

---

## Lesson 03: Hidden Classes

### Source
- Post folder: `post_2026-09-20_12-00-13`
- Post date: `2026-09-20 12:00:13`
- Theme folder: `classes`
- Lesson folder: `03-hidden-classes`

### Description
Stop splitting long functions by length; split them where the data stops being shared. A long function like `priceCart` already looks like a class: locals at the top, blocks below acting like methods, all tangled together. Extracting functions breaks down because every block reads and mutates the same locals (`subtotal`, `discount`, `weight`, `oversize`), so they'd have to be passed back and forth. First promote the locals to fields of a `CartPricer` class so each block can be extracted without arguments (`addLine`, `addParcel`, `shipping`, `owed`). Then map which methods touch which fields: the ones that share data form natural groups that become their own classes, `LineTotals` (subtotal and discount) and `Parcel` (weight and oversize), leaving `priceCart` to coordinate them. Short functions help reading; keeping logic with its data is what makes code easy to change.

### Hashtags
None

### Transcript
When a function gets too big, it starts looking like a class. Take this long function.

```ts
function priceCart(cart: Cart): Quote {
  let subtotal = 0
  let discount = 0
  let weight = 0
  let oversize = false
  for (const item of cart.items) {
    const line = item.price * item.qty
    subtotal += line
    if (item.onSale) discount += line * 0.1
    weight += item.weightKg * item.qty
    if (item.lengthCm > 120) oversize = true
  }
  let shipping = 5
  if (weight > 20) shipping = 12
  if (oversize) shipping = 25
  const total = subtotal - discount + shipping
  return { total, shipping }
}
```

At the top, you have local variables, and underneath are blocks of code behaving like methods (on screen, the function is overlaid as a class whose blocks are unnamed methods). A proper class gives you clear names and boundaries, but here, everything is tangled in one place, making it hard to understand the logic, see clear boundaries, or safely refactor it. Our goal is to separate these responsibilities into distinct classes with clear boundaries. But here, even simple extraction breaks down, because almost every block reads and mutates the same local variables, forcing you to pass state back and forth.

```ts
processCart(
  cart,
  subtotal,
  discount,
  weight,
  oversize
)
```

You can bypass that by promoting those locals into fields, letting you extract every block without passing any arguments.

```ts
class CartPricer {
  subtotal = 0
  discount = 0
  weight = 0
  oversize = false

  priceCart(cart: Cart): Quote {
    for (const item of cart.items) {
      this.addLine(item)
      this.addParcel(item)
    }
    const shipping = this.shipping()
    const total = this.owed() + shipping
    return { total, shipping }
  }

  addLine(item: Item) { /* ... */ }
  addParcel(item: Item) { /* ... */ }
  shipping() { /* ... */ }
  owed() { /* ... */ }
}
```

But this is only the first step. Next, we track which fields each method touches to see which logic actually belongs together.

| | subtotal | discount | weight | oversize |
|---|---|---|---|---|
| addLine | ● | ● | | |
| owed | ● | ● | | |
| addParcel | | | ● | ● |
| shipping | | | ● | ● |

Methods that share the same data form natural groups, which you can now pull out into their own dedicated classes.

```ts
class LineTotals {
  subtotal = 0
  discount = 0
  add(item: Item) {
    const line = item.price * item.qty
    this.subtotal += line
    if (item.onSale) this.discount += line * 0.1
  }
  owed() {
    return this.subtotal - this.discount
  }
}

class Parcel {
  weight = 0
  oversize = false
  add(item: Item) {
    this.weight += item.weightKg * item.qty
    if (item.lengthCm > 120) this.oversize = true
  }
  shipping() {
    let shipping = 5
    if (this.weight > 20) shipping = 12
    if (this.oversize) shipping = 25
    return shipping
  }
}
```

With all that work moved out, the original function now only coordinates them.

```ts
priceCart(cart: Cart): Quote {
  const totals = new LineTotals()
  const parcel = new Parcel()
  for (const item of cart.items) {
    totals.add(item)
    parcel.add(item)
  }
  const shipping = parcel.shipping()
  const total = totals.owed() + shipping
  return { total, shipping }
}
```

Shorter functions make code easier to read, but keeping logic with its data is what makes it easy to change.

---

## Lesson 04: Policy and Detail

### Source
- Post folder: `post_2026-09-23_12-00-06`
- Post date: `2026-09-23 12:00:06`
- Theme folder: `classes`
- Lesson folder: `04-policy-and-detail`

### Description
Is your module declaring the workflow or doing the work? If it's both, move the detail out. A module can declare the steps of a workflow and delegate each one (`validate`, `makeThumb`, `store`), or it can implement one step's details (the resize math in `makeThumb`), but it should never mix policy with implementation. `CheckoutService.placeOrder` delegates stock, payment, saving and email, yet computes the shipping fee inline, so it changes for two reasons: when the workflow changes (reserve stock first, deduct after payment) and when shipping rates change (`4.5` becomes `4.95`). Move the fee calculation into a `Pricing` class; then policy changes touch only the workflow and rate changes touch only `Pricing`.

### Hashtags
None

### Transcript
A module can declare the steps of a workflow and delegate every one of them. Or it can implement the specific details of one of those steps.

```ts
async function upload(img: Image) {
  await validate(img)
  const thumb = makeThumb(img)
  await store(img, thumb)
}

function makeThumb(img: Image) {
  const scale = 200 / img.width
  const h = img.height * scale
  return resize(img, 200, h)
}
```

What it should never do is both, mixing policy with implementation detail (the scaling math written inline inside `upload`). Take this checkout service, where 4 steps delegate cleanly, but a block of pricing math sits right in the middle.

```ts
class CheckoutService {
  async placeOrder(cart: Cart, user: User) {
    await this.stock.deduct(cart)
    let fee = cart.weightKg * 4.5
    if (cart.subtotal >= 100) fee = 0
    else if (user.hasPrime) fee /= 2
    const total = cart.subtotal + fee
    await this.payments.charge(user, total)
    await this.orders.save(cart, user)
    await this.email.confirmOrder(user)
  }
}
```

A clean module should have only one reason to change. Here, when policy changes to reserve stock first and deduct only after payment, the workflow steps need to change.

```ts
await this.stock.reserve(cart)
await this.payments.charge(user, total)
await this.stock.deduct(cart)
```

And when shipping rates increase, you have to edit the same module (`let fee = cart.weightKg * 4.95`). That is a violation of the Single Responsibility Principle. To fix it, move the implementation details out into a separate class, so the workflow only has to delegate.

```ts
class Pricing {
  total(cart: Cart, user: User) {
    let fee = cart.weightKg * 4.5
    if (cart.subtotal >= 100) fee = 0
    else if (user.hasPrime) fee /= 2
    return cart.subtotal + fee
  }
}

class CheckoutService {
  async placeOrder(cart: Cart, user: User) {
    await this.stock.deduct(cart)
    const total =
      this.pricing.total(cart, user)
    await this.payments.charge(user, total)
    await this.orders.save(cart, user)
    await this.email.confirmOrder(user)
  }
}
```

Now a policy change only touches the workflow, and a detail change only touches the class that does the work (the rate update edits only `Pricing`; the reserve-then-deduct change edits only `placeOrder`). So for every file you write, ask whether your module is declaring or doing. And if the answer is both, move the detail out.

---

## Lesson 05: Prefactoring

### Source
- Post folder: `post_2026-09-26_12-00-10`
- Post date: `2026-09-26 12:00:10`
- Theme folder: `classes`
- Lesson folder: `05-prefactoring`

### Description
Don't refactor on a guess: wait for a real requirement, reshape the code to make room for it, and only then add the feature. Refactoring toward an imagined future produces awkward accommodations, like a shared `validateEmail(form, strict = false)` flag the moment signups need stricter rules than invites. The lesson's coupon `switch` gets "simplified" into a percentage map, then needs `if ("off" in coupon)` for a fixed-amount coupon and `if ("cap" in coupon)` for a capped one, drifting further from simple. Instead, leave working code alone; if a new coupon fits the existing logic (`SUMMER25`), just add it. When a real requirement needs different logic (a fixed amount off), first restructure without changing behavior, extracting a `Discount` interface with `PercentOff`, then add `AmountOff` (and later `CappedPercentOff`) as new classes without touching the calculation that already works.

### Hashtags
None

### Transcript
Most refactoring starts the same way. You spot messy code, and you clean it up.

```ts
function signup(form: Form) {
  validateSignup(form);
}
function sendInvite(form: Form) {
  validateInvite(form);
}
function validateSignup(form: Form) {
  return form.email.includes("@");
}
function validateInvite(form: Form) {
  return form.email.includes("@");
}
```

(The two validators are merged into one `validateEmail(form)`.) But when you refactor on a guess, you can end up adding awkward conditions just to make the next requirement fit.

```ts
function signup(form: Form) {
  // Disallow disposable emails
  validateEmail(form, true);
}
function sendInvite(form: Form) {
  validateEmail(form);
}
function validateEmail(form: Form, strict = false) {
  if (strict && isDisposable(form.email)) return false;
  return form.email.includes("@");
}
```

Take this discount system.

```ts
function applyCoupon(code: Coupon, price: number) {
  switch (code) {
    case "SAVE10": return price * 0.90;
    case "SAVE20": return price * 0.80;
    case "HALF": return price * 0.50;
  }
}
```

Each coupon applies a different percentage off the price. These cases all do the same calculation, only the percentage changes. To simplify, we can put the percentages in a map and replace the switch with one formula.

```ts
function applyCoupon(code: Coupon, price: number) {
  const coupon = COUPONS[code];
  return price * (1 - coupon.pct / 100);
}

const COUPONS = {
  SAVE10: { pct: 10 },
  SAVE20: { pct: 20 },
  HALF: { pct: 50 },
};
```

Now adding another percentage coupon takes just one new entry (`SUMMER25: { pct: 25 }`). But what if the next coupon takes a fixed amount off the price (`WELCOME: { off: 5 }`)? Now the function needs a condition to choose which calculation to use.

```ts
function applyCoupon(code: Coupon, price: number) {
  const coupon = COUPONS[code];
  if ("off" in coupon)
    return price - coupon.off;
  return price * (1 - coupon.pct / 100);
}
```

When we design around a guess, each new requirement can push the code further from the simplicity we wanted.

```ts
function applyCoupon(code: Coupon, price: number) {
  const coupon = COUPONS[code];
  if ("off" in coupon)
    return price - coupon.off;
  if ("cap" in coupon)
    return price - Math.min(
      price * coupon.pct / 100, coupon.cap
    );
  return price * (1 - coupon.pct / 100);
}
```

So instead of guessing what comes next, let's go back and wait for a real requirement. If the change fits the logic we already have, we can simply add it.

```ts
function applyCoupon(code: Coupon, price: number) {
  switch (code) {
    case "SAVE10": return price * 0.90;
    case "SAVE20": return price * 0.80;
    case "HALF": return price * 0.50;
    case "SUMMER25": return price * 0.75;
  }
}
```

But if the change needs different logic, first reshape the code without changing its behavior so the new logic can be added separately. Here we move the percentage calculation into its own class. We give each coupon its percentage, then let the function delegate the calculation.

```ts
interface Discount {
  apply(price: number): number;
}

class PercentOff implements Discount {
  constructor(private pct: number) { }
  apply(price: number) {
    return price * (1 - this.pct / 100);
  }
}

function applyCoupon(code: Coupon, price: number) {
  const discount = COUPONS[code];
  return discount.apply(price);
}

const COUPONS = {
  SAVE10: new PercentOff(10),
  SAVE20: new PercentOff(20),
  HALF: new PercentOff(50),
  SUMMER25: new PercentOff(25),
};
```

Now we can add the new behavior in its own class without changing the calculation that already works.

```ts
class AmountOff implements Discount {
  constructor(private off: number) { }
  apply(price: number) {
    return price - this.off;
  }
}

// COUPONS gains: WELCOME: new AmountOff(5),
```

The real change showed us where we needed flexibility. Now the refactor supports other variations too.

```ts
class CappedPercentOff implements Discount {
  constructor(private pct: number, private cap: number) { }
  apply(price: number) {
    return price - Math.min(
      price * this.pct / 100, this.cap
    );
  }
}

// COUPONS gains: CAPPED: new CappedPercentOff(20, 10),
```

So if the code already works, we can leave it alone until a real requirement gives us a reason to refactor. Then we make room for that change without altering the existing behavior, and then add the new feature.

---

## Lesson 06: Overengineering

### Source
- Post folder: `post_2026-09-30_12-00-02`
- Post date: `2026-09-30 12:00:02`
- Theme folder: `classes`
- Lesson folder: `06-overengineering`

### Description
Split when the code asks for it, not when a rule does. Keep classes small, give each one reason to change, name it in one phrase, keep decisions apart from details: every one of those rules turns one class into many, which is usually good because new features land as new classes. But no rule says stop, and past a point the pieces add nothing; that's overengineering. Take a split only as far as the next class does something for you, and a class can do four things: let you test one piece on its own (a `Cart` total testable without a database once `CartStore` takes the persistence), remove duplication so a fix happens once (shared `Pricing` for checkout and invoice), give a name to a concept that had none (`Shipping`, `Returns`), or hold new behavior so working code doesn't change (`CardPayment`, `PayPalPayment`, `ApplePayPayment`). Anything beyond that is an element you didn't need, and simple design keeps those to a minimum.

### Hashtags
None

### Transcript
Almost every rule about clean code points in the same direction.

```ts
class OrderManager {
  items
  customer
  total() { }
  tax() { }
  discount() { }
  save() { }
  load() { }
  emailReceipt() { }
  smsReceipt() { }
}
```

Keep classes small (persistence moves to `OrderStore`, receipts to `OrderNotifier`). Give each one a single job so it has one reason to change (`OrderNotifier` splits into `EmailNotifier` and `SmsNotifier`). Name it in one clear phrase (`OrderManager` becomes `Order` and `OrderPricing`). And keep the decisions apart from the details (`TaxPolicy` and `DiscountPolicy` split out of `OrderPricing`). Every one of them turns one class into many.

```ts
class Order { items; customer }
class OrderPricing { total() { } }
class TaxPolicy { tax() { } }
class DiscountPolicy { discount() { } }
class OrderStore { save() { } load() { } }
class EmailNotifier { emailReceipt() { } }
class SmsNotifier { smsReceipt() { } }
```

And generally, that is what we want because it allows a feature to land as a new class without much changes to existing code (a `PushNotifier` just joins the list). But nothing in those rules says stop. You can keep splitting, and past a point, the pieces add nothing (on screen the class list keeps multiplying). That is over-engineering. So how far do you take it? Only as far as the next class still does something for you. And there are only 4 things it can do.

```ts
class Cart {
  total() { return sum(this.items) }
  constructor(db) { this.db = db }
  save() { this.db.save(this.items) }
}

test('cart total', () => {
  const db = new Database()
  const cart = new Cart(db)
  expect(cart.total()).toBe(30)
})
```

It can let you test one piece on its own so you can check it without running everything around it.

```ts
class Cart {
  total() { return sum(this.items) }
}

class CartStore {
  constructor(db) { this.db = db }
  save() { this.db.save(this.items) }
}

test('cart total', () => {
  const cart = new Cart()
  expect(cart.total()).toBe(30)
})
```

It can remove code that was written twice, so a fix only has to be made once.

```ts
class Checkout {
  pay(cart) { charge(pricing.total(cart)) }
}

class Pricing {
  total(cart) {
    const tax = cart.subtotal * 0.2
    return cart.subtotal + tax
  }
}

class Invoice {
  print(cart) { show(pricing.total(cart)) }
}
```

It can give a name to something that never had one, so the next person can find it.

```ts
class Shipping {
  ship() { }
  track() { }
  changeAddress() { }
}

class Returns {
  returnItem() { }
  refund() { }
  exchange() { }
}
```

Or it can hold new behavior, so nothing that already works has to change.

```ts
class CardPayment { pay() { } }
class PayPalPayment { pay() { } }
class ApplePayPayment { pay() { } }
```

Anything past that is an element you did not need, and the last rule of simple design is to have as few of those as you can.

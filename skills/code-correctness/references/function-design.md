# Function Design

Use this reference for where a function lives and what it is called: public versus private boundaries in a context, names that state intent instead of implementation, and how long a function name should be.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Function Contexts
- 02: Naming Altitude
- 03: Name Length

---

## Lesson 01: Function Contexts

### Source
- Post folder: `post_2026-08-29_12-00-03`
- Post date: `2026-08-29 12:00:03`
- Theme folder: `function-design`
- Lesson folder: `01-function-contexts`

### Description
Read `private` as a promise about what's allowed to change, not as access control. Every function belongs to a context, a cooperative group of functions and the data they share; its public interface sits higher and says what the context does, while private internals below handle how. That boundary is a decision about change: public is what you expect to hold still, private is what you expect to keep moving. When `OrderNotifier` leaves its general `send(to, subject, body)` helper public, other modules call it directly for refunds and cancellations, so a change to the delivery format ripples through every caller. Making `send` private forces those uses into dedicated public events (`orderRefunded`, `orderCancelled`), and the next delivery change stays inside the class.

### Hashtags
None

### Transcript
Every function you write belongs to a context. That context is a cooperative grouping of functions and the data they share.

```ts
find(query: string) {
  return this.rank(this.tokenize(query));
}

tokenize(query: string) {
  return query.toLowerCase().split(/\s+/);
}

rank(terms: string[]) {
  return this.documents.filter(d => d.has(terms));
}

documents: Doc[];
```

Inside that grouping, the public interface sits at a higher level to describe what it does, while the private internals sit below to handle how.

```ts
public find(query: string) {
  return this.rank(this.tokenize(query));
}

private tokenize(query: string) {
  return query.toLowerCase().split(/\s+/);
}

private rank(terms: string[]) {
  return this.documents.filter(d => d.has(terms));
}

private documents: Doc[];
```

That boundary is really a decision about change. It marks what you expect to hold still and what you expect to keep moving (`rank` can change to `this.documents.sort(byRelevance(terms))` without any caller noticing). To see what happens when that split goes wrong, take a context designed to send order emails.

```ts
class OrderNotifier {
  public orderConfirmed(order: Order) {
    this.send(
      order.email,
      `Order ${order.id} confirmed`,
      receipt(order),
    );
  }

  public orderShipped(order: Order) {
    this.send(
      order.email,
      `Order ${order.id} shipped`,
      tracking(order),
    );
  }

  public send(to: string, subject: string, body: string) {
    mailer.deliver(to, subject, body);
  }
}
```

Because its general send helper was left public, other modules reach straight for it whenever the interface lacks what they need.

```ts
notifier.send(
  order.email,
  `Order ${order.id} refunded`,
  refundNote(order),
);

notifier.send(
  order.email,
  `Order ${order.id} cancelled`,
  cancelNote(order),
);
```

So when the delivery format changes, every external call that depended on how emails are sent has to change too (each call becomes `notifier.send(order.email, "order-refunded", order)` and so on). By moving that helper private, you force those external use cases inside as dedicated public events.

```ts
public orderRefunded(order: Order) {
  this.send(order.email, "order-refunded", order);
}

public orderCancelled(order: Order) {
  this.send(order.email, "order-cancelled", order);
}

// callers
export function refund(order: Order) {
  notifier.orderRefunded(order);
}

export function cancelOrder(order: Order) {
  notifier.orderCancelled(order);
}
```

Now the next time the delivery mechanism changes, the entire update is contained right here (inside `OrderNotifier`'s public events and its private `send`). In the end, the boundary you draw is your intent. Expose the high-level concepts that hold still and hide the low-level details that change.

---

## Lesson 02: Naming Altitude

### Source
- Post folder: `post_2026-09-01_12-00-02`
- Post date: `2026-09-01 12:00:02`
- Theme folder: `function-design`
- Lesson folder: `02-naming-altitude`

### Description
Don't name a function after what the code does; name it after why you'd call it. `isCartOver50(cart)` passes every usual naming test (clear, searchable, accurate), but it restates the implementation, so when the rule changes the name becomes a lie or every caller has to change. A name one level of abstraction above the code, `qualifiesForFreeShipping(cart)`, describes what the code achieves: callers read as intent (`if (qualifiesForFreeShipping(cart)) order.shippingFee = 0;`) and the body can evolve to `total >= 75 || cart.isAllDigital()` freely. The same applies everywhere: `trimAndLowercase` and `writeToRedis` describe mechanics, while names like `save(session)` describe the concept.

### Hashtags
None

### Transcript
By every standard test for good naming, this function looks completely fine. It is clear, searchable, and tells you exactly what the comparison inside does.

```ts
function isCartOver50(cart: Cart): boolean {
  return cart.total() >= 50;
}
```

The flaw is that it restates the implementation when it should be explaining what that implementation is for. When the name sits one level above the implementation, it describes what the code achieves and hides how it is done.

```ts
function qualifiesForFreeShipping(cart: Cart): boolean {
  return cart.total() >= 50;
}
```

Every place that calls it now reads as clear intent, while the implementation remains free to evolve.

```ts
function qualifiesForFreeShipping(cart: Cart): boolean {
  return cart.total() >= 75 || cart.isAllDigital();
}

if (qualifiesForFreeShipping(cart)) order.shippingFee = 0;
```

The rule applies to every function you write.

```ts
function trimAndLowercase(email: string): string {
  return email.trim().toLowerCase();
}
const email = trimAndLowercase(input.email);

function writeToRedis(session: Session) {
  redis.set(session.id, session.data);
}
writeToRedis(session);
```

Keep the name one level of abstraction above the code, describing the concept rather than the implementation (`writeToRedis` becomes `save(session)`).

---

## Lesson 03: Name Length

### Source
- Post folder: `post_2026-09-04_12-00-03`
- Post date: `2026-09-04 12:00:03`
- Theme folder: `function-design`
- Lesson folder: `03-name-length`

### Description
Stop arguing about how long a function name should be; count its neighbours. For variables, the wider the scope, the longer the name: `i` is fine inside a one-line loop, while a constant shared across files needs words like `PROMOTION_CODE_EXPIRY_DAYS` to avoid colliding with `ABANDONED_CART_EXPIRY_DAYS`. For functions the rule runs backwards. In a narrow scope, such as eight private helpers in `CsvImporter` doing variations of file work, extra words are what tell them apart (`openSourceFileForStreaming`, `openRejectsFileForWriting`, `openCheckpointFileForResuming`). Functions used across the whole codebase represent distinct general operations, where one verb says everything (`File.open`, `JSON.parse`, `Object.freeze`) and short names keep every call site clean.

### Hashtags
None

### Transcript
The wider a variable scope, the longer its name needs to be. But for functions, that rule runs completely backwards. For variables, that makes intuitive sense. When something only lives for a line or 2, even a single letter is fine because nothing else in scope is competing with it.

```ts
for (let i = 0; i < this.items.length; i++) {
  total += this.items[i].price;
}

orders.sort((a, b) => a.total - b.total);
```

But widen that scope to multiple files and you need descriptive words so it does not collide with everything around it.

```ts
const PROMOTION_CODE_EXPIRY_DAYS = 30;
const ABANDONED_CART_EXPIRY_DAYS = 7;
```

With functions though, that dynamic flips. A narrow scope is what actually forces names to be longer and more specific.

```ts
// src/import/CsvImporter.ts
class CsvImporter {
  private openSourceFileForStreaming() {}
  private openRejectsFileForWriting() {}
  private openCheckpointFileForResuming() {}
  private readNextBatchOfSourceRows(handle: Handle) {}
  private readCheckpointOffsetIfPresent(handle: Handle) {}
  private writeRejectedRow(row: Row, reason: string) {}
  private writeCheckpointOffsetAfterBatch(offset: number) {}
  private closeAllOpenHandlesOnFailure() {}
}
```

You can see why in this importer class, where 8 private helpers all handle different file operations. Because they all live in the same narrow context, doing subtle variations of the same job, extra words are essential just to tell them apart (the three `open...` helpers differ only in their last words). Push that scope out to the whole codebase though, and functions represent distinct general operations, where a single verb says everything.

```ts
File.open(path)
Math.log(value)
JSON.parse(text)
Object.freeze(config)
```

And because they get called from everywhere, keeping that name short makes every call site clean and convenient.

```ts
File.open(sourcePath)
File.open(reportPath)
File.open(configPath)
```

So before you debate how long a function's name should be, look at how wide its scope actually is.

# Error Handling

Use this reference for return codes, exception contracts, third-party exception types, special cases, expected alternatives, and defensive null handling.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Exceptions Over Return Codes
- 02: Write Try-Catch First
- 03: Wrap Third-Party APIs
- 04: The Special Case Pattern
- 05: The Null Problem

---

## Lesson 01: Exceptions Over Return Codes

### Source
- Post folder: `post_2026-04-12_13-50-31`
- Post date: `2026-04-12 13:50:31`
- Theme folder: `error-handling`
- Lesson folder: `01-exceptions-over-return-codes`

### Description
Use exceptions, not return codes, so the algorithm can breathe. In `sendMessage`, every step (verify the session, resolve the channel, moderate the content, broadcast) is wrapped in a check that returns a status like `"expired"`, `"closed"` or `"blocked"`, so the reader holds the happy path and the failure branches at once, and each new step adds another level of nesting. Return codes force two concerns into one structure where neither is readable alone. With exceptions, `deliverMessage` is just the four steps and `sendMessage` is just a `try`/`catch` that calls `notifySender`; the algorithm doesn't know about error handling and the error handling doesn't know about the algorithm.

### Hashtags
None

### Transcript
What does this function do?

```js
function sendMessage(msg) {
  const sender = verifySession(msg.token);
  if (sender !== null) {
    const channel = resolveChannel(msg.to);
    if (channel.active) {
      const content = moderate(msg.text);
      if (content.ok) {
        broadcast(channel, sender, content);
        return "sent";
      } else { return "blocked"; }
    } else { return "closed"; }
  } else { return "expired"; }
}
```

Take a moment. Somewhere inside the nesting, there's an answer, a sequence of steps that is the function (`verifySession`, `resolveChannel`, `moderate`, `broadcast`). But the error handling wraps every step so tightly that the algorithm disappears. You're reading two things at once: what happens when it works and what happens when it doesn't. Your eyes jump between the logic and the failure branches, trying to hold both in your head. And every new step makes it worse. Another check, another level of nesting, another else branch, pushing the real work further from view. That's the real cost of return codes. They force two concerns into one structure, and neither one is readable on its own. Now look at this. Same function with exceptions.

```js
function sendMessage(msg) {
  try {
    deliverMessage(msg);
  } catch (error) {
    notifySender(msg.token, error);
  }
}

function deliverMessage(msg) {
  const sender = verifySession(msg.token);
  const channel = resolveChannel(msg.to);
  const content = moderate(msg.text);
  broadcast(channel, sender, content);
}
```

The error handling moves to one place, and the algorithm stands on its own. Verify the session, resolve the channel, moderate the content, broadcast to members. Four steps. That's what the function does. You couldn't see it before because every step was wrapped in a check, and every check pushed the next step deeper. With exceptions, each concern is independent. The algorithm doesn't know about error handling (`deliverMessage`). The error handling doesn't know about the algorithm (`sendMessage`). You can read either one without the other getting in the way. When two concerns share one function, separate them. Let the algorithm be an algorithm, and let the errors be errors.

---

## Lesson 02: Write Try-Catch First

### Source
- Post folder: `post_2026-04-22_12-39-30`
- Post date: `2026-04-22 12:39:30`
- Theme folder: `error-handling`
- Lesson folder: `02-write-try-catch-first`

### Description
Define the contract before you write the logic. When code can throw, write the `try`/`catch`/`finally` first, test-first. For `withdraw(accountId, amount)`, whose failure would break everything that depends on it, the lesson first writes a failing test expecting `TransactionFailed`, then makes the `catch` translate anything thrown into `TransactionFailed`, keeps `lock.release(accountId)` in `finally`, and passes the test with a deliberately invalid load. The `try` block is now a contract: callers know exactly what this function can throw and handle it, tests across the codebase go green, and any logic added inside the `try` later (`assertActive`, `debit`, `save`) stays inside that contract.

### Hashtags
#code, #cleancode, #programming, #developer

### Transcript
Write your try-catch-finally first when you expect the logic to throw an exception, even before writing the logic. Take this withdraw function.

```js
async function withdraw(accountId, amount) {
  const account = await db.load(accountId);
  account.assertActive();
  account.debit(amount);
  await db.save(account);
  await lock.release(accountId);
}
```

The whole codebase runs fine as long as this function runs fine. But the moment it breaks, everything that depends on it breaks with it. Now, we could wrap the logic in error handling here, but let's try a different approach. Start with the try-catch-finally.

```js
async function withdraw(accountId, amount) {
  try {
  } catch (e) {
  } finally {
    await lock.release(accountId);
  }
}
```

We start by writing a test for the failure we expect. Let's say when something goes wrong here, this function should throw TransactionFailed. Our test fails since the function doesn't throw any error. So in the catch, we translate anything that gets thrown into TransactionFailed. Inside the try, we fetch an invalid account, and the test passes.

```js
async function withdraw(accountId, amount) {
  try {
    const account = await db.load("invalid");
  } catch (e) {
    throw new TransactionFailed(e);
  } finally {
    await lock.release(accountId);
  }
}
// test: throws TransactionFailed ✓
```

Every caller now knows this function can throw TransactionFailed. The try-catch is the contract, stating what the function handles and what the caller should expect. And the tests that were breaking across the codebase go green, because every caller knows what to expect from this function and handles it. And from here, anything we add inside the try stays inside the contract.

```js
async function withdraw(accountId, amount) {
  try {
    const account = await db.load(accountId);
    account.assertActive();
    account.debit(amount);
    await db.save(account);
  } catch (e) {
    throw new TransactionFailed(e);
  } finally {
    await lock.release(accountId);
  }
}
```

So write it first. Define the contract before the logic, and whatever you add after stays contained. No other part of the system breaks with it.

---

## Lesson 03: Wrap Third-Party APIs

### Source
- Post folder: `post_2026-06-22_16-06-04`
- Post date: `2026-06-22 16:06:04`
- Theme folder: `error-handling`
- Lesson folder: `03-wrap-third-party-apis`

### Description
Exception types are part of your design, so stop catching a library's exceptions directly. A caller that catches `NoSuchKeyException`, `SdkClientException` and `S3Exception` separately, only to handle all three identically, has inherited distinctions the library needs and yours doesn't, and is coupled to the library's structure. Put a class in between: `ObjectStore` holds the `S3Client`, knows its exception types and translates them into the ones your system needs, here a single `StorageFailure`. Callers now catch only types you defined, and replacing S3 with Google Cloud Storage means changing only the wrapper; everything else keeps calling `store.fetch(key)` and catching `StorageFailure`.

### Hashtags
#cleancode, #programming, #development

### Transcript
Exception types are part of your code's design. But if you're catching a library's exceptions directly, you've inherited the library's shape as your own. Look at this catch block.

```java
S3Client s3 = new S3Client(region);
try {
  s3.getObject(key);
} catch (NoSuchKeyException e) {
  notifyOps(e);
  logger.log("Fetch failed", e);
} catch (SdkClientException e) {
  notifyOps(e);
  logger.log("Fetch failed", e);
} catch (S3Exception e) {
  notifyOps(e);
  logger.log("Fetch failed", e);
}
```

3 exception types from the library, but the code handles all 3 the same way. These aren't distinctions your code needs, they're distinctions the library has. Direct dependency on a library's structure is the problem. Your codebase shouldn't be tightly coupled to it. Your code should have a structure you chose. But you can't change the library. So how do you get there? Put a class in between.

```java
class ObjectStore {
  S3Client s3;

  File fetch(String key) {
    try {
      return s3.getObject(key);
    } catch (NoSuchKeyException e) {
      throw new StorageFailure(e);
    } catch (SdkClientException e) {
      throw new StorageFailure(e);
    } catch (S3Exception e) {
      throw new StorageFailure(e);
    }
  }
}
```

The wrapper holds the library. It knows the library's exception types and translates them into whatever your system actually needs. Maybe that's one exception. Maybe it's a different split entirely. Either way, the types your code catches are types you defined. From there, everything gets cleaner.

```java
ObjectStore store = new ObjectStore();
try {
  store.fetch(key);
} catch (StorageFailure e) {
  notifyOps(e);
  logger.log("Fetch failed", e);
}
```

The wrapper is the library's connector to your code. It also makes the library swappable. Want to replace S3 with Google Cloud Storage? Only the wrapper needs to be updated.

```java
class ObjectStore {
  GcsClient gcs;

  File fetch(String key) {
    try {
      return gcs.getObject(key);
    } catch (NoSuchObjectException e) {
      throw new StorageFailure(e);
    } catch (GcsClientException e) {
      throw new StorageFailure(e);
    } catch (GcsException e) {
      throw new StorageFailure(e);
    }
  }
}
```

Everything else in your system uses the same API your wrapper defined and catches the same StorageFailureException. Exception types are part of your code's design. They should belong to you, not to whichever library you happened to install. Wrap third party APIs and design becomes a decision again (on screen: your code → ObjectStore wrapper → StorageFailure → library).

---

## Lesson 04: The Special Case Pattern

### Source
- Post folder: `post_2026-06-29_13-02-45`
- Post date: `2026-06-29 13:02:45`
- Theme folder: `error-handling`
- Lesson folder: `04-the-special-case-pattern`

### Description
Stop using `catch` as an `if`. The tax code looks up a rule for the order's region and, when `findFor` throws `NoRuleFound`, falls back to `subtotal * STANDARD_RATE` in the catch block. Both paths are normal and both produce tax, so the exception isn't catching a failure; it's one of two planned branches. Apply the Special Case pattern: create a `StandardTaxRule` with the same shape as the regional rules and have the lookup return it instead of throwing. The lookup never fails, the caller needs no exception handling, and the flow becomes one path: `taxRules.findFor(region).calculate(subtotal)`. Exceptions are for what actually breaks, not for branches the code already expects.

### Hashtags
#cleancode, #programming, #development, #coding

### Transcript
This code calculates tax for an order.

```java
TaxRule rule;
double tax;
try {
  rule = taxRules.findFor(region);
  tax = rule.calculate(subtotal);
} catch (NoRuleFound e) {
  tax = subtotal * STANDARD_RATE;
}
total += tax;
```

It looks up the rule for the order's region, applies it to the subtotal, and adds the result to the total. When no rule matches the region, the lookup throws an exception, and the catch block handles it by using the standard rate instead. But if we look at the actual flow, the catch is acting as a condition rather than an edge case (on screen: a flowchart where `findFor(region)` branches to either `rule.calculate` or `subtotal × RATE`, both ending in tax). The calculation can go two ways, both normal, both producing tax. The exception isn't catching something that broke. It's catching one of the two regular paths the logic expects to take. So this shouldn't be an exception. And there's a better way to handle that. If we review this function, it returns a rule for known regions and throws when none matches (`throw new NoRuleFound();`). We make a tax rule for the default tax, same shape as the regional rules.

```java
class StandardTaxRule implements TaxRule {
```

Then in the lookup, we return that instead of throwing an exception.

```java
return new StandardTaxRule();
```

Now the lookup never fails and the caller doesn't need exception handling anymore.

```java
TaxRule rule = taxRules.findFor(region);
double tax = rule.calculate(subtotal);
total += tax;
```

The existing flow that we had, it now becomes simpler. It's just one path, with no exception. Exceptions are for what actually breaks, not for branches the code already plans for.

---

## Lesson 05: The Null Problem

### Source
- Post folder: `post_2026-07-09_12-14-38`
- Post date: `2026-07-09 12:14:38`
- Theme folder: `error-handling`
- Lesson folder: `05-the-null-problem`

### Description
Don't guard against null; stop returning it. Every method that returns null forces its callers to check, which builds pyramids of `!= null` checks, and one missed check becomes a `NullPointerException` far from its cause. Where absence has a sensible value, return it: `getOrders()` returns an empty list (iterating it does nothing) and `getDiscount()` returns `0.0` (subtracting it changes nothing), and the pyramid flattens into a single loop. Null is sometimes a legitimate answer, like `currentUser()` when nobody is signed in, which the caller checks as part of its logic. Where something has actually gone wrong, throw an exception such as `ConfigMissing(path)` instead of returning null, so the failure names its cause and can be handled at the right level.

### Hashtags
#cleancode, #code, #programming, #development

### Transcript
When a method returns null, every caller has to guard against it. This is why this code looks like a pyramid where each level checks the result of the call below.

```java
List<Order> orders = customer.getOrders();
if (orders != null) {
  for (Order o : orders) {
    Double discount = o.getDiscount();
    if (discount != null) {
      total += o.getAmount() - discount;
    }
  }
}
```

A missed check anywhere becomes a null pointer exception at runtime, usually caught far from where the problem started.

```text
NullPointerException: 'orders' was null
  at OrderTotal.calculate (order_total:14)
  at HttpServer.run (http_server:45)
```

This is the kind of code we want to avoid, and the fix isn't writing more checks. It's having fewer methods return null in the first place. We can't eliminate every one, but we can fix most. Take getOrders. When there are no orders, returning an empty list works just as well, since iterating an empty list does nothing, which is exactly what "no orders" should mean.

```java
public List<Order> getOrders() {
  if (orders == null) return List.of();
  return orders;
}
```

The outer check is no longer needed. Same idea for the discount. Returning 0 when there isn't one means subtracting 0 does nothing, so the result stays the same.

```java
public Double getDiscount() {
  if (discount == null) return 0.0;
  return discount;
}
```

The inner check disappears too, and the pyramid flattens to a single loop.

```java
List<Order> orders = customer.getOrders();
for (Order o : orders) {
  Double discount = o.getDiscount();
  total += o.getAmount() - discount;
}
```

This works when the absence has a sensible value, where no orders is an empty list and no discount is 0. But null isn't always wrong. Sometimes null is the answer. The signed-in user might be null, and the caller checks that as part of the logic, not as a defense.

```java
public User currentUser() {
  return auth.signedInUser();
}

if (currentUser() == null) {
  navigateToLoginScreen();
}
```

What's left are the edge cases where something has actually gone wrong and returning null fails silently (`return null;`). Throw an exception instead. An exception names the cause and points to where it broke, so you can trace it and handle it at the right level.

```java
throw new ConfigMissing(path);
...
catch (ConfigMissing e) {
  log.error("Missing config", e);
}
```

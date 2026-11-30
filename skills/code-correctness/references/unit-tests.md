# Unit Tests

Use this reference for TDD sequencing, test cleanliness, change safety, and readable setup-action-outcome structure.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: The Three Laws of TDD
- 02: Keep Your Tests Clean
- 03: Tests Enable the -ilities
- 04: Writing Clean Tests
- 05: One Concept Per Test
- 06: F.I.R.S.T.

---

## Lesson 01: The Three Laws of TDD

### Source
- Post folder: `post_2026-08-11_12-12-21`
- Post date: `2026-08-11 12:12:21`
- Theme folder: `unit-tests`
- Lesson folder: `01-the-three-laws-of-tdd`

### Description
Stop writing code your tests didn't ask for. Test-driven development has three laws: you may not write production code until a test fails, you write only enough of the test to fail (not compiling counts as failing), and you write only enough production code to make it pass. The lesson builds `canEdit(user, post)` this way. The first test, "the author can edit", passes with `return true`, which looks like cheating until the second test, "anyone else cannot", fails; the next smallest step is `return post.authorId === user.id`. Every line of production code exists because a test asked for it, so the code is covered before it is written.

### Hashtags
#cleancode, #programming, #development

### Transcript
We usually write the code first and add tests later, if we add them at all. But in Test Driven Development, you don't get to write production code until you have a test that fails. And you write just enough of that test to fail, and then you stop. Then you write just enough production code to pass that test, and no more. That's a lot of stopping, but it's why your tests always stay one step ahead of your code. Say the job is to work out whether someone is allowed to edit a post (on screen: a post by "ana", "Notes from the team offsite", with an edit control). So you start with the test, and it calls a function even if nobody has written that yet.

```ts
// canEdit.test.ts
const post = { authorId: "ana" };

test("the author can edit", () => {
  expect(canEdit({ id: "ana" }, post))
    .toBe(true);
});
```

It doesn't even compile, and that already counts as failing. So you stop writing the test and write the smallest thing that makes it pass, and that's enough.

```ts
// canEdit.ts
export function canEdit(user, post) {
  return true;
}
```

It says yes to everyone, which looks like cheating until the second test arrives.

```ts
test("anyone else cannot", () => {
  expect(canEdit({ id: "bo" }, post))
    .toBe(false);
});
```

That one asks about someone who is not the author, and yes is the wrong answer (the test run shows `✗ anyone else cannot`, `Expected: false`, `Found: true`). So again, you write just enough production code to pass it.

```ts
export function canEdit(user, post) {
  return post.authorId === user.id;
}
```

Every line of production code exists because a test asked for it. So your code is always covered by tests, even before it's written.

---

## Lesson 02: Keep Your Tests Clean

### Source
- Post folder: `post_2026-08-14_12-23-27`
- Post date: `2026-08-14 12:23:27`
- Theme folder: `unit-tests`
- Lesson folder: `02-keep-your-tests-clean`

### Description
Hold your test to production's standard, or production will sink to theirs. Tests don't ship, but every new feature starts in them, so tangled tests turn small changes into large ones and you spend more time keeping tests working than building the feature. When a tangled test breaks and can't tell you what it wanted, it gets skipped; enough of that and most of the suite is skipped (the lesson's test panels end at 10 passing, 24 skipped and 8 passing, 26 skipped). Behavior keeps changing and tests have to change with it, and only a test you can read is a test you can update. Write tests to the same standard as production code, because you are their reader every day.

### Hashtags
None

### Transcript
Tests don't ship, so they don't have to be clean. That sounds reasonable. But every new feature starts here. You are in this code first, before production. So a change that should be small stops being small. You spend more time keeping the tests working than building the feature. Then a test breaks, and it is too tangled to tell you what it wanted, so you skip it.

```ts
it.skip('rejects an expired card',
  async () => {
    const ctx = await mk(
      cfg({ mode: 2 }, stubs.db, null))
    setup(ctx); prime(ctx, seed(3))
    ctx.opts =
      { ...ctx.opts, retry: true }
    const r = await run(ctx,
      payload(ctx, { id: 7 }),
      true, false)
    expect(r.out[0].v)
      .toBe(ctx.exp[0].v)
  })
```

Do that enough times, and most of your tests are skipped (the test panel: `10 passing, 24 skipped`). Every skip for the same reason: they stopped being readable (in `shipping.test.ts`, "ships free over 50" is flagged, with `8 passing, 26 skipped`). But behavior changes, and then the test has to change with it. But a test you can read is a test you can update.

```ts
it('ships free over 100', () => {
  expect(shipping(120)).toBe(0)
})
```

So write clean tests. You are the reader here, every single day.

---

## Lesson 03: Tests Enable the -ilities

### Source
- Post folder: `post_2026-08-15_14-15-15`
- Post date: `2026-08-15 14:15:15`
- Theme folder: `unit-tests`
- Lesson folder: `03-tests-enable-the-ilities`

### Description
Stop guarding code you're afraid of. Write the tests that make you willing to change it. "If it works, don't touch it" comes from not knowing what a change would break. Once tests check the behavior, how it's implemented is up to us. The lesson replaces a slow `duplicateEmails` with a Set-based rewrite; a failing test points at what the rewrite lost (case-insensitive matching through `normalize`), the fix restores it, and the same tests then allow another rewrite purely for readability with `Map.groupBy`. Tests keep code flexible, maintainable and reusable, not by proving it is right but by keeping it something we are still willing to change.

### Hashtags
None

### Transcript
If it works, don't touch it ("The Ancient Order of Legacy Code"). We have all said that one. Not because it is good code, half the time it is a mess and we know it, but it works, and if we break something in there, we might not find out. Unless we have tests that are checking the behaviour.

```ts
function duplicateEmails(users: User[]) {
  const seen: string[] = [];
  for (const u of users) {
    const key = normalize(u.email);
    const n = users.filter(
      x => normalize(x.email) === key
    ).length;
    if (n > 1 && !seen.includes(key)) {
      seen.push(key);
    }
  }
  return seen;
}
```

The tests on screen:

- finds nothing in an empty list
- finds nothing when every address is unique
- reports an address that appears twice
- reports an address once, however many times it repeats
- treats Ada@Example.com and ada@example.com as the same person

Then how that behaviour is implemented is up to us. If it is slow, we can replace it with a completely different approach.

```ts
function duplicateEmails(users: User[]) {
  const seen = new Set<string>();
  const repeated = new Set<string>();
  for (const u of users) {
    if (seen.has(u.email)) {
      repeated.add(u.email);
    } else seen.add(u.email);
  }
  return [...repeated];
}
```

And if it breaks something, a failing test says so, and says exactly what (the rewrite dropped `normalize`, so the Ada@Example.com / ada@example.com case is the one that fails). So we fix what it pointed at, and the behaviour is back to what it was. Ours.

```ts
function duplicateEmails(users: User[]) {
  const seen = new Set<string>();
  const repeated = new Set<string>();
  for (const u of users) {
    const key = normalize(u.email);
    if (seen.has(key)) repeated.add(key);
    else seen.add(key);
  }
  return [...repeated];
}
```

And it does not have to be about speed. If it is just hard to read, we can clean it up the same way.

```ts
function duplicateEmails(users: User[]) {
  const byEmail = Map.groupBy(
    users, u => normalize(u.email));
  const duplicates = [...byEmail]
    .filter(([, group]) => group.length > 1)
    .map(([email]) => email);
  return duplicates;
}
```

Tests are what keep code flexible, maintainable, and reusable. Not by proving it is right, but by making it something we are still willing to change.

---

## Lesson 04: Writing Clean Tests

### Source
- Post folder: `post_2026-08-17_14-04-24`
- Post date: `2026-08-17 14:04:24`
- Theme folder: `unit-tests`
- Lesson folder: `04-writing-clean-tests`

### Description
Build the world, run the action, check the result. A readable test makes its claim obvious at a glance, so it breaks into three parts: the setup that builds the world it needs, one action, and the check on what came back. Each part should say what it means, not how it is done. Write the setup as facts about the world (`givenToday('2026-01-01')`, `cardExpiring('12/2020')`) rather than construction steps, run the action as a single call, and keep the assertion to the final claim (`expectRejected(result, 'EXPIRED')`) instead of unpacking the result first. Move the construction into named helpers that the whole suite can share.

### Hashtags
None

### Transcript
You can read this entire test and still have no idea what it actually checks.

```js
test('orders endpoint', async () => {
  const db = await connect(testConfig);
  await db.save(new Customer('c1'));
  await db.save(new Order('o1', 'c1', 'open'));
  await db.save(new Order('o2', 'c1', 'shipped'));
  await db.save(new Order('o3', 'c2', 'open'));
  const app =
    createServer({ db, clock: fixedClock() });
  const res = await request(app)
    .get('/orders?state=open')
    .set('Authorization', bearer(signToken('c1')));
  expect(res.status).toBe(200);
  const body = JSON.parse(res.text);
  const ids = body.orders.map((o) => o.id);
  expect(ids).toEqual(['o1']);
});
```

These 3 lines are the claim:

```js
await db.save(new Order('o1', 'c1', 'open'));
  .get('/orders?state=open')
expect(ids).toEqual(['o1']);
```

Everything else is just the boilerplate it took to get there. A readable test breaks down into 3 distinct parts. You build the world it needs, you run the action once, and you check what came back. Each part should describe what it does, not how it does it.

```js
test('returns only the open orders', async () => {
  givenCustomer('c1');
  givenOrder('o1', 'c1', 'open');
  givenOrder('o2', 'c1', 'shipped');
  givenOrder('o3', 'c2', 'open');

  const orders =
    await getOrders('c1', { state: 'open' });

  expectOrderIds(orders, ['o1']);
});
```

Let's look at another test.

```js
test('rejects an expired card', () => {
  const clock =
    new FixedClock('2026-01-01');
  const card =
    new Card('4111111111111111', 12, 2020, 'VISA');
  const validator =
    new CardValidator(clock, defaultRules());
  const result = validator.validate(card);
  const codes = result.errors.map((e) => e.code);
  expect(codes).toContain('EXPIRED');
});
```

Here, we're building the world this test needs (the `clock` and `card` lines). The problem is this shows how that world was assembled rather than what state we actually care about. Instead, we rewrite the setup as clear facts about the world, not mechanical steps to create it:

```js
givenToday('2026-01-01');
const card = cardExpiring('12/2020');
```

Below that setup, the test runs its action (the `validator` construction and `validator.validate(card)`). We move the extra construction out so the focus stays entirely on the core action:

```js
const result = validate(card);
```

Finally, we check the outcome. This line is just unpacking the result (`const codes = result.errors.map((e) => e.code);`), when really this section should only contain the final claim:

```js
expectRejected(result, 'EXPIRED');
```

Now it reads clearly: given today is January 2026 and a card expiring December 2020, validate the card and expect it rejected as expired.

```js
test('rejects an expired card', () => {
  givenToday('2026-01-01');
  const card = cardExpiring('12/2020');

  const result = validate(card);

  expectRejected(result, 'EXPIRED');
});
```

The setup logic we pulled out now serves the whole suite instead of cluttering a single test.

```js
function givenToday(date) {}
function cardExpiring(expiry) {}
function validate(card) {}
function expectRejected(result, code) {}

test('accepts a card that expires this month',
  () => {
  givenToday('2026-01-01');
  const card = cardExpiring('01/2026');

  const result = validate(card);

  expectAccepted(result);
});

test('rejects a card with an unsupported brand',
  () => {
  givenToday('2026-01-01');
  const card = cardWithBrand('DINERS');

  const result = validate(card);

  expectRejected(result, 'UNSUPPORTED_BRAND');
});
```

---

## Lesson 05: One Concept Per Test

### Source
- Post folder: `post_2026-08-20_13-02-30`
- Post date: `2026-08-20 13:02:30`
- Theme folder: `unit-tests`
- Lesson folder: `05-one-concept-per-test`

### Description
One test, one promise. A test named after the function it calls (`test('register', ...)`) tells you almost nothing when it fails, because inside it checks three unrelated behaviors: the initial state of a new member, that the raw password is never exposed, and that a duplicate email is rejected. A test that covers several concepts documents none of them, and the reader has to untangle which assertion guards what. Split it into focused tests named for the behavior they protect (`creates an unverified member`, `never exposes the password`, `rejects an email that is already registered`), so a failing run shows exactly which promise broke and that the others still hold.

### Hashtags
None

### Transcript
When a test is named after the function it calls, a failure tells you almost nothing.

```text
FAIL register.test.ts
  ✖ register
    expect(received).toBe(expected)
    Expected: "member"
    Received: "admin"
```

When you look inside, one test is trying to verify 3 completely different behaviors all at once.

```ts
test('register', () => {
  const user = register('sam@acme.io', 'hunter2');
  expect(user.email).toBe('sam@acme.io');
  expect(user.role).toBe('member');
  expect(user.verified).toBe(false);
  expect(user.password).toBeUndefined();
  expect(() => register('sam@acme.io', 'x')).toThrow('TAKEN');
});
```

The first 3 lines all make one claim together: they verify the initial state of a newly created member (the `email`, `role` and `verified` assertions). Then the 4th line makes a completely different promise, ensuring the raw password is never exposed (`expect(user.password).toBeUndefined();`). And the last line covers a 3rd behavior, making sure duplicate emails are rejected (`.toThrow('TAKEN')`). When one test covers several concepts, it documents none of them, and the reader has to untangle what each line checks. So we split them into 3 focused tests, naming each one for the exact behavior it guards.

```ts
test('creates an unverified member', () => {
  const user = register('sam@acme.io', 'hunter2');
  expect(user.email).toBe('sam@acme.io');
  expect(user.role).toBe('member');
  expect(user.verified).toBe(false);
});

test('never exposes the password', () => {
  const user = register('sam@acme.io', 'hunter2');
  expect(user.password).toBeUndefined();
});

test('rejects an email that is already registered', () => {
  register('sam@acme.io', 'hunter2');
  expect(() => register('sam@acme.io', 'x'))
    .toThrow('TAKEN');
});
```

One tests member creation, another ensures password safety, and the last handles already registered emails. Now when the suite runs, you instantly see which promise broke, and that the other 2 features passed without an issue.

```text
FAIL register.test.ts
  ✖ creates an unverified member
  ✔ never exposes the password
  ✔ rejects an email that is already registered
Tests: 1 failed, 14 passed, 15 total
```

So design your tests around single concepts.

---

## Lesson 06: F.I.R.S.T.

### Source
- Post folder: `post_2026-08-24_13-07-22`
- Post date: `2026-08-24 13:07:22`
- Theme folder: `unit-tests`
- Lesson folder: `06-first`

### Description
Clean tests are Fast, Independent, Repeatable, Self-Validating and Timely. Fast, because slow tests get run less often, so bugs surface late and cleanup stops feeling safe. Independent, because tests that share state cascade one failure into many and hide the real bug. Repeatable, because a test that passes locally but fails in CI on a network call (`ECONNREFUSED api.rates.io`) makes you wonder whether a failure is real. Self-Validating, because a test should end green or red with an assertion like `expect(cart.total).toBe(18.00)`, not a `console.log` someone has to read. Timely, because tests written just before the production code shape it to be testable (a `Checkout` that takes a `FakeGateway`), while tests written after fight code that is coupled to real services and environment variables.

### Hashtags
None

### Transcript
Unit tests should give you instant confidence without getting in your way. And that starts by keeping them fast (the suite: `25 passing 3.8s`). When tests are slow, you stop running them as often, which means you miss bugs early and lose the freedom to clean up your code. They also need to be independent. One test should never set up conditions for the next, because when they share state, a single failure cascades into downstream errors that hide the real bug (one failure, `expected 2, received 1` in "updates item quantity", turns into `2 passing 4 failing`). That reliability has to hold in any environment. Whether you run them in CI or on your laptop without a network, they should pass every time, so you never have to wonder if a failure is a real bug or just an environment issue.

```text
checkout-ci #419 main
  connect ECONNREFUSED api.rates.io:443

local: 2 passing 0.4s
  ✔ rates.test.js  converts the total to EUR
  ✔ cart.test.js   adds an item
```

When they finish, the result must be self-validating with a simple Boolean outcome (`expect(cart.total).toBe(18.00);`). A test should instantly declare itself green or red without forcing you into a manual evaluation of log output.

```js
test('takes ten percent off the subtotal', () => {
  const cart = new Cart([BOOK]);
  cart.applyCode('SAVE10');
  console.log('total:', cart.total);
  // total: 19.80
});
```

Timing matters just as much. You should write tests just before the production code that makes them pass, because writing them after often leads to tightly coupled code that resists being tested.

```js
// written first: the test shapes the code
test('charges the card', async () => {
  const gateway = new FakeGateway();
  const checkout = new Checkout(gateway);
  await checkout.charge(order);
  expect(gateway.charged).toBe(2000);
});

// written after: the test has to work around the code
process.env.STRIPE_KEY = 'sk_test_123';
process.env.STRIPE_URL = 'http://localhost:4242';
const gateway = startFakeStripe(4242);
afterAll(() => gateway.stop());
```

Together, these habits set the standard for writing clean tests that protect your code without ever slowing you down.

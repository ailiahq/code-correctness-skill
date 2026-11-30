# Functions

Use this reference for long or mixed-responsibility functions, argument design, abstraction levels, switches, side effects, command-query separation, duplication, and rewriting code safely.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Short
- 02: Do One Thing
- 03: Level of Abstraction
- 04: Switch Statements
- 05: Function Arguments Part One
- 06: Function Arguments Part Two
- 07: Function Arguments Part Three
- 08: Side Effects
- 09: Command Query Separation
- 10: Prefer Exceptions
- 11: Don't Repeat Yourself
- 12: The Writing Process

---

## Lesson 01: Short

### Source
- Post folder: `post_2025-12-28_11-33-17`
- Post date: `2025-12-28 11:33:17`
- Theme folder: `functions`
- Lesson folder: `01-short`

### Description
Massive functions bury business logic under low-level details; extracting those details makes the code document itself. The first rule of functions is that they should be small, and the second is that they should be smaller than that. The lesson shrinks `processOrder` from inline stock checks, bill arithmetic, a raw Stripe call and a mailer into `validateStockAvailability`, `calculateTotalBill` and `executeStripeCharge`, then does the same to `uploadFile`: low-level steps move behind names like `buildFilePath` and `uploadAllParts`, and each branch of the `if`/`else` becomes a single call (`uploadFileInParts`, `uploadFileAsSinglePart`). Blocks inside `if`, `else` and `while` should be one line long, so the reader sees what the code does without wading through how.

### Hashtags
#cleancode, #code, #programming, #programming

### Transcript
Reading functions shouldn't feel like a mental workout. The problem is, long functions bury your logic under layers of noise. The more a function tries to do, the harder it is to see what's actually happening.

```js
function processOrder(order) {
  const inventory =
    Database.getItems(order.itemIds);
  for (const item of inventory) {
    if (item.stock < order.reqQty)
      throw new Error("Out of stock");
  }
  let subtotal = 0;
  for (const item of order.items)
    subtotal += item.price;
  const discount = (subtotal > 100) ? 20 : 0;
  const tax = (subtotal - discount) * 0.08;
  const finalBill = subtotal - discount + tax;
  try {
    Stripe.charges.create({
      amount: finalBill * 100,
      source: order.paymentToken
    });
  } catch (e) {
    throw new Error("Payment Failed");
  }
  Mailer.send({
    to: order.customerEmail,
    subject: "Order Confirmed",
    body: "Your total: " + finalBill
  });
}
```

That's why the first rule of functions is that they should be small.

```js
function processOrder(order) {
  validateStockAvailability(order);
  const subtotal = calculateSubtotal(order.items);
  const discount = calculateDiscount(subtotal);
  const tax = calculateTax(subtotal, discount);
  const finalBill = subtotal - discount + tax;
  executeStripeCharge(order.token, finalBill);
}
```

The second rule? They should be smaller than that.

```js
function processOrder(order) {
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
}
```

Look at this example.

```js
function uploadFile(file, userId) {
  const filePath =
    "uploads/" + userId + "/" + file.name;
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const totalChunks =
      Math.ceil(file.size / CHUNK_SIZE);
    const uploadId =
      Storage.initMultipartUpload(filePath);
    for (let i = 0; i < totalChunks; i++) {
      const start = i * CHUNK_SIZE;
      const end =
        Math.min(start + CHUNK_SIZE, file.size);
      const chunk = file.buffer.slice(start, end);
      Storage.uploadPart(uploadId, i, chunk);
    }
    Storage.completeMultipartUpload(uploadId);
    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

It uploads a file. If it's too large, it splits into chunks and uploads piece by piece (the `for` loop with `Storage.uploadPart`). Otherwise, it uploads directly (the `else` branch with `Storage.upload`). Let's make it small enough that you don't need me to explain it. First, let's wrap these low-level details behind clear function names (`buildFilePath(file, userId)` for the path, `calculateTotalChunks(file.size)` for the chunk count). Next, see this loop? It's the heaviest part. Let's move it out, and the complexity moves with it (the loop becomes `uploadAllParts(file, uploadId);`).

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const uploadId = Storage.initMultipartUpload(filePath);
    uploadAllParts(file, uploadId);
    Storage.completeMultipartUpload(uploadId);
    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

But that's not all. Blocks inside if, else, while, and so on should be one line long. In this case, through a function call.

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  } else {
    return uploadFileAsSinglePart(file, filePath);
  }
}
```

This achieves two things: your function stays short, and the extracted code gets a name that speaks for itself. Now, your reader understands what the code does without getting bogged down in how it does it. And the function no longer demands effort; it simply tells a story.

---

## Lesson 02: Do One Thing

### Source
- Post folder: `post_2026-01-03_14-39-08`
- Post date: `2026-01-03 14:39:08`
- Theme folder: `functions`
- Lesson folder: `02-do-one-thing`

### Description
A function that does several things has several reasons to change, to break and to be tested; a function that does one thing becomes a building block you can trust. Two tests tell you whether a function does one thing. First, it can't be divided into sections: if you can label chunks such as validation, calculation, saving and notification, each chunk is a separate responsibility. Second, you can't extract another function from it whose name is more than a restatement of the implementation. In the lesson, the multipart steps inside `uploadFile` pass the test and become `uploadFileInParts`; extracting the remaining branch as `uploadBasedOnSize` only restates the code, so the function now does exactly one thing.

### Hashtags
#cleancode, #programming, #code, #developers

### Transcript
A function doing multiple things has multiple reasons to change, multiple reasons to break, multiple types of tests to write, and multiple ways to confuse the next developer who reads it. But a function that does one thing? It has one reason to change, one focused test, one clear purpose. It becomes a building block you can trust. So how do we know if a function is doing one thing? Let me show you two ways to find out. First, a function doing one thing cannot be divided into sections. If you can label chunks of your code with different names, each chunk is a separate responsibility.

```js
function processOrder() {
  validateOrder();
  calculateOrder();
  saveOrder();
  notifyCustomer();
}
```

Second, a function is doing more than one thing if you can extract another function from it with a name that is not merely a restatement of its implementation. Take this function.

```js
async function uploadFile(file, userId) {
  const filePath =
    buildFilePath(file, userId);
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const uploadId =
      await Storage.initMultipartUpload(filePath);
    await uploadAllParts(file, uploadId);
    await Storage.completeMultipartUpload(uploadId);
    return {
      path: filePath,
      method: 'multipart'
    };
  }
  await Storage.upload(filePath, file.buffer);
  return { path: filePath, method: 'single' };
}
```

It decides whether to upload a file in multiple parts or as a single upload based on size. But look here, these lines handle the low-level details of multi-part uploading (`initMultipartUpload`, `uploadAllParts`, `completeMultipartUpload`). That's a separate concept we can extract and name meaningfully.

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  }
  return uploadFileAsSinglePart(file, filePath);
}
```

Now the function reads more clearly. It makes a decision and delegates the details. But can we extract further? If we pull out the remaining logic, What would we call it?

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);
  return uploadBasedOnSize(file, filePath);
}
```

Upload based on size? That's just restating what the code already does. The extraction test fails. This function is now doing exactly one thing.

---

## Lesson 03: Level of Abstraction

### Source
- Post folder: `post_2026-01-07_13-34-00`
- Post date: `2026-01-07 13:34:00`
- Theme folder: `functions`
- Lesson folder: `03-level-of-abstraction`

### Description
Mixing high-level and low-level code in one function is always confusing and hides its intent. Like a company where the CEO sets strategy, managers break goals down and specialists execute, code should read as a top-down narrative that descends one level of abstraction per function. The lesson's `processOrder` micromanages stock queries, bill arithmetic, Stripe's raw API and a warehouse `fetch`; after delegating, it reads `validateStockAvailability`, `calculateTotalBill`, `executeStripeCharge`, `notifyWarehouse`, and the arithmetic lives one level down in `calculateTotalBill`. Read each function as a "TO" paragraph ("To process an order, we validate stock, calculate the bill, charge the customer and notify the warehouse") that describes its scope and points to the next level.

### Hashtags
None

### Transcript
Functions are the first line of organization in any program.

```js
function main() {
  initialize();
  loadAssets();
  updateState();
  renderFrame();
}

function initialize() {
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");
}

function loadAssets() {
  const sprite = new Image();
  sprite.src = "player.png";
}

function updateState() {
  player.x += velocity.x;
  player.y += velocity.y;
}

function renderFrame() {
  ctx.clearRect(0, 0, 800, 600);
  ctx.drawImage(sprite, player.x, player.y);
}
```

And just like any organization, they fail when roles get blurred. A CEO's function isn't packing boxes or choosing email fonts.

```js
function executeAnnualStrategy() {
  packShippingBox(order);
  setEmailFont("Arial");
}
```

They operate at the highest level.

```js
function executeAnnualStrategy() {
  expandToEurope();
  optimizeSupplyChain();
}
```

The manager works one step below, breaking big goals into smaller ones, closer to the details, but still abstracting away the specifics.

```js
function expandToEurope() {
  hireRegionalTeam();
  secureOfficeSpace();
  establishLocalPartnerships();
}
```

And at the ground level, the specialist handles the real execution, each task focused and distinct.

```js
function finalizeCandidate(candidate, documents) {
  const signed = [];
  for (const doc of documents) {
    doc.signedBy = candidate.name;
    doc.signedAt = Date.now();
    signed.push(doc);
  }
  return signed;
}
```

Your code needs that same discipline. It should read like a top-down narrative, descending one layer of abstraction at a time. Take this function that processes an order.

```js
function processOrder(order) {
  const inventory = Database.getItems(order.itemIds);
  for (const item of inventory) {
    if (item.stock < order.reqQty) throw new Error("Out of stock");
  }
  let subtotal = 0;
  for (const item of order.items) subtotal += item.price;
  const discount = (subtotal > 100) ? 20 : 0;
  const tax = (subtotal - discount) * 0.08;
  const finalBill = subtotal - discount + tax;
  try {
    Stripe.charges.create({
      amount: finalBill * 100,
      source: order.paymentToken
    });
  } catch (e) {
    throw new Error("Payment Failed");
  }
  fetch("https://warehouse.api/notify", {
    method: "POST",
    body: JSON.stringify({ orderId: order.id, items: order.items })
  });
}
```

It validates stock, calculates the bill, handles payment, and notifies the warehouse. But this function is a micromanager. Should an order processor really know the raw syntax of Stripe's API (the `try` block around `Stripe.charges.create`)? Let's delegate. What remains is pure intent.

```js
function processOrder(order) {
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
  notifyWarehouse(order);
}
```

The details are still there, just not here. Each one handled at its appropriate depth. And when you need the details, you dive deeper.

```js
function calculateTotalBill(order) {
  const subtotal = sumItems(order.items);
  const discount = applyDiscount(subtotal);
  const tax = calculateTax(subtotal - discount);
  return subtotal - discount + tax;
}
```

Think of every function as a TO paragraph. To process an order, we validate stock, calculate the bill, charge the customer, and notify the warehouse. To calculate the bill, we sum the items, apply discounts, and add tax. Each function describes its scope and points to the next.

```js
// TO process an order:
function processOrder(order) {
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
  notifyWarehouse(order);
}

// TO calculate the bill:
function calculateTotalBill(order) {
  const subtotal = sumItems(order.items);
  const discount = applyDiscount(subtotal);
  const tax = calculateTax(subtotal - discount);
  return subtotal - discount + tax;
}
```

Keep every function at its level, and the whole system stays clear.

---

## Lesson 04: Switch Statements

### Source
- Post folder: `post_2026-01-11_10-21-45`
- Post date: `2026-01-11 10:21:45`
- Theme folder: `functions`
- Lesson folder: `04-switch-statements`

### Description
Keep high-level logic clean by burying the switch. A switch does N things by nature, and a switch on a type code tends to be copied into every function that cares about the type (pay, benefits, schedule, reports), so adding a new type means finding and editing every copy. Replace it with polymorphism: an `Employee` interface that each type implements, and an `EmployeeFactory` that holds the only switch and does nothing but create the right object. After creation the switches disappear: `employee.calculatePay()` dispatches to `FullTimeEmployee`, `PartTimeEmployee` or `Contractor`, and a function like `processPayroll(e)` makes one call with one responsibility.

### Hashtags
#cleancode, #programmer, #code, #developers

### Transcript
By their very nature, switch statements do N things. That's a problem because clean functions should do one thing.

```ts
function calculatePay(employee) {
  switch (employee.type) {
    case 'fullTime':
      return employee.salary / 12;
    case 'partTime':
      return employee.hours * employee.rate;
    case 'contractor':
      return employee.hours
        * employee.contractRate;
  }
}
```

Here, we're switching on employee type to calculate pay. But we also have to switch on type for benefits, for scheduling, for reporting, and so on.

```ts
function generateReport(employee) {
  switch (employee.type) {
    case 'fullTime': ...
    case 'partTime': ...
    case 'contractor': ...
  }
}
```

The same switch copied everywhere. Now imagine adding a new employee type. You'd have to hunt through every function, find every switch, and add a new case to each one.

```ts
function generateReport(employee) {
  switch (employee.type) {
    case 'fullTime': ...
    case 'partTime': ...
    case 'contractor': ...
    case 'intern': ...
  }
}

function getBenefits(employee) {
  switch (employee.type) {
    case 'fullTime': ...
    case 'partTime': ...
    case 'contractor': ...
    case 'intern': ...
  }
}

function calculatePay(employee) {
  switch (employee.type) {
    case 'fullTime': ...
    case 'partTime': ...
    case 'contractor': ...
    case 'intern': ...
  }
}
```

The solution is to use polymorphism. You create an interface that each employee type implements.

```ts
interface Employee {
  generateReport(): Report;
  getBenefits(): Benefits;
  calculatePay(): number;
}
```

The switch gets buried in a factory. It creates the object, nothing more.

```ts
class EmployeeFactory {
  // The switch lives here—and ONLY here
  create(type: string, data): Employee {
    switch (type) {
      case 'fullTime':
        return new FullTimeEmployee(data);
      case 'partTime':
        return new PartTimeEmployee(data);
      case 'contractor':
        return new Contractor(data);
    }
  }
}
```

After creation, switches disappear. You call the function and polymorphism handles the dispatch.

```ts
const contractor =
  factory.create('contractor', data);

// No switch needed anymore
contractor.calculatePay();
contractor.getBenefits();
contractor.getSchedule();
```

The Fulltime class runs its logic, the Contractor class runs its own. Each object already knows what to do.

```ts
class PartTimeEmployee
  implements Employee {
  calculatePay() {
    return this.hours * this.rate;
  }
  getBenefits() {
    return this.partTimeBenefits;
  }
  schedule() {
    return this.partTimeSchedule;
  }
}
```

This keeps your functions clean. One call, one responsibility. The way functions should be.

```ts
function processPayroll(e: Employee) {
  const pay = e.calculatePay();
  deposit(pay);
}
```

---

## Lesson 05: Function Arguments Part One

### Source
- Post folder: `post_2026-01-18_07-03-23`
- Post date: `2026-01-18 07:03:23`
- Theme folder: `functions`
- Lesson folder: `05-function-arguments-part-one`

### Description
Keep the argument count low, because every argument carries mental weight. Zero arguments (`saveUser()`, `resetForm()`) is the ideal: nothing to remember and nothing to get wrong. With two, order starts to matter and test cases multiply to cover combinations (a `moveTo(x, y)` test grid); with five, as in `saveUser(name, email, age, city, isPremium)`, tests explode and every caller has to remember the whole list. When arguments pile up they want to become an object: group the related ones, name the grouping and pass the idea, `saveUser(user)`. Zero is ideal, one is clear, two is acceptable, and three is the signal to wrap them up.

### Hashtags
#programming, #coding, #code, #cleancode

### Transcript
Look at this. Zero arguments.

```js
saveUser()
```

There's nothing to remember, nothing to mess up. This right here is the ideal function call.

```js
resetForm()
fetchData()
saveUser()
```

Add two arguments and things change.

```js
saveUser(name, email)
```

Order starts to matter and your test cases multiply to cover the combinations (on screen: a grid of `moveTo(x, y)` tests for every combination of x and y in -1, 0 and 1). At five arguments, you've entered chaos.

```js
saveUser(
  name,
  email,
  age,
  city,
  isPremium
)
```

Test cases explode with every addition and each parameter is one more thing developers need to remember when they use your function. Why does this matter? Because arguments carry mental weight. More arguments lead to more confusion, more bugs, and more trips back to the documentation. Here's how to fix it. When arguments pile up, they're actually telling you something. They want to become an object.

```js
saveUser({
  name,
  email,
  age,
  city,
  isPremium
})
```

Group the related ones together, give that grouping a name, and pass the idea instead of the pieces.

```js
saveUser(user)
```

So remember, zero arguments is ideal. 1 is clear, 2 is acceptable, but 3? That's your signal to wrap them up.

---

## Lesson 06: Function Arguments Part Two

### Source
- Post folder: `post_2026-01-21_09-58-55`
- Post date: `2026-01-21 09:58:55`
- Theme folder: `functions`
- Lesson folder: `06-function-arguments-part-two`

### Description
A single argument should ask a question, transform something, or handle an event. A boolean is fine when it is data (`setVisible(true)`), but when it picks the code path, as in `createUser(true)` branching to `setupAdminAccount` or `setupMemberAccount`, it is a flag: the call says nothing and the function does two jobs. Output arguments such as `findMax(numbers, result)` break the same expectation by writing into an input instead of returning, while readers expect data to flow in through arguments and out through the return value. Clean single-argument functions look like `fileExists(path)` (a question), `formatCurrency(amount)` (a transformation) and `userLoggedIn(user)` (an event).

### Hashtags
#programming, #coding, #code, #cleancode

### Transcript
Let's interrogate this function.

```js
createUser(true)
```

What does this boolean mean? True for what? False for what?

```js
createUser(false)
```

Looking at this call gives us nothing. We have to dig through the implementation to understand what's happening.

```js
function createUser(isAdmin) {
  if (isAdmin) {
    setupAdminAccount()
  } else {
    setupMemberAccount()
  }
}
```

Now, booleans aren't always the enemy. Passing true to setVisible, that's data.

```js
setVisible(true)
```

The true is the actual value you need. But when it controls which code path runs, that's a flag (the `if (isAdmin)` in `createUser`). And flags are a problem because they force one function to do two completely different jobs. But booleans aren't our only suspect. Output arguments break expectations too.

```js
findMax(numbers, result)
```

Output arguments modify their inputs instead of returning results.

```js
function findMax(numbers, result) {
  result["sum"] = Math.max(numbers)
}
```

But we expect data to flow in through arguments and out through return values.

```js
function findMax(numbers) {
  return Math.max(numbers)
}
```

So what does a clean argument look like? Single arguments serve 3 clear purposes. A function might be asking a question. You pass something in and it gives you an answer back.

```js
function fileExists(path) {
  return fs.existsSync(path)
}
```

Or a function might be transforming something. You pass in an input and it returns something new.

```js
function formatCurrency(amount) {
  return `$${amount.toFixed(2)}`
}
```

Or a function might be handling an event. Something just happened in your system and the function needs to react to it.

```js
function userLoggedIn(user) {
  updateLastSeen(user)
}
```

When your arguments follow these patterns, your code has nothing to hide.

---

## Lesson 07: Function Arguments Part Three

### Source
- Post folder: `post_2026-01-26_12-00-58`
- Post date: `2026-01-26 12:00:58`
- Theme folder: `functions`
- Lesson folder: `07-function-arguments-part-three`

### Description
Not every pair of arguments belongs together, triads are hard, and naming can help with both. A pair like `moveTo(x, y)` is two halves of one idea; `sendEmail(message, smtp)` forces two unrelated concepts into one call, so callers have to check the order every time. Make one of them the owner instead: `smtp.sendEmail(message)`. Three arguments are worse: in `assertEquals("should be active", "active", "pending")` nobody can tell which is the expected value without knowing the signature is `(message, expected, actual)`. Avoid triads, or keep them to a natural order readers already expect, like `setRGB(red, green, blue)`. Names also carry meaning: `parseJson(data)` reads as a sentence where `parse(data)` doesn't, and `setMarginTRBL` encodes the argument order into the name.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Two arguments aren't always a problem. Some pairs, like coordinates, act as two halves of one idea. They just belong together.

```js
moveTo(x, y)
```

But usually, pairs aren't created equal.

```js
sendEmail(message, smtp)
```

Here, we have two unrelated concepts forced into the same call. Which one is first?

```js
sendEmail(smtp, message)
```

You have to check every time. The fix? Don't pass them as peers. Make one of them the owner.

```js
smtp.sendEmail(message)
```

Now the relationship is clear. Now things get much messier with three.

```js
assertEquals(
  "should be active",
  "active",
  "pending"
)
```

Which one is the owner? The expected value. They all look valid. Now look at the parameters.

```js
assertEquals(
  message,
  expected,
  actual
)
```

The message comes first? This specific trap catches developers off guard constantly. Triads demand extra caution. Avoid them where you can. But when you can't, ensure the arguments have a rigid, natural ordering that readers already expect.

```js
setRGB(
  red,
  green,
  blue
)
```

But sometimes clarity isn't about the count. It's about the name. What does this function pass?

```js
parse(data)
```

You can't tell from the call. Add the noun and now it reads like a sentence.

```js
parseJson(data)
```

The function is the action. The argument is the thing it acts on. You can even use the name to solve ordering problems (`setMarginTRBL(...)`). Top, right, bottom, left. Encode the order into the name and it becomes its own documentation. Your argument should guide readers. Not confuse them. Make them clear, make them obvious, make them readable.

---

## Lesson 08: Side Effects

### Source
- Post folder: `post_2026-01-30_12-33-58`
- Post date: `2026-01-30 12:33:58`
- Theme folder: `functions`
- Lesson folder: `08-side-effects`

### Description
A side effect is a function changing state outside its own scope or touching the outside world without its name saying so. `checkPassword` promises only to check, yet it calls `Session.initialize()`; a user confirming their current password mid-session (to change it) gets their session reset, cart emptied and preferences lost. Setting a field such as `this.userState = 'authenticated'` is the same hidden change, only subtler. Renaming to `checkPasswordAndInitializeSession` makes the name honest but ugly, and it still does two things. The better fix is to move the side effect out: `checkPassword` just returns the comparison, and the caller decides `if (checkPassword(password)) initializeSession();`.

### Hashtags
#cleancode, #programming, #code

### Transcript
On the surface, this makes complete sense.

```js
function checkPassword(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

If the password matches, starting the session feels like the obvious thing to do (`Session.initialize();`). But the function's name tells a different story. It promises to check, nothing more. And when code does more than its name promises, that's when bugs find their way in. What if your user is mid-session with items in their cart, and they decide to change their password (on screen: a cart, then a "Confirm Password" dialog asking for the current password)? You confirm the current password by calling this function. It works. But it also re-initializes the session. Suddenly their cart is empty, their preferences reset ("Your cart is empty"). You just wanted to check something. Instead, you changed everything. Side effects can be even more subtle. Here, the function sets a property on the class.

```js
function checkPassword(password) {
  if (password === this.storedPassword) {
    this.userState = 'authenticated';
    return true;
  }
  return false;
}
```

That's still a hidden change. So how do we fix this? One option is to rename it.

```js
function checkPasswordAndInitializeSession(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

Now the name is honest. But it's also ugly, and it still does two things. The better approach? Move the side effect out.

```js
function checkPassword(password) {
  return password === storedPassword;
}
```

Let the function do one thing— check the password. Then handle the session separately.

```js
if (checkPassword(password)) {
  initializeSession();
}
```

Clear name, clear responsibility. Side effects make functions lie. And lies become bugs. Keep it honest.

---

## Lesson 09: Command Query Separation

### Source
- Post folder: `post_2026-02-02_11-59-52`
- Post date: `2026-02-02 11:59:52`
- Theme folder: `functions`
- Lesson folder: `09-command-query-separation`

### Description
A function should either do something or answer something, never both. `if (set("role", "admin"))` can't be read without opening `set`: is it checking that the update worked, or that the attribute already existed? Renaming it to `setAndCheckIfExists` exposes the real problem, a command and a query in one function, and it can't be used safely, because calling it just to check whether a user is admin silently sets the role. Split it into a query, `attributeExists(attribute)`, and a command, `setAttribute(attribute, value)`; the caller then reads like a conversation: `if (!attributeExists("role")) setAttribute("role", "admin");`. Commands change state, queries return answers.

### Hashtags
#cleancode, #code, #programming, #developers

### Transcript
Look at this condition.

```js
if (set("role", "admin")) {
  log("existed before?");
}
```

We know it sets the attribute value, but what is it actually checking? Is it checking if the update was successful? Or if the attribute already existed? You can't really tell without digging into the implementation. And that's a problem.

```js
function set(attribute, value) {
  const existed =
    data[attribute] !== undefined;
  data[attribute] = value;
  return existed;
}
```

You might try renaming the function to fix it, but suddenly the name reveals the real issue.

```js
function setAndCheckIfExists(attribute, value) {
  const existed =
    data[attribute] !== undefined;
  data[attribute] = value;
  return existed;
}
```

This function is doing two jobs. It's commanding an action, setting the attribute. And it's querying the status, checking if it existed. That's a mess. A major code smell. Because it mixes specific actions with questions, you can't safely use it. Calling it just to check something accidentally changes your data.

```js
const isAdmin =
  setAndCheckIfExists("role", "admin");

// console
// > data.role: undefined
// > checking if admin...
// > isAdmin: false
// > data.role: "admin"
```

The fix? Split them up.

```js
function attributeExists(attribute) {
  return data[attribute] !== undefined;
}

function setAttribute(attribute, value) {
  data[attribute] = value;
}
```

AttributeExists answers the question. SetAttribute performs the action. Now read the code, it flows like a conversation.

```js
if (!attributeExists("role")) {
  setAttribute("role", "admin");
}
```

Does it exist? No? Then set it. Commands change state. Queries return answers. Keep them separate.

---

## Lesson 10: Prefer Exceptions

### Source
- Post folder: `post_2026-02-05_14-03-42`
- Post date: `2026-02-05 14:03:42`
- Theme folder: `functions`
- Lesson folder: `10-prefer-exceptions`

### Description
Prefer exceptions to returning error codes. Error codes start as one check per operation and grow into nested `if`/`else` pyramids as steps are added (account, profile, welcome email). They also push work onto every caller, who must check the result immediately or lose the error, so each call site grows its own chain of `else if (result == ErrorCode...)`. And the codes live in a shared enum that every file imports, so changing it ripples through the codebase. With `try`/`catch`, `registerUser` reads as a flat list of steps; then separate normal processing from error processing by extracting the body into `performRegistration` and keeping only the `try`/`catch` in `registerUser`.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
This is how error codes start. One operation, one check.

```js
if (createAccount(userData) == ErrorCode.OK) {
```

But let me show you where this leads. Add a profile, then an email, and suddenly you're buried in nested checks.

```js
if (createAccount(userData) == ErrorCode.OK) {
  if (createProfile(userData) == ErrorCode.OK) {
    if (sendWelcomeEmail(userData.email) == ErrorCode.OK) {
      return ErrorCode.OK;
    } else {
      return ErrorCode.EMAIL_FAILED;
    }
  } else {
    return ErrorCode.PROFILE_FAILED;
  }
} else {
  return ErrorCode.ACCOUNT_FAILED;
}
```

That's problem one. But the caller of this function has their own challenge now. When a function returns an error code, the caller can't ignore it. They have to handle it right there, or the error disappears silently. So you end up with another chain of checks at every call site.

```js
const result = registerUser(userData);
if (result == ErrorCode.OK) {
  redirectToDashboard();
} else if (result == ErrorCode.EMAIL_FAILED) {
  showError("Welcome email failed");
} else if (result == ErrorCode.PROFILE_FAILED) {
  showError("Profile setup failed");
} else if (result == ErrorCode.ACCOUNT_FAILED) {
  showError("Could not create account");
}
```

And those error codes? They usually live in an enum that every file imports.

```js
const ErrorCode = {
  OK: 0,
  EMAIL_FAILED: 1,
  PROFILE_FAILED: 2,
  ACCOUNT_FAILED: 3,
};

import { ErrorCode } from './errors.js';
import { ErrorCode } from './errors.js';
import { ErrorCode } from '../errors.js';
```

Change it once, and you break half your codebase (every importing file is marked with ❌). So what's the alternative? Use try/catch instead.

```js
function registerUser(userData) {
  try {
    createAccount(userData);
    createProfile(userData);
    sendWelcomeEmail(userData.email);
    redirectToDashboard();
  } catch (error) {
    showError(error.message);
  }
}
```

Your code now reads like a list of steps. No more nesting. No more forcing the caller to handle errors immediately. And no shared enum tying your codebase together. But we're not done yet. Try/catch blocks confuse the structure. Normal processing and error processing are sitting side by side. It's better to extract each into its own function.

```js
function registerUser(userData) {
  try {
    performRegistration(userData);
  } catch (error) {
    showError(error.message);
  }
}

function performRegistration(userData) {
  createAccount(userData);
  createProfile(userData);
  sendWelcomeEmail(userData.email);
  redirectToDashboard();
}
```

Now we have clean separation between logic and error handling. That's the principle: prefer exceptions to returning error codes. Your code stays flat, focused, and free of clutter.

---

## Lesson 11: Don't Repeat Yourself

### Source
- Post folder: `post_2026-02-08_12-32-57`
- Post date: `2026-02-08 12:32:57`
- Theme folder: `functions`
- Lesson folder: `11-dont-repeat-yourself`

### Description
Every piece of knowledge must have a single, unambiguous, authoritative representation within a system. Duplication may be the root of all evil in software, and much of the field's progress (normalized databases, inheritance, reusable components, the subroutine itself) fights it. Copy-pasted API functions like `getUsers` and `getPosts` look fine until you need a timeout on twenty of them: the change is tedious, and missing one leaves a silent bug. Extract the shared knowledge into one function, `fetchData(endpoint, timeout = 5000)`, so each caller passes only its endpoint and the timeout changes in one place.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Duplication may be the root of all evil in software. Think about it. We normalize databases to eliminate redundant data (on screen: customer details moved out of the orders table into a customers table). We use inheritance to concentrate shared logic in base classes.

```js
class Animal {
  eat() { }
  poop() { }
}

class Dog extends Animal {
  bark() { }
}

class Cat extends Animal {
  meow() { }
}
```

We build components so we can reuse them everywhere (`ProfileTile(name: "Alice", title: "Engineer")`, `ProfileTile(name: "Bob", title: "Designer")`). Every innovation since the subroutine has fought the same battle. Write once, not twice. Let me show you why. Check out these two API functions.

```js
async function getUsers() {
  const res = await fetch('/api/users');
  if (!res.ok) throw new Error();
  return res.json();
}

async function getPosts() {
  const res = await fetch('/api/posts');
  if (!res.ok) throw new Error();
  return res.json();
}
```

They look solid, right? Now imagine adding a timeout to 20 of them.

```js
async function getUsers() {
  const res = await fetch('/api/users', {
    timeout: 5000
  });
  if (!res.ok) throw new Error();
  return res.json();
}

async function getPosts() {
  const res = await fetch('/api/posts');
  if (!res.ok) throw new Error();
  return res.json();
}

async function getComments() {
  const res = await fetch('/api/comments', {
    timeout: 5000
  });
  if (!res.ok) throw new Error();
  return res.json();
}

// ...getProducts, getOrders, and so on
```

Updating them all is hectic, but even worse? If you miss just one, you're left with a silent bug waiting to crash your app (here `getPosts` never got the timeout). Here's the solution: instead of repeating yourself, extract it. One function handles fetching, error checking, and yes, the timeout. Now getUsers and getPosts just call it with their endpoint.

```js
async function fetchData(endpoint, timeout = 5000) {
  const res = await fetch(endpoint, { timeout });
  if (!res.ok) throw new Error('Failed');
  return res.json();
}

// Usage
async function getUsers() {
  return fetchData('/api/users');
}

async function getPosts() {
  return fetchData('/api/posts');
}
```

Need to change the timeout? One place, done.

```js
async function fetchData(endpoint, timeout = 10000) {
```

This is the DRY principle: Don't Repeat Yourself. Or more precisely, every piece of knowledge must have a single, unambiguous, authoritative representation within a system. One truth, one place.

---

## Lesson 12: The Writing Process

### Source
- Post folder: `post_2026-02-09_13-01-05`
- Post date: `2026-02-09 13:01:05`
- Theme folder: `functions`
- Lesson folder: `12-the-writing-process`

### Description
It's fine for a first draft to be messy, as long as you don't leave it that way. Nobody writes functions that are small, do one thing and stay at one level of abstraction on the first try; writing code is like writing an essay, where you get the thoughts down first. Nested loops, meaningless names, long argument lists and duplication are acceptable in a draft as long as tests cover it, because tests make refactoring safe: split functions, find better names and remove duplication, as when `updateA` and `updateC` with five arguments each become `updateAudiobook(audiobook)` and `updateCourse(course)` over a shared `updateContent(path, content)`. Clean code isn't written, it's rewritten.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Functions should be small. They should do one thing. They should operate at one level of abstraction. We've discussed these rules. But to be honest, nobody writes clean code on the first try. Writing code is like writing an essay. We get our thoughts down first, messy and disorganized. Nested loops, names that mean nothing, long argument lists, and duplicated code everywhere.

```js
function updateA(id, title, description, author, duration) { ... }
function updateC(id, title, description, instructor, duration) { ... }
```

And that's completely fine. As long as we have tests covering All of it, we can refactor with confidence. We split functions, find better names, eliminate duplication.

```js
function updateAudiobook(audiobook) {
  return updateContent('/audiobooks', audiobook);
}

function updateCourse(course) {
  return updateContent('/courses', course);
}

function updateContent(path, content) { ... }
```

Iteration by iteration, the code starts following every rule. So clean code isn't written, it's rewritten.

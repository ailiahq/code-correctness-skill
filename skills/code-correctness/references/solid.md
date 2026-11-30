# SOLID

Use this reference for the SOLID principles: one actor and one reason to change per class, extending behavior without modifying working code (and choosing which changes to close against), subclasses that keep their parent's promises, client-shaped interfaces, and depending on abstractions at volatile boundaries.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Single Responsibility Principle
- 02: A Reason to Change
- 03: Why SRP Matters
- 04: Open-Closed Principle
- 05: Strategic Closure
- 06: Liskov Substitution Principle
- 07: Interface Segregation Principle
- 08: Dependency Inversion Principle

---

## Lesson 01: Single Responsibility Principle

### Source
- Post folder: `post_2026-10-03_11-58-18`
- Post date: `2026-10-03 11:58:18`
- Theme folder: `solid`
- Lesson folder: `01-single-responsibility-principle`

### Description
A class should have one job and only one reason to change. A job is the one thing the class is in charge of, and every method should serve it; methods that serve another purpose add a second job, which usually shows in the method list as distinct groups. `VideoPlayer` with `play`, `pause` and `seek` gains `loadComments` and `loadSuggestions`; split those into `Comments` and `Suggestions`, and each new requirement (such as `sortComments`) lands in exactly one class. `Invoice` computes what the customer owes and also builds and sends the email, so tax rule changes and an overdue reminder both edit it; splitting out `InvoiceMailer` means a change to one can't break the other. Ask what would make you change a class: more than one answer means more than one class (`User` becomes `UserValidator`, `UserRepository`, `UserMailer`).

### Hashtags
None

### Transcript
The Single Responsibility Principle says every class should have one job and only one. A job is the one thing the class is in charge of, and every method in it should serve it.

```ts
class VideoPlayer {
  play()
  pause()
  seek()
}
```

The moment you add methods that serve a different purpose, the class takes on a second job. You can usually see it right in the method list, where the methods fall into distinct groups, each doing its own kind of work.

```ts
class VideoPlayer {
  play()
  pause()
  seek()
  loadComments()
  loadSuggestions()
}
```

Because the principle allows only one job per class, we have to split those groups into classes of their own.

```ts
class VideoPlayer {
  play()
  pause()
  seek()
}

class Comments {
  loadComments()
}

class Suggestions {
  loadSuggestions()
}
```

Now every new requirement belongs to a single job, so it lands in just one class (`sortComments()` goes into `Comments`). Take this invoice class. It calculates what the customer owes, builds the email, and sends it.

```ts
class Invoice {
  subtotal()
  tax()
  total()
  emailBody()
  send()
}
```

A change to tax rules forces an update to pricing, and an overdue reminder forces a change to email delivery (a new `sendReminder()`), all in the exact same class. It is changing for two very different reasons, and that breaks the principle. When each job gets its own class, a change to one can no longer break the other.

```ts
class Invoice {
  subtotal()
  tax()
  total()
}

class InvoiceMailer {
  emailBody()
  send()
  sendReminder()
  sendReceipt()
}
```

Whenever you write a class, ask what would make you change it.

```ts
class User {
  validate()
  save()
  sendWelcomeEmail()
}
```

More than one answer means more than one class.

```ts
class UserValidator {
  validate()
}

class UserRepository {
  save()
}

class UserMailer {
  sendWelcomeEmail()
}
```

But what exactly counts as a reason to change? That's where most people get this principle wrong.

---

## Lesson 02: A Reason to Change

### Source
- Post folder: `post_2026-10-07_12-00-11`
- Post date: `2026-10-07 12:00:11`
- Theme folder: `solid`
- Lesson folder: `02-a-reason-to-change`

### Description
A reason to change is an actor: a group of people who can demand a change. One actor, one class. Looking for reasons in the code doesn't work: every function and every line is a reason, and you'd never stop splitting; "related functionality" justifies both splitting `ProductPage` by layer (`ProductData`, `ProductView`) and by feature (`ProductDetails`, `ProductReviews`), so it can't choose between them. Look beyond the code instead. `SignupRules` looks like one validation concern, but security owns `passwordStrong` and `captchaPassed` while legal owns `minimumAgeMet` and `termsAccepted`, so it splits into `SignupSecurity` and `SignupConsent`. The same test says when not to split: a consent banner and user data requests look like separate features, but legal demands every change to both, so they stay one `DataPrivacy` class.

### Hashtags
None

### Transcript
The Single Responsibility Principle might not be what you think. The usual version says a class should have only one reason to change.

```ts
class ProductPage {
  loadProduct()
  loadReviews()
  renderProduct()
  renderReviews()
}
```

The problem is, it's not clear what that reason is. If you look for reasons in the code, every function is one, and so is every line. By that logic, you'd never stop splitting (on screen: `LoadProduct`, `LoadReviews`, `RenderProduct`, `RenderReviews`, `RenderStats`, one class per function). You could say the reason is related functionality. If that's the case, splitting by layer puts all the loading together, so when the API changes, only one class has to update.

```ts
class ProductData {
  loadProduct()
  loadReviews()
}

class ProductView {
  renderProduct()
  renderReviews()
}
```

Splitting by feature instead keeps product and reviews apart, so a change to reviews never touches the product.

```ts
class ProductDetails {
  loadProduct()
  renderProduct()
}

class ProductReviews {
  loadReviews()
  renderReviews()
}
```

Both splits make sense, but to choose between them, you have to look beyond the code. A reason to change is a group of people who can demand that change. That group is called an actor. Take this signup class. It handles all the validation for creating an account, so it looks like one reason to change.

```ts
class SignupRules {
  passwordStrong()
  captchaPassed()
  minimumAgeMet()
  termsAccepted()
}
```

If you identify the actors who can demand a change, security might request an extra password rule or update the bot check, while legal can change the minimum age or the terms. Finding the actors reveals the real reason to change, giving each class a clear responsibility and an obvious reason to separate.

```ts
class SignupSecurity {   // actor: Security
  passwordStrong()
  captchaPassed()
}

class SignupConsent {    // actor: Legal
  minimumAgeMet()
  termsAccepted()
}
```

But the exact same test can also tell you when not to split. This privacy class handles the consent banner and user data requests, so splitting by functionality looks right.

```ts
class ConsentBanner {
  consentText()
  consentCategories()
}

class DataRequests {
  exportUserData()
  deleteUserData()
}
```

Once you ask who can demand a change, every one of these comes from legal. That's one actor, one reason to change.

```ts
class DataPrivacy {      // actor: Legal
  consentText()
  consentCategories()
  exportUserData()
  deleteUserData()
}
```

So you can't count reasons by looking at what a class does. Ask instead who can demand a change to it. If it's one group, it stays one class.

---

## Lesson 03: Why SRP Matters

### Source
- Post folder: `post_2026-10-11_12-00-03`
- Post date: `2026-10-11 12:00:03`
- Theme folder: `solid`
- Lesson folder: `03-why-srp-matters`

### Description
A class with one reason to change can be changed, tested and reused without dragging the rest of the code along. It avoids side effects: a `Products` class serving both the store and the admin panel can't take marketing's "hide out-of-stock items" filter without hiding them from the staff who need to restock, so it splits into `Catalog` and `Inventory`. It makes testing easier: a `Cart` that both totals and persists itself needs a database connected and cleared just to test arithmetic, and fails for reasons unrelated to the total; separated, the test is `new Cart()`, `add`, and one assertion. And it enables reuse: when address validation lives inside `Checkout`, `AccountSettings` must depend on all of checkout; an `AddressValidator` can be used anywhere.

### Hashtags
None

### Transcript
Why does it matter that a class should have only one reason to change? Because it saves us a lot of trouble. First, it helps us avoid side effects. Take this class that lists products.

```ts
class Products {
  getProducts()
}
```

Customers use it in the store to see what they can buy, and staff use it in the admin panel to manage the inventory. It serves both groups, but each group can ask for different things. Say marketing wants out-of-stock items hidden from the store. If we add that filter to the class, those items disappear for staff as well, and staff are exactly the ones who need to know what to restock.

```ts
class Products {
  hideOutOfStock = true
  getProducts()
}
```

With the principle applied, each side gets its own class, so a change one group asks for never gets in the way of the other.

```ts
class Catalog {
  hideOutOfStock = true
  getProducts()
}

class Inventory {
  getProducts()
}
```

Next, it makes testing easier. This Cart class calculates the total, and it also saves and loads itself from the database. To test that arithmetic, we first have to set up the full environment, and if anything in that setup breaks, the test fails even though the total is correct.

```ts
class Cart {
  constructor(db)
  total()
  save()
  load()
}

test('calculates total', () => {
  const db = new Database()
  db.connect(TEST_DB_URL)
  db.clear()
  const cart = new Cart(db)
  cart.add(item)
  expect(cart.total()).toBe(42)
})
```

Separate the two responsibilities, and the test needs no extra setup. It checks the total and only fails when the total is wrong.

```ts
class Cart {
  total()
}

test('calculates total', () => {
  const cart = new Cart()
  cart.add(item)
  expect(cart.total()).toBe(42)
})
```

Finally, it helps us reuse code. This Checkout class validates the address and handles the order (`validateAddress()`, `placeOrder()`). AccountSettings also needs to check an address (`validateAddress()`, `saveAddress()`). But that code only lives in Checkout, so AccountSettings has to depend on the whole class (`checkout = new Checkout()`). Give each responsibility its own class, and any part of the app can reuse it on its own.

```ts
class AddressValidator {
  validate()
}

// in Checkout and AccountSettings alike:
validator = new AddressValidator()
```

All three come down to the same benefit: code with one reason to change can be changed, tested, and reused without dragging anything else along.

---

## Lesson 04: Open-Closed Principle

### Source
- Post folder: `post_2026-10-15_12-00-03`
- Post date: `2026-10-15 12:00:03`
- Theme folder: `solid`
- Lesson folder: `04-open-closed-principle`

### Description
Software should be open for extension but closed for modification: new behavior arrives as new code, and code that already works stays untouched. In a drawing tool where shapes are plain data and `drawAll` checks each shape's type, adding a `Triangle` means another `else if` there and in every other function that works with shapes (move, resize, rotate, delete), and each edit to working code risks a bug. As long as those functions know every type, every new type changes them. Move that knowledge into the shapes: a common `Shape` interface where each shape draws, moves, rotates and deletes itself, so `drawAll` just calls `shape.draw()`. A new shape is then a new class plus one entry in the toolbox list, and nothing else changes.

### Hashtags
None

### Transcript
The Open-Closed Principle says software should be open for extension, but closed for modification. Which means new behavior arrives as new code, and the code that already works stays untouched. Say we're building a tool that draws shapes on a canvas. We define our shapes to hold their data, and one function draws them all, checking each shape's type to decide how to draw it.

```ts
drawAll(shapes) {
  for (shape in shapes) {
    if (shape is Circle)
      drawCircle(shape)
    else if (shape is Square)
      drawSquare(shape)
  }
}
```

Now, to add a new shape, we create it and add one more check to that function.

```ts
    else if (shape is Triangle)
      drawTriangle(shape)
```

That looks like a small change, but the same check sits in every function that works with shapes, like moving, resizing, rotating, and deleting them. So each of those needs one more check too.

```ts
moveShape(shape, dx, dy) {
  if (shape is Circle)
    moveCircle(shape, dx, dy)
  else if (shape is Square)
    moveSquare(shape, dx, dy)
  else if (shape is Triangle)
    moveTriangle(shape, dx, dy)
}

resizeShape(shape, scale) {
  if (shape is Circle)
    resizeCircle(shape, scale)
  else if (shape is Square)
    resizeSquare(shape, scale)
  else if (shape is Triangle)
    resizeTriangle(shape, scale)
}

// ...and the same in rotateShape and deleteShape
```

And every edit to code that already worked is a chance to introduce a bug. The trouble is, as long as these functions know about every type of shape, each new type will mean changing them (a `Hexagon` adds yet another `else if` to every one). To stop that, we move this knowledge into the shapes by giving them all the same interface and letting each one draw itself.

```ts
interface Shape {
  draw()
}

class Circle implements Shape {
  draw() { ... }
}

class Square implements Shape {
  draw() { ... }
}
```

The function that draws them all now just tells each shape to draw, and has no idea about what shapes exist.

```ts
drawAll(shapes) {
  for (shape in shapes) {
    shape.draw()
  }
}
```

The other actions get the same treatment, so the checks disappear from every function that works with shapes.

```ts
rotateShape(shape, angle) {
  shape.rotate(angle)
}

deleteShape(shape) {
  shape.delete()
}
```

Now to add a new shape, we just create it, and none of those functions have to change. The only existing line we still edit is the tool's list of shapes.

```ts
toolbox = [
  Circle(),
  Square(),
  Triangle(),
  Hexagon(),
]

class Triangle implements Shape { ... }
class Hexagon implements Shape { ... }
```

So each new shape extends the tool without modifying anything that already works. And that's exactly what open for extension, closed for modification means.

---

## Lesson 05: Strategic Closure

### Source
- Post folder: `post_2026-10-19_12-00-05`
- Post date: `2026-10-19 12:00:05`
- Theme folder: `solid`
- Lesson folder: `05-strategic-closure`

### Description
No code is closed against every change; strategic closure means choosing which changes to protect against, based on the ones that actually come up. The shape design from the Open-Closed lesson is closed to new shapes, but "draw circles before squares" forces an edit to the `drawAll` loop. That's fine: guarding against every possible change is overengineering that fills the design with unused abstractions. When a change arrives that doesn't fit, change the design once so the next change like it won't touch existing code. Letting each shape declare `drawsBefore` keeps the loop closed but makes every new shape edit the others' orderings, so that abstraction doesn't actually close anything. Keeping the order in one list outside the shapes (`drawOrder = [Circle, Square]`) and sorting by it does: a new shape is one class and one list entry.

### Hashtags
None

### Transcript
We lied when we called this code closed.

```ts
interface Shape {
  draw()
}

class Circle implements Shape { draw() { ... } }
class Square implements Shape { draw() { ... } }

drawAll(shapes) {
  for (shape in shapes) {
    shape.draw()
  }
}
```

Sure, adding a new shape doesn't modify existing code. But what if the change isn't a new shape? Say circles now have to be drawn before squares. Then we have to change the loop to add the ordering logic.

```ts
drawAll(shapes) {
  for (shape in shapes) {
    if (shape is Circle) shape.draw()
  }
  for (shape in shapes) {
    if (shape is Square) shape.draw()
  }
}
```

That's a change to existing code, so our design isn't closed for modification. And that's okay, because no design is closed against every change. We close our code against the changes we can reasonably expect. Guarding against every possible one is over-engineering, and it fills the design with abstractions nobody uses. So when a change arrives that doesn't fit, we change the design once so the next change like it won't touch existing code. Back to drawing circles before squares. We can try to handle that with one more abstraction. Each shape decides whether it takes precedence over another, and the loop that draws them no longer needs to know which shapes exist.

```ts
class Circle implements Shape {
  draw() { ... }
  drawsBefore = [Square]
}

class Square implements Shape {
  draw() { ... }
  drawsBefore = []
}

drawAll(shapes) {
  shapesInOrder = shapes.sortBy(drawsBefore)
  for (shape in shapesInOrder) {
    shape.draw()
  }
}
```

Now when we add a new shape, the loop stays closed (`class Triangle implements Shape { draw() { ... } drawsBefore = [] }`). But we've created another problem. Each new shape requires updating every existing shape's draw order (`Circle` becomes `drawsBefore = [Square, Triangle]`, `Square` becomes `drawsBefore = [Triangle]`). So the code still doesn't follow the principle, because adding a shape still changes existing code. This shows that another abstraction doesn't always close the code. Let's try something else. We keep the order in one list, outside the shapes. The shapes go back to only drawing themselves, and the loop sorts them by their place in that list.

```ts
drawOrder = [Circle, Square]

drawAll(shapes) {
  shapesInOrder = shapes.sortedBy(drawOrder)
  for (shape in shapesInOrder) {
    shape.draw()
  }
}
```

Now adding a shape takes one new class and one entry in the list, and no existing shape or loop changes.

```ts
class Triangle implements Shape {
  draw() { ... }
}

drawOrder = [Circle, Square, Triangle]
```

For changes like these, the code finally follows the principle (even reordering is a one-line edit to `drawOrder`). So no code is simply closed. It's closed against the changes you chose. So choose them from the ones that actually arrive.

---

## Lesson 06: Liskov Substitution Principle

### Source
- Post folder: `post_2026-11-04_12-30-46`
- Post date: `2026-11-04 12:30:46`
- Theme folder: `solid`
- Lesson folder: `06-liskov-substitution-principle`

### Description
A child class must be able to replace its parent and behave the way the parent does, so code using the parent never notices the difference. A square is a rectangle, but `Square extends Rectangle` ties width and height together, so a check that sets width 5 and height 2 and expects area 10 passes for `Rectangle` and fails for `Square` (area 4): `Rectangle` promises independent sides and `Square` breaks that promise. Likewise `Penguin extends Bird` must throw from `fly()`, so callers start writing `if (bird instanceof Penguin) return`; an `instanceof` check before a call is a subclass that couldn't keep its parent's promise. Put both under a parent that promises only what they share: `Rectangle` and `Square` extend `Shape` with `area()`, and flying moves into a `FlyingBird` subclass while `Penguin` extends plain `Bird`. Before extending, ask whether the child can keep every promise of the parent, not whether it's the same kind of thing in the real world.

### Hashtags
#cleancode, #solidprinciples, #programming

### Transcript
A square is a rectangle, so extending Rectangle should be safe, right? We have a Rectangle class with a width, a height, and an area.

```js
class Rectangle {
  setWidth(width) {
    this.width = width
  }
  setHeight(height) {
    this.height = height
  }
  area() {
    return this.width * this.height
  }
}
```

And now we need a square. So we extend Rectangle. And since a square's sides are equal, setting one sets both.

```js
class Square extends Rectangle {
  setWidth(width) {
    this.width = width
    this.height = width
  }
  setHeight(height) {
    this.width = height
    this.height = height
  }
}
```

We set the width to 3, and the height becomes 3 too. So it's behaving like a square. Now, we have a test that verifies the area of a rectangle. It sets the width to 5, then the height to 2, and checks that the area is 10.

```js
function checkArea(rectangle) {
  rectangle.setWidth(5)
  rectangle.setHeight(2)
  assert.strictEqual(rectangle.area(), 10)
}
```

And when we pass in a Rectangle, that's what we get. Then we pass in a Square. Setting the width to 5 makes the height 5 too, and setting the height to 2 makes the width 2. So the area is 4, not 10, and the test fails.

```js
checkArea(new Rectangle())  // ✅
checkArea(new Square())     // ❌
```

The Liskov Substitution Principle exists to prevent this kind of failure. It says a child class must be able to replace its parent, behaving the way the parent does, so code using the parent never notices the difference. But in our case, the square violates the principle, because a rectangle promises that we can set its width and height independently, and the square breaks that promise by tying them together. Here's another example. A bird can fly, and a penguin is a bird, so we extend it.

```js
class Bird {
  fly() { ... }
}

class Penguin extends Bird {
  fly() {
    throw new Error("Penguins can't fly")
  }
}
```

But a penguin can't fly. So when a function tells a bird to fly, it works with a bird and crashes with a penguin (`letFly(new Bird())` works, `letFly(new Penguin())` throws). Now, the code that uses the parent would have to change just to handle a child.

```js
function letFly(bird) {
  if (bird instanceof Penguin) return
  bird.fly()
}
```

A square and a penguin have the same problem. Each one inherits a promise it can't keep (the width stays put; the bird can fly). So if a child can't stand in for its parent, it shouldn't be that parent's child. Instead, both should sit under a parent that promises only what they share. For our shapes, that's an area, so Rectangle and Square both extend a Shape. For our birds, that's everything except flying, so we move flying out of Bird and into a new FlyingBird class. And a penguin just extends Bird.

```js
class Shape { area() { ... } }
class Rectangle extends Shape { ... }
class Square extends Shape { ... }

class Bird { ... }
class FlyingBird extends Bird { fly() { ... } }
class Penguin extends Bird { ... }
```

So before you extend a class, ask whether the child can keep every promise the parent makes, not just whether it's the same kind of thing in the real world.

---

## Lesson 07: Interface Segregation Principle

### Source
- Post folder: `post_2026-11-06_12-00-07`
- Post date: `2026-11-06 12:00:07`
- Theme folder: `solid`
- Lesson folder: `07-interface-segregation-principle`

### Description
No class should be forced to depend on methods it doesn't use, so write interfaces from the caller's side and name them after what one client needs, not after everything a class can do. A single `Storage` interface with `read`, `write` and `delete` fits `DiskStorage`, but forces the read-only `ArchiveStorage` to implement `write` and `delete` as throwing stubs. When `write` gains an `author` parameter, `ArchiveStorage` stops compiling even though it never writes. Split `Storage` into `Readable`, `Writable` and `Deletable`; `ArchiveStorage` implements only `Readable` and `DiskStorage` implements all three, so a change to writing reaches only writers. Before adding a method to an interface (say `watch`), ask whether every implementer will use it or whether it belongs in its own interface (`Watchable`).

### Hashtags
#cleancode, #solidprinciples, #programming

### Transcript
Sometimes we make a small change to one feature, and a class that never used that feature stops compiling. Let's say our app stores files, so we create one interface called Storage with 3 methods: read, write, and delete.

```ts
interface Storage {
  read(path)
  write(path, data)
  delete(path)
}
```

Our DiskStorage uses all three, so it implements Storage (`class DiskStorage implements Storage`). Then we add ArchiveStorage, which can only be read. It implements Storage too, but since it never writes or deletes, those two methods just throw an error.

```ts
class ArchiveStorage implements Storage {
  read(path) { ... }
  write(path, data) { throw error }
  delete(path) { throw error }
}
```

Now, if we have to record who wrote each file, add an author parameter to the write method on Storage (`write(path, data, author)`). DiskStorage needs that change, but ArchiveStorage stops compiling too, even though it never writes a file. Both classes depend on the same interface, so a change to any method reaches every class that implements it, whether that class uses the method or not. The Interface Segregation Principle exists to prevent this. It says no class should be forced to depend on methods it doesn't use. Our archive doesn't write, so it shouldn't depend on the write method at all. So we should split Storage into three small interfaces: one for reading, one for writing, and one for deleting. Then ArchiveStorage implements only the reading one, so its two error methods are gone, and DiskStorage implements all three.

```ts
interface Readable { read(path) }
interface Writable { write(path, data, author) }
interface Deletable { delete(path) }

class DiskStorage implements
  Readable, Writable, Deletable { ... }

class ArchiveStorage implements Readable { ... }
```

Now adding the author changes only the writing interface, so DiskStorage updates, and the archive keeps compiling. And that's why the principle matters. When each class depends only on what it uses, a change to one feature reaches only the classes that use it. So before you add a method to an interface, ask whether every class that implements it will actually use it, or whether it belongs in an interface of its own.

```ts
interface Watchable {
  watch(path)
}
```

---

## Lesson 08: Dependency Inversion Principle

### Source
- Post folder: `post_2026-11-08_12-00-11`
- Post date: `2026-11-08 12:00:11`
- Theme folder: `solid`
- Lesson folder: `08-dependency-inversion-principle`

### Description
High-level code should never depend on low-level details; both should depend on an abstraction. You don't need an interface for everything: put one in front of what changes, like the database or a payment provider, and depend on stable classes directly. When every page class (`CartPage` with `showItems`, `showTotal`, `loadCart`) runs its own SQL, moving to a NoSQL database makes every query wrong, so every page has to be rewritten and retested. What data a page needs is a high-level decision; how it's fetched is a detail. Put a `DataStore` interface between them: pages call `store.getCart(id)`, and the queries live in a `Database implements DataStore`. Replacing the database then means rewriting and testing that one implementation (`db.collection("carts").findOne({ id })`) while the interface and every page stay the same.

### Hashtags
#cleancode, #solidprinciples, #programming

### Transcript
Every page in our app takes care of itself (on screen: an app with /user, /cart, /products and /orders pages). One class holds the page's UI code and its database code together, and every other page works the same way.

```ts
class CartPage {
  showItems(cart) => ...
  showTotal(cart) => ...
  loadCart(id) =>
    db.query('SELECT * FROM carts WHERE id = ?', id)
}
```

And that seems a good setup. When a feature changes, we open that class and change it there (`applyCoupon(code)` joins `CartPage`). Then a new requirement comes in. We have to move to a new database that doesn't use SQL. And in this setup, that change reaches every page. Every query is now wrong, so we have to rewrite them all and test every page again. The Dependency Inversion Principle avoids all of this, because it demands that high-level code never depends on low-level details. Both should depend on an abstraction instead. What data a page needs is a high-level decision (`loadCart(id)`). How that data gets fetched is a low-level detail (the `db.query(...)` call). So we put an interface between the pages and the database. It defines what the application needs and leaves out how it gets done.

```ts
interface DataStore {
  getUser(id)
  getProducts()
  getCart(id)
}
```

Each page asks that interface for its data instead of running its own query, and the queries move into a database class that implements the interface.

```ts
class Database implements DataStore {
  getUser(id) =>
    db.query("SELECT * FROM users WHERE id = ?", id)
  getProducts() =>
    db.query("SELECT * FROM products")
  getCart(id) =>
    db.query("SELECT * FROM carts WHERE id = ?", id)
}
```

Now the pages only know the interface, and only the implementation knows the database. Now, replacing the database is much easier. We rewrite the implementation, test it, and we're done.

```ts
class Database implements DataStore {
  getUser(id) =>
    db.collection("users").findOne({ id })
  getProducts() =>
    db.collection("products").find()
  getCart(id) =>
    db.collection("carts").findOne({ id })
}
```

The interface stays the same, and not a single page changes.

```ts
class CartPage {
  loadCart(id) => store.getCart(id)
}
```

Low-level details can change whenever they need to, and the high-level code stays exactly as it is. So let your code depend on what it needs, not on how it gets done.

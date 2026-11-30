# Design Patterns

Use this reference for object-creation and interface-fitting problems that a classic pattern solves: choosing which class to instantiate, keeping families of objects consistent, building objects with many optional settings, copying preconfigured objects, sharing a single instance, and adapting an incompatible interface.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Factory (Creational)
- 02: Abstract Factory (Creational)
- 03: Builder (Creational)
- 04: Prototype (Creational)
- 05: Singleton (Creational)
- 06: Adapter (Structural)

---

## Lesson 01: Factory

### Source
- Post folder: `post_2026-11-15_13-04-42`
- Post date: `2026-11-15 13:04:42`
- Theme folder: `design-patterns`
- Lesson folder: `01-factory`

### Description
When a function is choosing which class to create, move that choice into a factory. A server who cooks at the table must learn every new dish; in a real restaurant the kitchen cooks and the server just serves. `checkout(order, method)` is the server cooking at the table: it branches on `method` to construct `CardPayment` or `PayPalPayment`, so it must know every payment class and grows a branch per new method even though charging the total never changes. A `PaymentFactory.create(method)` holds the branches and returns a `Payment`; checkout just charges it, and a new method is one class plus one line in the factory. Skip it when only one place creates the class: a plain `new` is fine there, and a factory is just an extra file to read.

### Hashtags
#designpatterns, #factorypattern, #programming

### Transcript
Picture a restaurant where the server cooks our meal right at the table. They take our order, then right there they make the food— a burger or a pizza— and then they serve it.

```js
serveCustomer(order)
  new Burger()
  new Pizza()
  serve(meal)
```

But that means the server has to know how to cook every dish on the menu. So the day the restaurant adds pasta, the server goes back into training, even though taking orders and serving them hasn't changed at all. A real restaurant works differently. The server takes our order to the kitchen, and the kitchen cooks whichever dish we asked for and hands it back. The server just serves it, without needing to know what's on the plate.

```js
serveCustomer(order)
  Kitchen.createMeal(order)   // new Burger(), new Pizza(), new Pasta()
  serve(meal)
```

So when pasta arrives, only the kitchen has to learn it. That kitchen is a factory. And this checkout function is a server who cooks at the table.

```js
function checkout(order, method) {
  let payment;
  if (method === 'card') {
    payment = new CardPayment();
  } else if (method === 'paypal') {
    payment = new PayPalPayment();
  }
  payment.charge(order.total);
  confirmOrder(order);
  sendReceipt(order);
}
```

It takes the payment method the customer picked, creates the payment class for it, and then charges the total. So checkout has to know every payment class there is. And every new payment method means adding another branch (`else if (method === 'bank') payment = new BankPayment();`). So checkout keeps growing, even though charging the total hasn't changed. So it's better to move those branches into a PaymentFactory. Its create method takes the payment method and returns a payment.

```js
class PaymentFactory {
  static create(method) {
    if (method === 'card') return new CardPayment();
    if (method === 'paypal') return new PayPalPayment();
    if (method === 'bank') return new BankPayment();
    if (method === 'gift') return new GiftPayment();
    if (method === 'cash') return new CashPayment();
  }
}

class Payment { charge(total) { ... } }
```

And since every payment class is a payment, Checkout doesn't need to know which one it gets. Now, Checkout just asks the factory for a payment and charges the total.

```js
function checkout(order, method) {
  const payment = PaymentFactory.create(method);
  payment.charge(order.total);
  confirmOrder(order);
  sendReceipt(order);
}
```

A new payment method is one new class and one line in the factory, and Checkout stays exactly as it is. That's the factory pattern. When a function is choosing which class to create, we move that choice into a factory. Then the code that creates objects can change, and the code that uses them doesn't have to (a `CryptoPayment` joins the factory and `checkout` is untouched).

---

## Lesson 02: Abstract Factory

### Source
- Post folder: `post_2026-11-17_13-21-34`
- Post date: `2026-11-17 13:21:34`
- Theme folder: `design-patterns`
- Lesson folder: `02-abstract-factory`

### Description
When several objects have to match each other, get all of them from one factory, so the only choice the code makes is which factory to use. Furnishing a room piece by piece re-chooses the style for every item, and one wrong pick puts a Victorian sofa among modern furniture; buying the set from one workshop (`ModernFactory` or `VictorianFactory`) makes everything match. A settings screen that checks the operating system for every widget (`os === 'windows' ? new WindowsButton() : new MacButton()`) can put a Mac widget in the Windows app with one wrong check, and every new platform edits every check on every screen. Define a `WidgetFactory` interface (`createButton`, `createCheckbox`), implement it per platform, choose the factory once at startup and pass it to every screen: widgets always match, and a new platform (`LinuxFactory`) is one new factory with no screen changes.

### Hashtags
None

### Transcript
One wrong pick and there's a Victorian sofa sitting next to our modern furniture. We want the whole room in one style, but we're buying the furniture one piece at a time. So with every piece, we choose the style again, and any one of them can come home wrong.

```js
furnishRoom(style)
  chair = style === 'modern' ? new ModernChair() : new VictorianChair()
  sofa  = style === 'modern' ? new VictorianSofa() : new ModernSofa()
  table = style === 'modern' ? new ModernTable() : new VictorianTable()
```

A better way is to buy the whole set from one workshop.

```js
furnishRoom(factory: FurnitureFactory)
  chair = factory.createChair()
  sofa = factory.createSofa()
  table = factory.createTable()
```

The modern workshop only makes modern furniture, and the Victorian workshop only makes Victorian. So we choose the style once, and everything we buy after that matches (`furnishRoom(new ModernFactory())`). Each of those workshops is a factory. Now let's look at this settings screen, which is picking its widgets one at a time. For every widget, it checks the operating system and creates that system's version.

```js
function renderSettings(os) {
  const button =
    os === 'windows' ? new WindowsButton() : new MacButton();
  const checkbox =
    os === 'windows' ? new WindowsCheckbox() : new MacCheckbox();
  show(button, checkbox);
}
```

If we write one wrong check, we get a Mac widget inside the Windows app (`os === 'windows' ? new MacButton() : ...`). And every new platform means changing every check on every screen (`os === 'linux' ? new LinuxButton() : ...`). So it's better to give each platform its own factory. A WidgetFactory interface lists the widgets every factory makes, and the Windows and Mac factories each make their own versions.

```js
interface WidgetFactory {
  createButton();
  createCheckbox();
}

class WindowsFactory implements WidgetFactory {
  createButton() { return new WindowsButton(); }
  createCheckbox() { return new WindowsCheckbox(); }
}

class MacFactory implements WidgetFactory {
  createButton() { return new MacButton(); }
  createCheckbox() { return new MacCheckbox(); }
}
```

Then we choose the factory once, when the app starts, and pass it to every screen. The settings screen just asks its factory for every widget, and they always match.

```js
const factory = new WindowsFactory();
renderSettings(factory);

function renderSettings(factory: WidgetFactory) {
  const button = factory.createButton();
  const checkbox = factory.createCheckbox();
  show(button, checkbox);
}
```

And a new platform is one new factory, and no screen changes (`const factory = new LinuxFactory();`). That's the abstract factory pattern. When several objects have to match each other, we get all of them from one factory, so the only choice our code makes is which factory to use.

---

## Lesson 03: Builder

### Source
- Post folder: `post_2026-11-22_12-00-06`
- Post date: `2026-11-22 12:00:06`
- Theme folder: `design-patterns`
- Lesson folder: `03-builder`

### Description
Build a complex object step by step instead of through one giant constructor. Ordering a burger works this way: ask for the house burger or name only what you want changed, and the cook assembles it at the end. When an object is put together in steps, give it a builder and create the object only once every step is done. `new Request(url, "GET", {}, null, 10000, 0)` makes every caller pass every setting even for a plain GET; shorter constructor overloads fail as soon as you want only the last setting changed, and named parameters skip settings but can't enforce rules such as "a GET request never has a body". A `RequestBuilder` starts from the defaults so callers set only what differs (`.retries(3)`), and `build()` checks the rules before creating the request, so an invalid one is never made. Reach for a builder when an object has many settings, mostly optional, with rules about how they fit together.

### Hashtags
None

### Transcript
The way we order a burger is a design pattern, and we can learn a thing or two from it. We never say the whole burger at once, because we can ask for the usual and get the house burger (`new BurgerBuilder().build()`), or say only what we want changed. Make it a beef patty. Add cheese. Add tomato.

```js
new BurgerBuilder()
  .addPatty('beef')
  .addCheese()
  .addTomato()
  .build()
```

The cook notes each one, and when we're done, puts it all together and hands it over (`.build()`). That's the Builder Pattern. When an object is put together in steps, we give it a builder, and only create the object once every step is done. For example, to create this API request, we have to pass every setting, even when all we want is a plain GET with the defaults.

```js
new Request(
  url,
  "GET",
  {},
  null,
  10000,
  0,
)
```

We could add a few shorter constructors, but the moment we want everything at its default except the last setting, we're back to passing all of them. And named parameters, in the languages that have them, let us skip what we don't need, but they can't enforce a rule, like a GET request never having a body.

```js
new Request(
  url,
  method: "GET",
  body: order,
)
```

A request builder, on the other hand, starts with the defaults, so we only set what's different.

```js
new RequestBuilder(url)
  .retries(3)
  .build()
```

And when we call build, it checks the rules before it creates the request. So a request that breaks one never gets made.

```js
class RequestBuilder {
  method = "GET"
  headers = {}
  body = null
  timeout = 10000
  retries = 0

  build() {
    if (method === "GET" && body)
      error("a GET request can't have a body")
    return new Request(...)
  }
}

new RequestBuilder(url)
  .body(order)
  .build()   // error: a GET request can't have a body
```

So whenever an object has lots of settings, most of them optional, with rules about how they fit together, that's a good time to give it a builder.

---

## Lesson 04: Prototype

### Source
- Post folder: `post_2026-11-25_12-00-05`
- Post date: `2026-11-25 12:00:05`
- Theme folder: `design-patterns`
- Lesson folder: `04-prototype`

### Description
Create new objects by cloning an existing one instead of building from scratch. A carefully configured card in a design tool with no duplicate button has to be rebuilt by hand, and one wrong setting makes the two cards differ; with duplicate, you copy it and change only the title, so the original is a prototype. A game that spawns zombies with `new Zombie(100, 1, 10)` everywhere makes every spawn site know every kind's stats and forces a full set of numbers for each new kind. Instead, configure one zombie per kind in a `prototypes` map, give `Zombie` a `clone()` method, and spawn with `prototypes.runner.clone()`: stats live in one place, each clone is its own object (damage to one doesn't affect the others), and a new kind starts as a clone of an existing one with a single stat changed.

### Hashtags
None

### Transcript
This card took an hour to get right.

```js
const card = new Card({
  fill: '#cba6f7',
  title: 'Spring Sale',
  radius: 28,
  ...
});
```

Now we need a second one just like it, and our design tool has no duplicate button. So we start a new card and set everything again by hand. And if we get just one setting wrong, the two cards don't match (on screen, the hand-built "Summer Sale" card ends up with a different font, no shadow and square corners). Now picture the same tool with a duplicate button. With one click, we get a copy with every setting already in place, so we only have to change the title. That first card is a prototype. Now let's look at this game, which is setting up every zombie by hand.

```js
class Zombie {
  constructor(health, speed, damage) { ... }
}

function spawnAtGraves() {
  add(new Zombie(100, 1, 10), grave)  // walker
  add(new Zombie(60, 4, 8), grave)    // runner
}

function spawnAtGate() {
  add(new Zombie(60, 4, 8), gate)     // runner
  add(new Zombie(300, 1, 30), gate)   // brute
}
```

It has several kinds of zombie, each with its own stats, and wherever one spawns, the code creates a new zombie and writes those stats out from scratch. So every place that spawns a zombie has to know the stats of every kind. And when we add a new kind, we have to write out a full set of numbers again, even if it differs from one we have by a single stat (`add(new Zombie(120, 4, 8), gate) // tough`). So it's better to set up one zombie of each kind ahead of time, and give Zombie a clone method. Then, to spawn a zombie anywhere, we just clone the right kind and put it in place.

```js
class Zombie {
  constructor(health, speed, damage) { ... }
  clone() { return new Zombie(this.health, ...) }
}

const prototypes = {
  walker: new Zombie(100, 1, 10),
  runner: new Zombie(60, 4, 8),
  brute: new Zombie(300, 1, 30),
}

function spawnAtGraves() {
  add(prototypes.walker.clone(), grave)
  add(prototypes.runner.clone(), grave)
}

function spawnAtGate() {
  add(prototypes.runner.clone(), gate)
  add(prototypes.brute.clone(), gate)
}
```

Now each kind's stats live in one place, and every clone starts with them. Each clone is its own object, so when one zombie takes damage, the others keep their health. And a new kind doesn't start from scratch either, because a tougher runner is a clone of the runner with only its health changed.

```js
prototypes.tough = prototypes.runner.clone()
prototypes.tough.health = 120
```

That's the prototype pattern. When we keep building the same object from scratch, we set one up once and give it a way to copy itself. Then every new one is a copy, and we change only what's different.

---

## Lesson 05: Singleton

### Source
- Post folder: `post_2026-11-26_12-00-06`
- Post date: `2026-11-26 12:00:06`
- Theme folder: `design-patterns`
- Lesson folder: `05-singleton`

### Description
Make sure a class has exactly one instance, with one shared point of access. Two planes land on the same runway at once because each talks to its own `new ControlTower()`, and each tower only sees its own plane; a real airport has one tower that hears every request and can tell the next plane to wait. Some objects only make sense if there's exactly one of them: when every screen creates its own `Settings`, switching to dark mode darkens only that screen. The Singleton pattern makes the `Settings` constructor private so no screen can create one, and adds a static `getInstance()` that creates the instance on first call and returns the same one every time after, so every screen shares the same settings and the whole app goes dark together.

### Hashtags
None

### Transcript
Two planes have just landed on the same runway at the same time. And that's because every plane at this airport talks to its own control tower.

```js
planeA.tower = new ControlTower()
planeB.tower = new ControlTower()
```

But each tower only knows about its own plane. So both towers saw a free runway, and both said yes (both towers answer `'cleared'`). That's why a real airport has only one tower. Every plane talks to that same tower, so it hears every request. And when the runway is already taken, it can tell the next plane to wait.

```js
tower = new ControlTower()
planeA.tower = tower   // 'cleared'
planeB.tower = tower   // 'wait' (runwayFree: false)
```

And some objects in our code are just like that tower, because they only make sense if there's exactly one of them. For example, in this app, every screen creates its own settings object.

```ts
class HomeScreen { settings = new Settings() }
class ProfileScreen { settings = new Settings() }
class SettingsScreen { settings = new Settings() }
```

So when the user switches to dark mode, only that screen goes dark, while the rest stay light (`theme: 'dark'` on one screen, `theme: 'light'` on the others). So what we need here is one settings that every screen shares, and that's what the singleton pattern gives us. First, we make the constructor of settings private, so that no screen can create its own. Then we add a static getInstance method, which creates the settings the first time it's called, and after that, returns that same one every time.

```ts
class Settings {
  private static instance: Settings
  theme = 'light'

  private constructor() {}

  static getInstance() {
    if (!Settings.instance) {
      Settings.instance = new Settings()
    }
    return Settings.instance
  }
}

class HomeScreen { settings = Settings.getInstance() }
class ProfileScreen { settings = Settings.getInstance() }
class SettingsScreen { settings = Settings.getInstance() }
```

So now, every screen gets the same settings, which means that when the user switches to dark mode, the whole app goes dark.

---

## Lesson 06: Adapter

### Source
- Post folder: `post_2026-11-28_12-00-09`
- Post date: `2026-11-28 12:00:09`
- Theme folder: `design-patterns`
- Lesson folder: `06-adapter`

### Description
Wrap an incompatible interface so it matches the one your code expects. A USB-C laptop can't plug into an HDMI-only monitor, and since neither will be rebuilt, an adapter in between passes the picture across. Code hits the same mismatch: the app reads temperature in Celsius through a `Thermometer` interface, but a new sensor library only offers `readFahrenheit()` and can't be changed. Converting by hand at every call site (`(sensor.readFahrenheit() - 32) * 5 / 9`) spreads the formula, and one typo shows the wrong temperature on one screen. A `SensorAdapter implements Thermometer` holds the sensor and returns Celsius from `getCelsius()`, so the rest of the app reads temperature as it always did, the conversion lives in one place, and switching sensors again means writing one new adapter. (Boundaries / The Adapter Pattern covers the related case of designing your own interface before the provider exists.)

### Hashtags
None

### Transcript
Our laptop only has a USB-C port, but the monitor we want to use only takes HDMI, so we can't plug one into the other.

```ts
class Laptop {
  connect(display: UsbC)
}

class Monitor {
  hdmiIn()
}

laptop.connect(monitor)   // doesn't fit
```

And since we're not going to rebuild either of them, we put an adapter in between, which passes the picture from one to the other.

```ts
class HdmiAdapter implements UsbC {
  constructor(monitor)
  send() { monitor.hdmiIn() }
}

laptop.connect(new HdmiAdapter(monitor))   // USB-C in, HDMI out
```

Sometimes our code runs into the same problem, where two parts that have to work together just don't fit. For example, this app reads the temperature in Celsius, but the new sensor we're adding only gives it in Fahrenheit, and we can't change the sensor's library.

```ts
interface Thermometer { getCelsius(): number }

// from the acme-sensor library
class AcmeSensor { readFahrenheit(): number }
```

Every place in the app that needs the temperature ends up converting it by hand. And if just one of those conversions has a typo, that screen shows the wrong temperature.

```ts
home.show((sensor.readFahrenheit() - 32) * 5 / 9)
chart.add((sensor.readFahrenheit() - 32) * 5 / 9)
alerts.check((sensor.readFahrenheit() + 23) * 5 / 9)   // typo
```

Instead, just like with the laptop, it's better to put an adapter in between, which is what the adapter pattern does in code. The adapter takes the sensor's reading and gives the app the Celsius it already expects.

```ts
class SensorAdapter implements Thermometer {
  constructor(private sensor: AcmeSensor) {}
  getCelsius() {
    return (this.sensor.readFahrenheit() - 32) * 5 / 9
  }
}
```

So the rest of the app reads the temperature just like it always did. And the conversion lives in one place.

```ts
home.show(thermometer.getCelsius())
chart.add(thermometer.getCelsius())
alerts.check(thermometer.getCelsius())
```

And if we switch sensors again, we only write one new adapter, while nothing else in the app has to change.

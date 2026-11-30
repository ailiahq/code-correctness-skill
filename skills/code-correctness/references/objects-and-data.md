# Objects and Data

Use this reference for abstraction boundaries, behavior versus raw data, the Law of Demeter, DTOs, Active Records, and object-versus-procedural design choices.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Data Abstraction
- 02: Data / Object Anti-Symmetry
- 03: The Law of Demeter
- 04: Hybrids, DTOs and Active Records

---

## Lesson 01: Data Abstraction

### Source
- Post folder: `post_2026-03-23_15-22-14`
- Post date: `2026-03-23 15:22:14`
- Theme folder: `objects-and-data`
- Lesson folder: `01-data-abstraction`

### Description
Instead of exposing data, expose behavior. Private fields with a getter and setter for each one are public again, and callers like `rect.getWidth() * rect.getHeight()` lose you the freedom to change the representation; `shape.area()` keeps it. A point stored as `x`/`y` or as `r`/`theta` is the same point, so a `Point` interface should offer both views (`getX`, `getR`, `setCartesian`, `setPolar`) and can enforce an access policy: read coordinates independently, set them together atomically. Hiding fields isn't enough when the methods still describe them: `getFuelTankCapacityInGallons()` leaks the storage, while `getPercentFuelRemaining()` works for gallons, liters, diesel or a battery. Think about how an object's data is represented instead of blindly adding getters and setters.

### Hashtags
#code, #cleancode, #programming, #developer

### Transcript
Most developers make their variables private, then immediately add getters and setters for every one of them, which effectively makes them public again.

```java
public class Rectangle {
  private double width;
  private double height;

  public double getWidth() { return width; }
  public double getHeight() { return height; }
  public void setWidth(double w) { this.width = w; }
  public void setHeight(double h) { this.height = h; }
}

double area = rect.getWidth() * rect.getHeight();
```

The whole reason to keep variables private is the freedom to change how they're stored without breaking dependents (`double area = shape.area();`). That freedom disappears the moment you expose the shape of the data. Hiding implementation isn't about adding a layer of functions, it's about abstraction. This class stores a point as x and y, rectangular coordinates.

```java
public class Point {
  public double x;
  public double y;
}
```

This one stores the same point as radius and theta, polar coordinates.

```java
public class Point {
  public double r;
  public double theta;
}
```

Same point on the same plane, two completely different representations. But both classes expose the implementation, not the functionality. Abstract the implementation away, and you can still get x and y, or radius and theta. Set Cartesian or polar. The caller manipulates the data without ever knowing how it's stored.

```java
public interface Point {
  double getX();
  double getY();
  void setCartesian(double x, double y);
  double getR();
  double getTheta();
  void setPolar(double r, double theta);
}

point.setCartesian(3.0, 4.0);
point.setPolar(5.0, 0.927);
```

And it does one more thing. The interface can set an access policy. You can read coordinates independently, but you must set them together as an atomic operation (`setCartesian(x, y)`, `setPolar(r, theta)`). Public fields have no way to enforce that. Abstraction is not just about hiding fields. It's about exposing behavior rather than structure. Take this interface that a vehicle uses.

```java
public interface Vehicle {
  public double getFuelTankCapacityInGallons();
  public double getGallonsOfGasoline();
}
```

The fields are hidden, but the methods still describe just the fields (`return this.fuelTankCapacityInGallons;`, `return this.gallonsOfGasoline;`). On the other hand, this interface only exposes behavior: percent fuel remaining.

```java
public interface Vehicle {
  double getPercentFuelRemaining();
}
```

We have no clue about the form of the data. Is it in gallons? Liters? Is it diesel? Electric?

```java
public class Car extends Vehicle {
  public double getPercentFuelRemaining() {
    return gallonsOfGasoline / tankCapacityGallons * 100;
    // or: litersOfGasoline / tankCapacityLiters * 100
    // or: litersOfDiesel / tankCapacityLiters * 100
    // or: currentChargeKwh / batteryCapacityKwh * 100
  }
}
```

None of that matters. The implementation is genuinely gone. Serious thought needs to go into how you represent an object's data. The worst thing you can do is blindly add getters and setters. Expose what users can do with the data. Not how the data is stored.

---

## Lesson 02: Data / Object Anti-Symmetry

### Source
- Post folder: `post_2026-04-01_13-15-33`
- Post date: `2026-04-01 13:15:33`
- Theme folder: `objects-and-data`
- Lesson folder: `02-data-object-anti-symmetry`

### Description
Not everything needs to be an object; every class is a bet on what kind of change comes next. With plain data shapes (`Square`, `Rectangle`, `Circle`) and a procedural `Geometry` class, adding `perimeter` touches only `Geometry`, but adding `Triangle` means a new case in every function. With objects that own their behavior (`Square implements Shape` with its own `area()`), adding `Triangle` is one new class, but adding `perimeter` changes every shape. Procedural code makes new functions easy and new types hard; object-oriented code is the reverse. Choose data structures with procedures when you expect new operations (a `Notifier` over `Email` and `Slack` data), and objects when you expect new types (an `Alert` interface where `SMS` is just another implementation).

### Hashtags
None

### Transcript
Every class you write is a bet. A bet on what kind of change comes next. Consider 3 shapes: Square, Rectangle, and Circle. They're just data, no behavior at all. All the behavior lives in a separate Geometry class that takes any shape and calculates its area.

```java
class Square {
  public double side;
}

class Rectangle {
  public double height;
  public double width;
}

class Circle {
  public double radius;
}

class Geometry {
  double area(Object s) {
    if (s instanceof Square)
      return s.side * s.side;
    if (s instanceof Rectangle)
      return s.height * s.width;
    if (s instanceof Circle)
      return PI * s.radius * s.radius;
  }
}
```

So what happens when we need a perimeter function? We add it to Geometry, and that's it. The shapes don't change, and nothing that depends on them changes either.

```java
  double perimeter(Object s) {
    if (s instanceof Square)
      return 4 * s.side;
    if (s instanceof Rectangle)
      return 2 * (s.height + s.width);
    if (s instanceof Circle)
      return 2 * PI * s.radius;
  }
```

But what happens when we add a new shape?

```java
class Triangle {
  public double base;
  public double height;
}
```

Now every function in Geometry needs a new case. Area, perimeter, all of them.

```java
    if (s instanceof Triangle)
      return 0.5 * s.base * s.height;   // in area()
    ...
    if (s instanceof Triangle)
      return s.base + 2 * s.height;     // in perimeter()
```

That's the cost of keeping behavior separate from data. So what if we took the opposite approach? Same shapes, but this time each one owns its behavior. There's no Geometry class needed.

```java
class Square implements Shape {
  private double side;
  double area() {
    return side * side;
  }
}

class Rectangle implements Shape {
  private double height, width;
  double area() {
    return height * width;
  }
}

class Circle implements Shape {
  private double radius;
  double area() {
    return PI * radius * radius;
  }
}
```

Now adding a new shape is simple. One new class, nothing else changes.

```java
class Triangle implements Shape {
  private double base, height;
  double area() {
    return 0.5 * base * height;
  }
}
```

But adding a perimeter function means every Shape class needs a new method. All of them have to change.

```java
  double perimeter() { return 4 * side; }                // Square
  double perimeter() { return 2 * (height + width); }    // Rectangle
  double perimeter() { return 2 * PI * radius; }         // Circle
  double perimeter() { return base + 2 * height; }       // Triangle
```

That's the exact inverse of the problem we had before. Procedural code makes it easy to add functions, while object-oriented code makes it easy to add types. What's easy for one is hard for the other.

| | Add function | Add type |
|---|---|---|
| Procedural | Easy | Hard |
| OO | Hard | Easy |

So everything is not an object. Choose data structures with procedures when you expect to add new operations. Because none of your existing types need to change.

```java
class Email { String to; }
class Slack { String channel; }

class Notifier {
  void send(Object n) { ... }
  void retry(Object n) { ... }
}
```

Choose objects when you expect to add new types, because none of your existing functions need to change.

```java
class Email implements Alert { void send() { ... } }
class Slack implements Alert { void send() { ... } }
class SMS implements Alert { void send() { ... } }
```

Know which kind of change is coming, and the design follows.

---

## Lesson 03: The Law of Demeter

### Source
- Post folder: `post_2026-04-05_15-30-47`
- Post date: `2026-04-05 15:30:47`
- Theme folder: `objects-and-data`
- Lesson folder: `03-the-law-of-demeter`

### Description
Stop chaining through strangers. A method should only call methods on its own object, objects it creates, its arguments and its fields, never on objects those calls return. `ctxt.getOptions().getScratchDir().getAbsolutePath()` reaches three objects deep and hard-codes the structure. Whether that violates Demeter depends on what the links are: if they are plain data structures (`ctxt.options.scratchDir.absolutePath`), exposing internals is their job and there's no violation, and getters on data only create false ambiguity; if they are objects with behavior, it is one. Collapsing the chain into `getAbsolutePathOfScratchDirectoryOption()` just moves the structural knowledge into names that multiply. Ask why you need the path (here, to create a scratch file) and tell the object to do it: `ctxt.createScratchFileStream(classFileName)`.

### Hashtags
#cleancode, #programming, #code, #programming

### Transcript
The Law of Demeter has one rule: talk to friends, not to strangers. A method should only call methods on the object it belongs to, objects it creates, objects passed as arguments, and objects it holds as fields (for example a `private Context ctxt;` field, so `ctxt.getOptions()` is fine). Never call methods on objects that those calls return. This line does exactly that.

```js
let outputDir =
  ctxt.getOptions()
    .getScratchDir()
    .getAbsolutePath();
```

The function reaches through context to options, through options to Scratch directory, through the directory to an absolute path. 3 objects deep. That's a lot of structural knowledge for one line of code. But whether this violates Demeter depends on whether these are objects or data structures. When it's just data, there's no violation.

```js
let outputDir =
  ctxt.options
    .scratchDir
    .absolutePath;
```

But add getters, and the same access looks like a Demeter violation. If they're objects hiding behavior, it is one.

```java
class Options {
  void apply() { ... }
  getScratchDir() { ... }
}

class ScratchDir {
  void clean() { ... }
  getAbsolutePath() { ... }
}
```

If they're data structures, Demeter doesn't apply.

```java
class Options {
  ScratchDir scratchDir;
}

class ScratchDir {
  String absolutePath;
}
```

Data is meant to expose its internals. Getters on data structures create false ambiguity. So if these are real objects, you shouldn't chain through them. What if we just collapse the chain into one method?

```js
let outputDir = ctxt
  .getAbsolutePathOfScratchDirectoryOption();
```

The name encodes every object from that chain. Now every different combination needs its own method.

```js
let outputDir = ctxt
  .getAbsolutePathOfScratchDirectoryOption();
final String relPath = ctxt
  .getRelativePathOfScratchDirectoryOption();
final String configDir = ctxt
  .getAbsolutePathOfConfigDirectoryOption();
```

The structural knowledge didn't disappear, it just moved. The real solution is to ask why you need that path. Here, to create a scratch file.

```js
let scratchDir = ctxt
  .getAbsolutePathOfScratchDirectoryOption();
let filePath =
  scratchDir + "/" + className;
let bufferOutputStream =
  new FileOutputStream(filePath);
```

So tell the object what you need.

```js
let bufferOutputStream = ctxt
  .createScratchFileStream(classFileName);
```

The chain collapses to a single call, and your method knows nothing about the structure behind it. That's the Law of Demeter.

---

## Lesson 04: Hybrids, DTOs and Active Records

### Source
- Post folder: `post_2026-04-08_13-30-48`
- Post date: `2026-04-08 13:30:48`
- Theme folder: `objects-and-data`
- Lesson folder: `04-hybrids-dtos-and-active-records`

### Description
Pick a side: a class can't be both a data structure and an object. A hybrid like `Product` exposes `getPrice`/`setPrice` and also implements `applyDiscount`; the discount logic is trapped in the class when subscriptions need different pricing, and the data has already leaked into callers (`p.getPrice() * qty`), so both new functions and new types are hard. A DTO is honestly data: public fields, no behavior, carrying values between the database and the code. An ActiveRecord is a data structure with navigational methods like `save` and `delete`, which is fine until business logic such as `applyDiscount` creeps in and makes it a hybrid again. Keep the ActiveRecord as data and move the rules into their own object, `ProductPricing.applyDiscount(product, pct)`.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Some classes refuse to pick a side. They expose their data through getters and setters, but they also have methods that do real work. This class does both.

```java
class Product {
  private String name;
  private double price;

  String getName() { return name; }
  double getPrice() { return price; }
  void setPrice(double p) { price = p; }

  double applyDiscount(double pct) {
    return price * (1 - pct / 100);
  }
}
```

It lets anyone read and write the price, but it also calculates discounts. So when a subscription comes along with different pricing, the discount logic is trapped inside this class.

```java
double applyDiscount() {
  if (months > 12) return monthly * 0.8;
  return monthly;
}
```

And when you need new behavior, the data has already leaked. External code uses the getters everywhere.

```java
double total = p.getPrice() * qty;
double tax = p.getPrice() * rate;
```

You've made it hard to add functions and it's hard to add types. That's a hybrid. The worst of both worlds.

| | + Function | + Type |
|---|---|---|
| Procedural | Easy | Hard |
| OO | Hard | Easy |
| Hybrid | Hard | Hard |

But a pure data structure doesn't have this problem. A DTO has public fields and no behavior. It carries data between your database and your code, and that's all it needs to do.

```java
class ProductDTO {
  public String name;
  public double price;
  public String category;
}
```

ActiveRecord looks similar. They're data structures with navigational methods like save and delete that map directly to database rows, and that's their job.

```java
class Product extends ActiveRecord {
  private String name;
  private double price;

  void save() { ... }
  void delete() { ... }
}
```

But the problem starts when developers add business logic. Now the class calculates discounts, and you've got a hybrid again.

```java
class Product extends ActiveRecord {
  private String name;
  private double price;

  void save() { ... }
  void delete() { ... }

  double applyDiscount(double pct) {
    return price * (1 - pct / 100);
  }
}
```

Half data structure, half object, committed to neither. The fix isn't removing save and delete. It's treating the ActiveRecord as what it is and putting the business rules somewhere else. The pricing logic moves into its own object.

```java
class Product extends ActiveRecord {
  private String name;
  private double price;

  void save() { ... }
  void delete() { ... }
}

class ProductPricing {
  double applyDiscount(Product p, double pct) {
    return p.getPrice() * (1 - pct / 100);
  }
}
```

The ActiveRecord stays clean, and each class has one clear identity. Know what you're building and commit to it. Objects hide data and expose behavior. Data structures expose data and skip the behavior. And the moment you try to do both, you lose the advantages of each.

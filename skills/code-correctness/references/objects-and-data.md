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
Instead of exposing data, expose behavior.

#code #cleancode #programming #developer

### Hashtags
#code, #cleancode, #programming, #developer

### Transcript
Most developers make their variables private, then immediately add getters and setters for every one of them, which effectively makes them public again. The whole reason to keep variables private is the freedom to change how they're stored without breaking dependence. That freedom disappears the moment you expose the shape of the data. Hiding implementation isn't about adding a layer of functions, it's about abstraction. This class stores a point as x and y, rectangular coordinates. This one stores the same point as radius and theta, polar coordinates. Same point on the same plane, two completely different representations. But both classes expose the implementation, not the functionality. Abstract the implementation away, and you can still get x and y, or radius and theta. Set Cartesian or polar. The caller manipulates the data without ever knowing how it's stored. And it does one more thing. The interface can set an access policy. You can read coordinates independently, but you must set them together as an atomic operation. Public fields have no way to enforce that. Abstraction is not just about hiding fields. It's about exposing behavior rather than structure. Take this interface that a vehicle uses. The fields are hidden, but the methods still describe just the fields. On the other hand, this interface only exposes behavior: percent fuel remaining. We have no clue about the form of the data. Is it in gallons? Liters? Is it diesel? Electric? None of that matters. The implementation is genuinely gone. Serious thought needs to go into how you represent an object's data. The worst thing you can do is blindly add getters and setters. Expose what users can do with the data. Not how the data is stored. Follow for more clean code principles coming next.

---

## Lesson 02: Data / Object Anti-Symmetry

### Source
- Post folder: `post_2026-04-01_13-15-33`
- Post date: `2026-04-01 13:15:33`
- Theme folder: `objects-and-data`
- Lesson folder: `02-data-object-anti-symmetry`

### Description
Everything doesn't need to be an object. Before you write your next class, ask yourself, are you more likely to add new data types, or new behaviors?

### Hashtags
None

### Transcript
Every class you write is a bet. A bet on what kind of change comes next. Consider 3 shapes: Square, Rectangle, and Circle. They're just data, no behavior at all. All the behavior lives in a separate Geometry class that takes any shape and calculates its area. So what happens when we need a perimeter function? We add it to Geometry, and that's it. The shapes don't change, and nothing that depends on them changes either. But what happens when we need to add new data types? But what happens when we add a new shape? Now every function in Geometry needs a new case. Area, perimeter, all of them. That's the cost of keeping behavior separate from data. So what if we took the opposite approach? Same shapes, but this time each one owns its behavior. There's no Geometry class needed. Now adding a new shape is simple. One new class, nothing else changes. But adding a perimeter function means every Shape class needs a new method. All of them have to change. That's the exact inverse of the problem we had before. Procedural code makes it easy to add functions, while object-oriented code makes it easy to add types. What's easy for one is hard for the other. So everything is not an object. Choose data structures with procedures when you expect to add new operations. Because none of your existing types need to change. Choose objects when you expect to add new types, because none of your existing functions need to change. Know which kind of change is coming, and the design follows. Follow for more clean code principles coming next.

---

## Lesson 03: The Law of Demeter

### Source
- Post folder: `post_2026-04-05_15-30-47`
- Post date: `2026-04-05 15:30:47`
- Theme folder: `objects-and-data`
- Lesson folder: `03-law-of-demeter`

### Description
Stop chaining through strangers.

### Hashtags
#cleancode, #programming, #code, #programming

### Transcript
The Law of Demeter has one rule: talk to friends, not to strangers. A method should only call methods on the object it belongs to, objects it creates, objects passed as arguments, and objects it holds as fields. Never call methods on objects that those calls return. This line does exactly that. The function reaches through context to options, through options to Scratch directory, through the directory to an absolute path. 3 objects deep. That's a lot of structural knowledge for one line of code. But whether this violates Demeter depends on whether these are objects or data structures. When it's just data, there's no violation. But add getters, and the same access looks like a Demeter violation. If they're objects hiding behavior, it is one. If they're data structures, Demeter doesn't apply. Data is meant to expose its internals. Getters on data structures create false ambiguity. So if these are real objects, you shouldn't chain through them. What if we just collapse the chain into one method? The name encodes every object from that chain. Now every different combination needs its own method. The structural knowledge didn't disappear, it just moved. The real solution is to ask why you need that path. Here, to create a scratch file. So tell the object what you need. The chain collapses to a single call, and your method knows nothing about the structure behind it. That's the Law of Demeter. Follow for more clean code principles coming next.

---

## Lesson 04: Hybrids, DTOs and Active Records

### Source
- Post folder: `post_2026-04-08_13-30-48`
- Post date: `2026-04-08 13:30:48`
- Theme folder: `objects-and-data`
- Lesson folder: `04-hybrids-dtos-and-active-records`

### Description
Pick a side, your class can't be both.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Some classes refuse to pick a side. They expose their data through getters and setters, but they also have methods that do real work. This class does both. It lets anyone read and write the price, but it also calculates discounts. So when a subscription comes along with different pricing, the discount logic is trapped inside this class. And when you need new behavior, the data has already leaked. External code uses the getters everywhere. You've made it hard to add functions and it's hard to add types. That's a hybrid. The worst of both worlds. But a pure data structure doesn't have this problem. A DTO has public fields and no behavior. It carries data between your database and your code, and that's all it needs to do. ActiveRecord looks similar. They're data structures with navigational methods like save and delete that map directly to database rows, and that's their job. But the problem starts when developers add business logic. Now the class calculates discounts, and you've got a hybrid again. Half data structure, half object, committed to neither. The fix isn't removing save and delete. It's treating the ActiveRecord as what it is and putting the business rules somewhere else. The pricing logic moves into its own object. The ActiveRecord stays clean, and each class has one clear identity. Know what you're building and commit to it. Objects hide data and expose behavior. Data structures expose data and skip the behavior. And the moment you try to do both, you lose the advantages of each. Follow for more clean code principles coming next.

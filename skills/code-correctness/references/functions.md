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
Massive functions bury business logic under low-level details. Extracting them makes your code document itself.

#cleancode #code #programming #programming

### Hashtags
#cleancode, #code, #programming, #programming

### Transcript
Reading functions shouldn't feel like a mental workout. The problem is, long functions bury your logic under layers of noise. The more a function tries to do, the harder it is to see what's actually happening. That's why the first rule of functions is that they should be small. The second rule? They should be smaller than that. Look at this example. It uploads a file. If it's too large, it splits into chunks and uploads piece by piece. Otherwise, it uploads directly. Let's make it small enough that you don't need me to explain it. First, let's wrap these low-level details behind clear function names. Next, see this loop? It's the heaviest part. Let's move it out, and the complexity moves with it. But that's not all. Blocks inside if, else, while, and so on should be one line long. In this case, through a function call. This achieves two things: your function stays short, and the extracted code gets a name that speaks for itself. Now, your reader understands what the code does without getting bogged down in how it does it. And the function no longer demands effort; it simply tells a story. Follow for more clean code principles coming next.

---

## Lesson 02: Do One Thing

### Source
- Post folder: `post_2026-01-03_14-39-08`
- Post date: `2026-01-03 14:39:08`
- Theme folder: `functions`
- Lesson folder: `02-do-one-thing`

### Description
Every function should be transparently obvious and tell a story that leads the reader naturally to the next step. If your function is divided into sections like "initialization" or "logic," it’s an obvious symptom of doing more than one thing.

#cleancode #programming #code #developers

### Hashtags
#cleancode, #programming, #code, #developers

### Transcript
A function doing multiple things has multiple reasons to change, multiple reasons to break, multiple types of tests to write, and multiple ways to confuse the next developer who reads it. But a function that does one thing? It has one reason to change, one focused test, one clear purpose. It becomes a building block you can trust. So how do we know if a function is doing one thing? Let me show you two ways to find out. First, a function doing one thing cannot be divided into sections. If you can label chunks of your code with different names, each chunk is a separate responsibility. Second, a function is doing more than one thing if you can extract another function from it with a name that is not merely a restatement of its implementation. Take this function. It decides whether to upload a file in multiple parts or as a single upload based on size. But look here, these lines handle the low-level details of multi-part uploading. That's a separate concept we can extract and name meaningfully. Now the function reads more clearly. It makes a decision and delegates the details. But can we extract further? If we pull out the remaining logic, What would we call it? Upload based on size? That's just restating what the code already does. The extraction test fails. This function is now doing exactly one thing. Follow for more clean code principles coming next.

---

## Lesson 03: Level of Abstraction

### Source
- Post folder: `post_2026-01-07_13-34-00`
- Post date: `2026-01-07 13:34:00`
- Theme folder: `functions`
- Lesson folder: `03-level-of-abstraction`

### Description
Mixing high level and low level is always confusing and obscures the code's intent.

### Hashtags
None

### Transcript
Functions are the first line of organization in any program. And just like any organization, they fail when roles get blurred. A CEO's function isn't packing boxes or choosing email fonts. They operate at the highest level. The manager works one step below, breaking big goals into smaller ones, closer to the details, but still abstracting away the specifics. And at the ground level, the specialist handles the real execution, each task focused and distinct. Your code needs that same discipline. It should read like a top-down narrative, descending one layer of abstraction at a time. Take this function that processes an order. It validates stock, calculates the bill, handles payment, and notifies the warehouse. But this function is a micromanager. Should an order processor really know the raw syntax of Stripe's API? Let's delegate. What remains is pure intent. The details are still there, just not here. Each one handled at its appropriate depth. And when you need the details, you dive deeper. Think of every function as a to paragraph. To process an order, we validate stock, calculate the bill, charge the customer, and notify the warehouse. To calculate the bill, we sum the items, apply discounts, and add tax. Each function describes its scope and points to the next. Keep every function at its level, and the whole system stays clear. Follow for more clean code principles coming next.

---

## Lesson 04: Switch Statements

### Source
- Post folder: `post_2026-01-11_10-21-45`
- Post date: `2026-01-11 10:21:45`
- Theme folder: `functions`
- Lesson folder: `04-switch-statements`

### Description
Keep your high-level logic clean: bury the switch.

#cleancode #programmer #code #developers

### Hashtags
#cleancode, #programmer, #code, #developers

### Transcript
By their very nature, switch statements do N things. That's a problem because clean functions should do one thing. Here, we're switching on employee type to calculate pay. But we also have to switch on type for benefits, for scheduling, for reporting, and so on. The same switch copied everywhere. Now imagine adding a new employee type. You'd have to hunt through every function, find every switch, and add a new case to each one. The solution is to use polymorphism. You Create an interface that each employee type implements. The switch gets buried in a factory. It creates the object, nothing more. After creation, switches disappear. You call the function and polymorphism handles the dispatch. The Fulltime class runs its logic, the Contractor class runs its own. Each object already knows what to do. This keeps your functions clean. One call, one responsibility. The way functions should be. Follow for more clean code principles coming next.

---

## Lesson 05: Function Arguments Part One

### Source
- Post folder: `post_2026-01-18_07-03-23`
- Post date: `2026-01-18 07:03:23`
- Theme folder: `functions`
- Lesson folder: `05-function-arguments-part-one`

### Description
Keep your argument count low to reduce mental weight

#programming #coding #code #cleancode

### Hashtags
#programming, #coding, #code, #cleancode

### Transcript
Look at this. Zero arguments. There's nothing to remember, nothing to mess up. This right here is the ideal function call. Add two arguments and things change. Order starts to matter and your test cases multiply to cover the combinations. At five arguments, you've entered chaos. Test cases explode with every addition and each parameter is one more thing developers need to remember when they use your function. Why does this matter? Because arguments carry mental weight. More arguments lead to more confusion, more bugs, and more trips back to the documentation. Here's how to fix it. When arguments pile up, they're actually telling you something. They want to become an object. Group the related ones together, give that grouping a name, and pass the idea instead of the pieces. So remember, zero arguments is ideal. 1 is clear, 2 is acceptable, but 3? That's your signal to wrap them up. Follow for more clean code principles coming next.

---

## Lesson 06: Function Arguments Part Two

### Source
- Post folder: `post_2026-01-21_09-58-55`
- Post date: `2026-01-21 09:58:55`
- Theme folder: `functions`
- Lesson folder: `06-function-arguments-part-two`

### Description
Asking, Transforming and Handling events are the main reasons a function should take a single argument.

#programming #coding #code #cleancode

### Hashtags
#programming, #coding, #code, #cleancode

### Transcript
Let's interrogate this function. What does this boolean mean? True for what? False for what? Looking at this call gives us nothing. We have to dig through the implementation to understand what's happening. Now, booleans aren't always the enemy. Passing true to setVisible, that's data. The true is the actual value you need. But when it controls which code path runs, that's a flag. And flags are a problem because they force one function to do two completely different jobs. But booleans aren't our only suspect. Output arguments break expectations too. Output arguments modify their inputs instead of returning results. But we expect data to flow in through arguments and out through return values. So what does a clean argument look like? Single arguments serve 3 clear purposes. A function might be asking a question. You pass something in and it gives you an answer back. Or a function might be transforming something. You pass in an input and it returns something new. Or a function might be handling an event. Something just happened in your system and the function needs to react to it. When your arguments follow these patterns, your code has nothing to hide. Follow for more clean code principles coming next.

---

## Lesson 07: Function Arguments Part Three

### Source
- Post folder: `post_2026-01-26_12-00-58`
- Post date: `2026-01-26 12:00:58`
- Theme folder: `functions`
- Lesson folder: `07-function-arguments-part-three`

### Description
Not all arguments pairs belong together and triads are difficult but naming can help.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Two arguments aren't always a problem. Some pairs, like coordinates, act as two halves of one idea. They just belong together. But usually, pairs aren't created equal. Here, we have two unrelated concepts forced into the same call. Which one is first? You have to check every time. The fix? Don't pass them as peers. Make one of them the owner. Now the relationship is clear. Now things get much messier with three. Which one is the owner? The expected value. They all look valid. Now look at the parameters. The message comes first? This specific trap catches developers off guard constantly. Triads demand extra caution. Avoid them where you can. But when you can't, ensure the arguments have a rigid, natural ordering that readers already expect. But sometimes clarity isn't about the count. It's about the name. What does this function pass? You can't tell from the call. Add the noun and now it reads like a sentence. The function is the action. The argument is the thing it acts on. You can even use the name to solve ordering problems. Top, right, bottom, left. Encode the order into the name and it becomes its own documentation. Your argument should guide readers. Not confuse them. Make them clear, make them obvious, make them readable. Follow for more clean code principles coming next.

---

## Lesson 08: Side Effects

### Source
- Post folder: `post_2026-01-30_12-33-58`
- Post date: `2026-01-30 12:33:58`
- Theme folder: `functions`
- Lesson folder: `08-side-effects`

### Description
A side effect occurs when a function modifies state outside its own scope or interacts with the outside world

#cleancode #programming #code

### Hashtags
#cleancode, #programming, #code

### Transcript
On the surface, this makes complete sense. If the password matches, starting the session feels like the obvious thing to do. But the function's name tells a different story. It promises to check, nothing more. And when code does more than its name promises, that's when bugs find their way in. What if your user is mid-session with items in their cart, and they decide to change their password? You confirm the current password by calling this function. It works. But it also re-initializes the session. Suddenly their cart is empty, their preferences reset. You just wanted to check something. Instead, you changed everything. Side effects can be even more subtle. Here, the function sets a property on the class. That's still a hidden change. So how do we fix this? One option is to rename it. Now the name is honest. But it's also ugly, and it still does two things. The better approach? Move the side effect out. Let the function do one thing— check the password. Then handle the session separately. Clear name, clear responsibility. Side effects make functions lie. And lies become bugs. Keep it honest. Follow for more clean code principles coming next.

---

## Lesson 09: Command Query Separation

### Source
- Post folder: `post_2026-02-02_11-59-52`
- Post date: `2026-02-02 11:59:52`
- Theme folder: `functions`
- Lesson folder: `09-command-query-separation`

### Description
Your function should either Do something or Answer something, but never both.

#cleancode #code #programming #developers

### Hashtags
#cleancode, #code, #programming, #developers

### Transcript
Look at this condition. We know it sets the attribute value, but what is it actually checking? Is it checking if the update was successful? Or if the attribute already existed? You can't really tell without digging into the implementation. And that's a problem. You might try renaming the function to fix it, but suddenly the name reveals the real issue. This function is doing two jobs. It's commanding an action, setting the attribute. And it's querying the status, checking if it existed. That's a mess. A major code smell. Because it mixes specific actions with questions, you can't safely use it. Calling it just to check something accidentally changes your data. The fix? Split them up. AttributeExists answers the question. SetAttribute performs the action. Now read the code, it flows like a conversation. Does it exist? No? Then set it. Commands change state. Queries return answers. Keep them separate. Follow for more clean code principles coming next.

---

## Lesson 10: Prefer Exceptions

### Source
- Post folder: `post_2026-02-05_14-03-42`
- Post date: `2026-02-05 14:03:42`
- Theme folder: `functions`
- Lesson folder: `10-prefer-exceptions`

### Description
Avoid error codes, use try/catch instead.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
This is how error codes start. One operation, one check. But let me show you where this leads. Add a profile, then an email, and suddenly you're buried in nested checks. That's problem one. But the caller of this function has their own challenge now. When a function returns an error code, the caller can't ignore it. They have to handle it right there, or the error disappears silently. So you end up with another chain of checks at every call site. And those error codes? They usually live in an enum that every file imports. Change it once, and you break half your codebase. So what's the alternative? Use try/catch instead. Your code now reads like a list of steps. No more nesting. No more forcing the caller to handle errors immediately. And no shared enum tying your codebase together. But we're not done yet. Try/catch blocks confuse the structure. Normal processing and error processing are sitting side by side. It's better to extract each into its own function. Now we have clean separation between logic and error handling. That's the principle: prefer exceptions to returning error codes. Your code stays flat, focused, and free of clutter. Follow for more clean code principles coming next.

---

## Lesson 11: Don't Repeat Yourself

### Source
- Post folder: `post_2026-02-08_12-32-57`
- Post date: `2026-02-08 12:32:57`
- Theme folder: `functions`
- Lesson folder: `11-dont-repeat-yourself`

### Description
DRY: Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Duplication may be the root of all evil in software. Think about it. We normalize databases to eliminate redundant data. We use inheritance to concentrate shared logic in base classes. We build components so we can reuse them everywhere. Every innovation since the subroutine has fought the same battle. Write once, not twice. Let me show you why. Check out these two API functions. They look solid, right? Now imagine adding a timeout to 20 of them. Updating them all is hectic, but even worse? If you miss just one, you're left with a silent bug waiting to crash your app. Here's the solution: instead of repeating yourself, extract it. One function handles fetching, error checking, and yes, the timeout. Now getUsers and getPosts just call it with their endpoint. Need to change the timeout? One place, done. This is the DRY principle: Don't Repeat Yourself. Or more precisely, every piece of knowledge must have a single, unambiguous, authoritative representation within a system. One truth, one place. Follow for more clean code principles coming next.

---

## Lesson 12: The Writing Process

### Source
- Post folder: `post_2026-02-09_13-01-05`
- Post date: `2026-02-09 13:01:05`
- Theme folder: `functions`
- Lesson folder: `12-the-writing-process`

### Description
It's okay if your first draft is messy, Just don't leave it that way.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Functions should be small. They should do one thing. They should operate at one level of abstraction. We've discussed these rules. But to be honest, nobody writes clean code on the first try. Writing code is like writing an essay. We get our thoughts down first, messy and disorganized. Nested loops, names that mean nothing, long argument lists, and duplicated code everywhere. And that's completely fine. As long as we have tests covering All of it, we can refactor with confidence. We split functions, find better names, eliminate duplication. Iteration by iteration, the code starts following every rule. So clean code isn't written, it's rewritten. Follow for more clean code principles coming next.

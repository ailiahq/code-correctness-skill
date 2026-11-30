# Comments

Use this reference for comments that are stale, noisy, misleading, apologetic, redundant, visually cluttered, or standing in for a missing refactor.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Introducing Comments
- 02: Explaining Context and Intent
- 03: Warnings and To-Dos
- 04: Professional Standards
- 05: Redundance and Noise
- 06: Misleading and Confusing
- 07: Version Control Versus Code
- 08: Visual Clutter and Formatting
- 09: Poor Communication Style
- 10: The Refactoring Principle

---

## Lesson 01: Introducing Comments

### Source
- Post folder: `post_2026-02-12_15-33-21`
- Post date: `2026-02-12 15:33:21`
- Theme folder: `comments`
- Lesson folder: `01-introducing-comments`

### Description
Code evolves; comments often don't. Code moves, splits and merges, while the comment above it keeps telling the old story: `// User must be 18 or older` survives a change to `>= 21` and then a refactor to `canAccess(user)`. An inaccurate comment is worse than none because it actively deceives, like `// Retry up to 3 times` over a loop that runs four times, or `// True if a is greater than b` over a check that is true when `a < b`. Comments aren't banned; the theme is about telling the ones that help from the ones that hurt: context and intent, warnings and TODOs, legal and public documentation, redundancy and noise, misleading comments, version control, visual clutter, communication style and refactoring instead of commenting.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Comments lie. Not intentionally, but they do. Here's how.

```js
// User must be 18 or older
if (user.age >= 18) {
  showContent();
}
```

Code changes and evolves.

```js
// User must be 18 or older
if (user.age >= 21) {
  showContent();
}
```

It moves, it splits, it merges.

```js
// User must be 18 or older
if (canAccess(user)) {
  showContentForTier(user.tier);
}
```

But comments? They get left behind, still telling the old story while the code writes a new one. An inaccurate comment is worse than no comment at all.

```js
// Retry up to 3 times
for (let i = 0; i <= 3; i++)
// Loop runs 4 times, not 3
```

It doesn't just fail to help, it actively deceives.

```js
// True if a is greater than b
a.compareTo(b) == -1
// True when a < b, not a > b
```

So, should you never write comments? No. But you need to know which ones help and which ones hurt.

---

## Lesson 02: Explaining Context and Intent

### Source
- Post folder: `post_2026-02-13_13-28-45`
- Post date: `2026-02-13 13:28:45`
- Theme folder: `comments`
- Lesson folder: `02-explaining-context-and-intent`

### Description
Code tells you how; good comments tell you why. The best code needs no comment: `// Check if user can edit the document` over `check(user, document)` disappears once the function is named `canEditDocument`. But some things code can never say. A business reason (`// prevents abuse while keeping free tier viable` over `requestCount > 5`) stops a well-meaning developer from "optimizing" the limit away. A translation (`// 3-20 alphanumeric chars` over a regex) saves the reader decoding symbols, and clarifying unintuitive results (`// a < b` above `a.compareTo(b)` returning `-1`) turns math into a statement. Accuracy is everything: a comment that says `a < b` over a comparison of `a` with itself is a trap, so every comment you write is one you must maintain.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
The best code needs no comments.

```js
// Check if user can edit the document
function check(user, document) {
  return user.role === 'admin'
    || document.authorId === user.id;
}
```

But sometimes, there are things your code will never be able to tell you.

```js
function canEditDocument(user, document) {
  return user.role === 'admin'
    || document.authorId === user.id;
}
```

Take this logic here.

```js
if (requestCount > 5)
  return rateLimitError();
```

A new developer might see this limit as a bottleneck and try to optimize it away (on screen the 5 becomes 50). The comment prevents that, explaining it's actually a strict business decision that keeps the free tier viable.

```js
// prevents abuse while
// keeping free tier viable
if (requestCount > 5)
  return rateLimitError();
```

Sometimes, comments save mental energy. Look at this pattern. Instead of forcing us to decipher the symbols, the comment acts as a translator, giving us the rules in plain English.

```js
// 3-20 alphanumeric chars
const usernameRegex =
  /^[a-zA-Z0-9]{3,20}$/;
```

And finally, they can decode the complex.

```js
expect(a.compareTo(b)).toBe(-1);
expect(a.compareTo(a)).toBe(0);
expect(b.compareTo(a)).toBe(1);
```

CompareTo returns are non-intuitive, and we often forget what the numbers actually represent. The comment fixes this by simply translating the math into a readable statement.

```js
// a < b
expect(a.compareTo(b)).toBe(-1);
// a == a
expect(a.compareTo(a)).toBe(0);
// b > a
expect(b.compareTo(a)).toBe(1);
```

But remember, accuracy is everything. If your comment claims A is less than B, but the logic proves they are equal, you aren't helping the reader, you're setting a trap.

```js
// a < b
expect(a.compareTo(a)).toBe(0);
```

So if you write them, you must maintain them.

---

## Lesson 03: Warnings and To-Dos

### Source
- Post folder: `post_2026-02-16_13-41-50`
- Post date: `2026-02-16 13:41:50`
- Theme folder: `comments`
- Lesson folder: `03-warnings-and-to-dos`

### Description
Comments earn their place when they protect code from well-meaning mistakes. A warning says what will go wrong: `// DO NOT UPDATE // AWS Lambda hard limit.` on a size constant, `// WARNING: Takes too long to run. Skip during quick test cycles.` on a slow test, or `// WARNING: Not thread safe. Don't share instances.` on a factory that someone would otherwise "optimize" into a shared, buggy instance. Amplification says this matters more than it looks, such as why an expiry adds one extra day (users west of UTC). A TODO records work that should happen but can't yet, like removing a workaround when a browser bug is fixed; it must track a real reason, not postpone cleanup.

### Hashtags
#code, #cleancode, #programming

### Transcript
Some comments aren't just about explaining code.

```js
// Limit is 5MB
const MAX_SIZE = 5242880;
```

They're about protecting the people who come after you.

```js
// DO NOT UPDATE
// AWS Lambda hard limit.
const MAX_SIZE = 5242880;
```

The most direct way to do that is a warning. Look at this test function.

```js
// WARNING: Takes too long to run.
// Skip during quick test cycles.
function testWithReallyBigFile() {
  writeLinesToFile(10_000_000);
}
```

The name is generic, but the comment makes it clear that this is slow. It warns you to skip it during quick cycles. Or take this date formatter.

```js
// WARNING: Not thread safe.
// Don't share instances.
function getDateFormatter() {
  return new DateFormatter("YYYY-MM-DD");
}
```

A developer might look at this and think, why not optimize this into a shared instance (`return this.dateFormatter;`)? The comment stops them, explaining that optimization causes concurrency bugs. It prevents a cleanup from breaking production. Then there's amplification, comments that say, this matters more than it looks. Here, the code sets an expiry date.

```js
// The +1 prevents early token
// expiry for users west of UTC.
const expiry = Date.now()
  + (days + 1) * 86400000;
```

That +1 looks random, but the comment clarifies the why immediately. It tells us the extra day is needed for users west of UTC to prevent early expiry. Finally, we have to-dos. These are for work that should be done but can't happen yet. Like this Chrome bug workaround.

```js
// TODO: Remove workaround when
// Chrome fixes bug #114883.
element.style.transform =
  'translateZ(0)';
```

The fix is out of your hands for now. That's a valid to-do. Just make sure you're tracking a reason, not just delaying clean code. Good code works today. Good comments ensure it works tomorrow.

---

## Lesson 04: Professional Standards

### Source
- Post folder: `post_2026-02-19_14-02-55`
- Post date: `2026-02-19 14:02:55`
- Theme folder: `comments`
- Lesson folder: `04-professional-standards`

### Description
Your team reads the code; the world reads the docs. Well-written internal code rarely needs comments, but a public API needs documentation so users can rely on it without reading the implementation. Good docs follow one pattern: what it does, what goes in (`@param`), what comes out (`@returns`), what can go wrong (`@throws`) and a usage example. Releasing a library also means compliance: when copyright and license notices are required, refer to a standard license instead of writing a contract, and keep the header at the top of the file where IDEs fold it away.

### Hashtags
#cleancode, #programming, #developer, #code

### Transcript
Your code actually has two audiences: your team, who reads the code, and the world, who reads the documentation. When internal code is written well, it rarely needs comments. But for external users, documentation lets them understand it without having to read the implementation. Good docs follow a simple pattern: what it does, what goes in, what comes out, what can go wrong, and a usage example.

```js
/// @param {string} id
/// @returns {User}
/// @throws {NotFoundError}
function fetchUser(id) {
```

This gives developers everything they need to use your code correctly the first time.

```js
const user =
  fetchUser("usr_123");
```

But documentation is only one part of getting your library ready for the public. The other part is compliance. So when copyrights and licenses are required, refer to a standard license instead of writing a full contract (the header on screen ends with the standard license wording: `// Unless required by applicable law // or agreed to in writing, software`). Keep them at the top of the file where modern IDEs collapse them automatically so they stay out of your way. With proper documentation and legal headers in place, your code is finally ready for the world.

---

## Lesson 05: Redundance and Noise

### Source
- Post folder: `post_2026-02-22_15-12-30`
- Post date: `2026-02-22 15:12:30`
- Theme folder: `comments`
- Lesson folder: `05-redundance-and-noise`

### Description
If the code already says it, the comment is noise. Redundant comments restate the code (`// if there are no items in the cart, return early`, `// throw an error if input is null`); noise comments label the obvious (`// Default constructor`, `// The day of the month` over `dayOfMonth`); and mandated doc comments on every function produce blocks like "Sets the username. @param username - The username. @returns void - Returns nothing". The costs are real: twice the lines to scan, comments that must be updated or turn into lies (`// Check if user is over 18` over `user.age > 21`), and readers who learn to skip comments, so the one that matters goes unread. Respect the reader's time and comment only what the code can't say.

### Hashtags
#cleancode, #code, #programming, #developers

### Transcript
If there are no items in the cart, return early.

```js
// if there are no items in the cart,
// return early
if (cart.items.length == 0) {
  return;
}
```

The comment communicated nothing the code hadn't already. That's a redundant comment, a comment that restates what the code already says.

```js
// throw an error if input is null
if (input == null) {
  throw new Error('input is null');
}
```

It adds words, not understanding. Similarly, noise comments offer nothing of value.

```js
// Default constructor
constructor() {}
```

They restate the obvious, offer no new information, and exist as labels over your code that repeat what the names already tell you.

```js
// The day of the month
let dayOfMonth;
```

And sometimes this clutter is forced on you. Some teams have a rule that that every function must have a doc comment. So developers write comments that exist only to satisfy that rule.

```js
/**
 * Sets the username.
 * @param {string} username
 *   - The username
 * @returns {void}
 *   - Returns nothing
 */
function setUsername(username) {
  this.username = username;
}
```

This clutter adds nothing and serves only to obfuscate the code and create the potential for lies and misdirection. Now, here are the actual consequences. First, it creates clutter. You double the lines you have to scan without adding any understanding. Second, it's maintenance.

```js
// Check if user is over 13
if (user.age > 13) {
  grantAccess();
}
```

Every time you change the code, you have to update a useless comment or risk it becoming a lie.

```js
// Check if user is over 18
if (user.age > 21) {
  grantAccess();
}
```

And third, it creates blindness (`// The name` over `let name;`). When comments say nothing new, developers learn to skip all of them. So when you finally write a comment that actually matters, nobody reads it (the one that matters sits above `const MAX_SIZE = 5242880;`). So the solution is simple. Respect your reader's time. They can read the code. Only interrupt them with a comment when you have something to say that the code can't say for you.

---

## Lesson 06: Misleading and Confusing

### Source
- Post folder: `post_2026-02-25_11-58-23`
- Post date: `2026-02-25 11:58:23`
- Theme folder: `comments`
- Lesson folder: `06-misleading-and-confusing`

### Description
Comments should clarify, not confuse; a technically true comment can still mislead. `// Returns the discount percentage for premium users` is accurate about the `20` but hides that everyone else gets `5`, giving false confidence to stop reading. `// Allow room for the header and padding` over `dataLength * 4 + 12` raises more questions than it answers: which part is the header? And a comment about code you don't control, like `// Defaults to 5000ms.` on a setter that doesn't decide the default, goes stale the moment the default changes elsewhere. Be specific, be obvious and stay local.

### Hashtags
#cleancode, #programming, #code, #developer

### Transcript
A comment doesn't have to be a lie to be dangerous. Sometimes, the worst comments are the ones that are technically true, but practically useless. Here is exactly what I mean. Take this function.

```js
// Returns the discount
// percentage for premium users
function getDiscount(user) {
  if (user.isPremium) return 20;
  return 5;
}
```

The comment tells us it returns the discount for premium users. And sure enough, premium users get 20% (`if (user.isPremium) return 20;`). But if you actually read the implementation, non-premium users get a discount too (`return 5;`). The comment gives you false confidence to stop reading. And a misleading comment is worse than no comment at all. Then there are comments that raise more questions than answers. Take this calculation.

```js
// Allow room for the
// header and padding
const bufferSize
  = dataLength * 4 + 12;
```

It says allow room for the header and padding. Okay, but which part is the header? Is it the times 4? The plus 12? Both? The whole purpose of a comment is to explain code that doesn't explain itself. If this code needs the help of a comment, but the comment needs its own comment to be understood, That's a pity. Finally, never write a comment about code you don't control. Look at this setter.

```js
// Sets the request timeout.
// Defaults to 5000ms.
function setRequestTimeout(timeout) {
  this.timeout = timeout;
}
```

The comment claims a default of 5,000 milliseconds. But this function doesn't decide that default. The default is decided somewhere else entirely. When someone changes that default in the other file, they'll never find this comment. If you write a comment, keep it about the code right next to it. So the rules are simple: be specific, be obvious, and stay local. If a comment forces the reader to guess or go hunting, it's not helping, it's hurting.

---

## Lesson 07: Version Control Versus Code

### Source
- Post folder: `post_2026-03-01_14-16-41`
- Post date: `2026-03-01 14:16:41`
- Theme folder: `comments`
- Lesson folder: `07-version-control-versus-code`

### Description
Commented-out code, attributions and changelogs all belong to version control. Code commented out "in case we need it" spreads until the file is half alive and half dead; delete it, because git has every line you've ever written. An author line like `// Created by John Doe – March 2019` stays long after others have changed the file, and journal comments (`11-Oct-2001: Renamed getUserInfo to getAccount`...) duplicate what `git log` records better. Keep only what runs today in the code; the history is already in your history.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Don't delete that code. What if we need it again? So you comment it out. It starts with one function here, a few lines there, maybe an entire block somewhere else. But now your file is half alive, half dead, like artifacts in a museum. So stop keeping it around. Delete the commented code. All of it. If you need it back, your version control has every line you've ever written. This also means you don't need attributions in your code. Having the author's name at the top seems useful.

```js
// Created by John Doe – March 2019
```

If you have a question, you know who to talk to. But over time, other people make changes, the file evolves, and that name at the top? It stays there forever, long after it's stopped being relevant. The same goes for journal comments, those dated logs of every edit.

```js
// Created by John Doe – March 2019
// Changes (from 11-Oct-2001)
/* 11-Oct-2001: Renamed getUserInfo to getAccount
 * 13-Jan-2002: Added session timeout handling
 * 28-Apr-2002: Removed deprecated auth method
 */
```

Your version control already does that too. Better than any comment ever could.

```text
git log --all
* John Doe       feat: add user authentication flow
* Jane Smith     fix: resolve null check on profile screen
* John Doe       Merge branch 'feature/settings'
* Alice Chen     feat: implement dark mode toggle
* Alice Chen     feat: add notification preferences
* Alice Chen     refactor: extract settings repository
* Bob Martinez   chore: update dependencies to latest
* Jane Smith     fix: handle edge case in form validation
* John Doe       feat: setup project structure
* John Doe       initial commit
```

So please leave the history to git. Your code should only contain what runs today. Everything else is already in your history.

---

## Lesson 08: Visual Clutter and Formatting

### Source
- Post folder: `post_2026-03-04_14-42-45`
- Post date: `2026-03-04 14:42:45`
- Theme folder: `comments`
- Lesson folder: `08-visual-clutter-and-formatting`

### Description
When comments apologize for structure, the structure needs to change. Closing-brace comments like `} // end outer for loop` appear when a function such as `generateReport` nests an `if`, a `for`, a `try`, another `if` and a `while`; they treat the symptom. Small functions that do one thing (`filterValid`, `processItems`, `buildReport`) remove the need. Position markers (`// Authentication ////`, `// Database Queries ////`, `// File Handling ////`) only make a file that does too much look tidy, so split the file instead. Markers are acceptable only where a framework's boilerplate naturally falls into groups, such as view lifecycle, layout and actions, and only when the benefit is clear.

### Hashtags
None

### Transcript
Some comments are apologies for poor code structure. They attempt to compensate for code that has become too large, too complex, or lacks proper modularity.

```js
function generateReport(data) {
  if (data.length > 0) {
    for (let i = 0; i < data.length; i++) {
      try {
        if (data[i].isValid) {
          while (data[i].hasNext()) {
            ...
          } // end while
        } // end if
      } catch (e) {
        ...
      } // end try
    } // end outer for loop
  }
}
```

For example, closing brace comments appear when a function gets so long or deeply nested that you can no longer see where a block ends. Sure, they help you track which brace closes which block (`while (data[i].hasNext())`, `for (let i = 0; ...)`). But these comments are symptoms of the problem, not the solution. The solution is to write clean functions that do one thing.

```js
function generateReport(data) {
  const validItems = filterValid(data);
  const results = processItems(validItems);
  return buildReport(results);
}
```

Do that, and you'll never need a comment to tell you where a block ends. The same applies for position markers. These separators try to organize a file that's doing too much. Authentication here, database queries there, file handling below.

```js
// Authentication //////////////
function login(email, password) { ... }
function logout() { ... }
function resetPassword(email) { ... }

// Database Queries //////////////
function getUsers() { ... }
function getOrders() { ... }
function getPayments() { ... }

// File Handling //////////////
function uploadFile(file, path) { ... }
function deleteFile(fileId) { ... }
function compressImage(image, quality) { ... }
```

But drawing lines between sections doesn't reduce complexity. It just makes the mess look tidy. Now, there are rare cases where a position marker might be acceptable. For example, if a framework requires boilerplate that naturally splits into distinct groups, a marker can help.

```swift
viewDidLoad() { ... }
viewWillAppear() { ... }

setupConstraints() { ... }
addSubviews() { ... }

onTapSubmit() { ... }
onSwipeDelete() { ... }
```

But only when the benefit is clear. Overuse them, and they become the very noise you're trying to fix. So remember, if your comments are apologizing for the code, the code needs to change, not the comments. Clean structure speaks for itself.

---

## Lesson 09: Poor Communication Style

### Source
- Post folder: `post_2026-03-06_12-48-49`
- Post date: `2026-03-06 12:48:49`
- Theme folder: `comments`
- Lesson folder: `09-poor-communication-style`

### Description
Comments should communicate, not confuse; if the team can't read one instantly, rewrite it. Mumbling ("R.J. said this might cause a race condition... not sure if it works for the edge case") leaves the reader with questions, while a clear TODO names the constraint ("Add a timeout check here. Currently, if the server response > 5s, the UI freezes."). Over-sharing turns a one-line `encodeImage` into a history lesson about Dave in 2018, an RFC number and a dead library's memory leak; delete it, the code already says what it does. HTML tags in comments render nicely on a docs site but are noise in the editor and awkward to edit, so write plain text that reads well where the code lives.

### Hashtags
#cleancode, #programming, #code, #development

### Transcript
Some comments technically exist but completely fail at communicating. They mumble, dump irrelevant details, or become unreadable in your editor. For example, look at this comment.

```js
// R.J. said this might cause a race condition if the server is slow.
// I tried to fix it but not sure if it works for the edge case.
// Load the user data
if (user.id) {
  loadData(user.id);
}
```

Who is RJ? Which edge case? And what does "not sure if it works" even mean? If you're unsure, don't mumble about it. Write a clear to-do that explains the actual constraint.

```js
// TODO: Add a timeout check here.
// Currently, if the server
// response > 5s, the UI freezes.
if (user.id) {
  loadData(user.id);
}
```

Now the next developer knows exactly what's wrong and what to look for. But sometimes the problem isn't saying too little. It's saying way too much. This comment is basically a novel for a one-line function.

```js
// This function uses the Base64
// encoding standard defined in
// RFC 4648. It was originally
// written by Dave in 2018 using
// a different library, but we
// switched to this native
// implementation on Aug 12th
// because the old library had a
// memory leak in version 2.1.4.
// This logic creates a string
// representation of binary data.
function encodeImage(data) {
  return Buffer.from(data).toString('base64');
}
```

Dave from 2018, an RFC number, a library bug from a dead dependency. This comment is a history lesson, and none of that helps you today. Just delete it. The code already tells you what it does without any need for a comment. And finally, there's the issue of formatting. Specifically using HTML tags.

```js
// <p>Calculates the <b>final
// price</b> for the cart
// items.</p>
// <p>This method performs the
// following steps:</p>
// <ul>
// <li>Iterates through
// <code>items</code> list.</li>
// <li>Applies <em>seasonal
// discounts</em> if
// applicable.</li>
// <li>Adds tax based on the
// <strong>region code</strong>.
// </li>
// </ul>
function calculateFinalPrice(items) {
```

When rendered on a documentation site, these comments look beautiful. But in your editor, your eyes filter through tags just to read English. And if you need to change a word, you're editing around tags instead of text (on screen, "seasonal" is changed to "holiday" between the tags). The fix is simple: use plain text, which is readable everywhere. A good comment is clear, relevant, and readable Exactly where you write code. Anything else is noise.

---

## Lesson 10: The Refactoring Principle

### Source
- Post folder: `post_2026-03-08_13-18-12`
- Post date: `2026-03-08 13:18:12`
- Theme folder: `comments`
- Lesson folder: `10-the-refactoring-principle`

### Description
Stop commenting what your code does: rename it, extract it, and let it explain itself. Every comment is a second thing to maintain, and it drifts (`// Apply 15% discount` over logic that later returns 20% or 5%). Instead of a comment over a long condition, extract explaining variables (`isBusinessHour`, `isBusinessDay`, `isStoreOpen`) and then a function, `checkIsStoreOpen()`, so the `if` reads as a sentence. Replace `let d; // elapsed time in days` with `elapsedTimeInDays`, and a magic number with a comment (`86400000 // one day`) with a named constant, `ONE_DAY_IN_MS`. Before writing a comment, see whether a refactor says it better.

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Here's the problem with comments.

```js
function getDiscount(total) {
  return total * 0.1;
}
```

Every comment you write is a second thing to maintain.

```js
// Apply 15% discount
function getDiscount(total) {
  return total * 0.15;
}
```

Your code changes, and if you forget to update the comment, it becomes misinformation.

```js
// Apply 15% discount
function getDiscount(total) {
  if (total > 100)
    return total * 0.2
  return total * 0.05
}
```

The better approach: write code that doesn't need explaining. Take this condition, for example. It's complicated, so a comment seems necessary.

```js
// Show banner if the store is currently open
if (currentHour >= OPENING_HOUR
    && currentHour < CLOSING_HOUR
    && currentDay !== SATURDAY
    && currentDay !== SUNDAY
    && !isHoliday) {
  showOpenBanner();
}
```

But instead of describing the logic, let's name it, extract variables that explain each piece.

```js
const isBusinessHour = currentHour >= OPENING_HOUR
  && currentHour < CLOSING_HOUR;
const isBusinessDay = currentDay !== SATURDAY
  && currentDay !== SUNDAY
  && !isHoliday;
const isStoreOpen = isBusinessHour && isBusinessDay;
```

Now the logic reads like plain English. No comment needed. But we can go Further, this entire block of logic is answering one question. Instead of dropping a comment above it, extract it into a function.

```js
function checkIsStoreOpen() {
  const isBusinessHour = currentHour >= OPENING_HOUR
    && currentHour < CLOSING_HOUR;
  const isBusinessDay = currentDay !== SATURDAY
    && currentDay !== SUNDAY
    && !isHoliday;
  const isStoreOpen = isBusinessHour && isBusinessDay;
  return isStoreOpen;
}

if (checkIsStoreOpen()) {
  showOpenBanner();
}
```

Now the code reads like a sentence. This applies to variables too. This name tells you nothing, leaving the comment to fill the gap.

```js
let d; // elapsed time in days
```

A well-chosen name eliminates that gap entirely.

```js
let elapsedTimeInDays;
```

And then there are magic numbers. A raw number in your code rarely explains its purpose. So naturally you add a comment.

```js
// Set timeout for one day
setTimeout(logoutUser, 86400000);
```

But a well-named constant does a better job. It ties the meaning directly to the value permanently.

```js
const ONE_DAY_IN_MS = 86400000;
setTimeout(logoutUser, ONE_DAY_IN_MS);
```

So the next time you're tempted to write a comment, take a pause and see if you can refactor instead. Clean code should always speak for itself.

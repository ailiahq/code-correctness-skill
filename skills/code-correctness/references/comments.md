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
Code evolves, comments may not.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Comments lie. Not intentionally, but they do. Here's how. Code changes and evolves. It moves, it splits, it merges. But comments? They get left behind, still telling the old story while the code writes a new one. An inaccurate comment is worse than no comment at all. It doesn't just fail to help, it actively deceives. So, should you never write comments? No. But you need to know which ones help and which ones hurt. That's what's coming next. Follow for the clean code principles coming next.

---

## Lesson 02: Explaining Context and Intent

### Source
- Post folder: `post_2026-02-13_13-28-45`
- Post date: `2026-02-13 13:28:45`
- Theme folder: `comments`
- Lesson folder: `02-explaining-context-and-intent`

### Description
Good comments: Codes tell you how. Comments tell you why!

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
The best code needs no comments. But sometimes, there are things your code will never be able to tell you. Take this logic here. A new developer might see this limit as a bottleneck and try to optimize it away. The comment prevents that, explaining it's actually a strict business decision that keeps the free tier viable. Sometimes, comments save mental energy. Look at this pattern. Instead of forcing us to decipher the symbols, the comment acts as a translator, giving us the rules in plain English. And finally, they can decode the complex. CompareTo returns are non-intuitive, and we often forget what the numbers actually represent. The comment fixes this by simply translating the math into a readable statement. But remember, accuracy is everything. If your comment claims A is less than B, but the logic proves they are equal, you aren't helping the reader, you're setting a trap. So if you write them, you must maintain them. Follow for more clean code principles coming next.

---

## Lesson 03: Warnings and To-Dos

### Source
- Post folder: `post_2026-02-16_13-41-50`
- Post date: `2026-02-16 13:41:50`
- Theme folder: `comments`
- Lesson folder: `03-warnings-and-to-dos`

### Description
Comments are good when they protect code from well-meaning mistakes
#code #cleancode #programming

### Hashtags
#code, #cleancode, #programming

### Transcript
Some comments aren't just about explaining code. They're about protecting the people who come after you. The most direct way to do that is a warning. Look at this test function. The name is generic, but the comment makes it clear that this is slow. It warns you to skip it during quick cycles. Or take this date formatter. A developer might look at this and think, why not optimize this into a shared instance? The comment stops them, explaining that optimization causes concurrency bugs. It prevents a cleanup from breaking production. Then there's amplification, comments that say, this matters more than it looks. Here, the code sets an expiry date. That +1 looks random, but the comment clarifies the why immediately. It tells us the extra day is needed for users west of UTC to prevent early expiry. Finally, we have to-dos. These are for work that should be done but can't happen yet. Like this Chrome bug workaround. The fix is out of your hands for now. That's a valid to-do. Just make sure you're tracking a reason, not just delaying clean code. Good code works today. Good comments ensure it works tomorrow. Follow for more clean code principles coming next.

---

## Lesson 04: Professional Standards

### Source
- Post folder: `post_2026-02-19_14-02-55`
- Post date: `2026-02-19 14:02:55`
- Theme folder: `comments`
- Lesson folder: `04-professional-standards`

### Description
Your team reads the code. The world reads the docs.

#cleancode #programming #developer #code

### Hashtags
#cleancode, #programming, #developer, #code

### Transcript
Your code actually has two audiences: your team, who reads the code, and the world, who reads the documentation. When internal code is written well, it rarely needs comments. But for external users, documentation lets them understand it without having to read the implementation. Good docs follow a simple pattern: what it does, what goes in, what comes out, what can go wrong, and a usage example. This gives developers everything they need to use your code correctly the first time. But documentation is only one part of getting your library ready for the public. The other part is compliance. So when copyrights and licenses are required, refer to a standard license instead of writing a full contract. Keep them at the top of the file where modern IDEs collapse them automatically so they stay out of your way. With proper documentation and legal headers in place, your code is finally ready for the world. Follow for more clean code principles coming next.

---

## Lesson 05: Redundance and Noise

### Source
- Post folder: `post_2026-02-22_15-12-30`
- Post date: `2026-02-22 15:12:30`
- Theme folder: `comments`
- Lesson folder: `05-redundance-and-noise`

### Description
If the code already says it, the comment is noise.

#cleancode #code #programming #developers

### Hashtags
#cleancode, #code, #programming, #developers

### Transcript
If there are no items in the cart, return early. The comment communicated nothing the code hadn't already. That's a redundant comment, a comment that restates what the code already says. It adds words, not understanding. Similarly, noise comments offer nothing of value. They restate the obvious, offer no new information, and exist as labels over your code that repeat what the names already tell you. And sometimes this clutter is forced on you. Some teams have a rule that that every function must have a doc comment. So developers write comments that exist only to satisfy that rule. This clutter adds nothing and serves only to obfuscate the code and create the potential for lies and misdirection. Now, here are the actual consequences. First, it creates clutter. You double the lines you have to scan without adding any understanding. Second, it's maintenance. Every time you change the code, you have to update a useless comment or risk it becoming a lie. And third, it creates blindness. When comments say nothing new, developers learn to skip all of them. So when you finally write a comment that actually matters, nobody reads it. So the solution is simple. Respect your reader's time. They can read the code. Only interrupt them with a comment when you have something to say that the code can't say for you. Follow for more clean code principles coming next.

---

## Lesson 06: Misleading and Confusing

### Source
- Post folder: `post_2026-02-25_11-58-23`
- Post date: `2026-02-25 11:58:23`
- Theme folder: `comments`
- Lesson folder: `06-misleading-and-confusing`

### Description
Comments should clarify, not confuse.

#cleancode #programming #code #developer

### Hashtags
#cleancode, #programming, #code, #developer

### Transcript
A comment doesn't have to be a lie to be dangerous. Sometimes, the worst comments are the ones that are technically true, but practically useless. Here is exactly what I mean. Take this function. The comment tells us it returns the discount for premium users. And sure enough, premium users get 20%. But if you actually read the implementation, non-premium users get a discount too. The comment gives you false confidence to stop reading. And a misleading comment is worse than no comment at all. Then there are comments that raise more questions than answers. Take this calculation. It says allow room for the header and padding. Okay, but which part is the header? Is it the times 4? The plus 12? Both? The whole purpose of a comment is to explain code that doesn't explain itself. If this code needs the help of a comment, but the comment needs its own comment to be understood, That's a pity. Finally, never write a comment about code you don't control. Look at this setter. The comment claims a default of 5,000 milliseconds. But this function doesn't decide that default. The default is decided somewhere else entirely. When someone changes that default in the other file, they'll never find this comment. If you write a comment, keep it about the code right next to it. So the rules are simple: be specific, be obvious, and stay local. If a comment forces the reader to guess or go hunting, it's not helping, it's hurting. Follow for more clean code principles coming next.

---

## Lesson 07: Version Control Versus Code

### Source
- Post folder: `post_2026-03-01_14-16-41`
- Post date: `2026-03-01 14:16:41`
- Theme folder: `comments`
- Lesson folder: `07-version-control-versus-code`

### Description
Commented code, attributions, changelogs — git handles all of it.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Don't delete that code. What if we need it again? So you comment it out. It starts with one function here, a few lines there, maybe an entire block somewhere else. But now your file is half alive, half dead, like artifacts in a museum. So stop keeping it around. Delete the commented code. All of it. If you need it back, your version control has every line you've ever written. This also means you don't need attributions in your code. Having the author's name at the top seems useful. If you have a question, you know who to talk to. But over time, other people make changes, the file evolves, and that name at the top? It stays there forever, long after it's stopped being relevant. The same goes for journal comments, those dated logs of every edit. Your version control already does that too. Better than any comment ever could. So please leave the history to git. Your code should only contain what runs today. Everything else is already in your history. Follow for more clean code principles coming next.

---

## Lesson 08: Visual Clutter and Formatting

### Source
- Post folder: `post_2026-03-04_14-42-45`
- Post date: `2026-03-04 14:42:45`
- Theme folder: `comments`
- Lesson folder: `08-visual-clutter-and-formatting`

### Description
When comments apologize for structure, the structure needs to change.

### Hashtags
None

### Transcript
Some comments are apologies for poor code structure. They attempt to compensate for code that has become too large, too complex, or lacks proper modularity. For example, closing brace comments appear when a function gets so long or deeply nested that you can no longer see where a block ends. Sure, they help you track which brace closes which block. But these comments are symptoms of the problem, not the solution. The solution is to write clean functions that do one thing. Do that, and you'll never need a comment to tell you where a block ends. The same applies for position markers. These separators try to organize a file that's doing too much. Authentication here, database queries there, file handling below. But drawing lines between sections doesn't reduce complexity. It just makes the mess look tidy. Now, there are rare cases where a position marker might be acceptable. For example, if a framework requires boilerplate that naturally splits into distinct groups, a marker can help. But only when the benefit is clear. Overuse them, and they become the very noise you're trying to fix. So remember, if your comments are apologizing for the code, the code needs to change, not the comments. Clean structure speaks for itself. Follow for more clean code principles coming next.

---

## Lesson 09: Poor Communication Style

### Source
- Post folder: `post_2026-03-06_12-48-49`
- Post date: `2026-03-06 12:48:49`
- Theme folder: `comments`
- Lesson folder: `09-poor-communication-style`

### Description
Comments should communicate, not confuse. If your team can't read it instantly, rewrite it.

#cleancode #programming #code #development

### Hashtags
#cleancode, #programming, #code, #development

### Transcript
Some comments technically exist but completely fail at communicating. They mumble, dump irrelevant details, or become unreadable in your editor. For example, look at this comment. Who is RJ? Which edge case? And what does "not sure if it works" even mean? If you're unsure, don't mumble about it. Write a clear to-do that explains the actual constraint. Now the next developer knows exactly what's wrong and what to look for. But sometimes the problem isn't It's saying way too much. This comment is basically a novel for a one-line function. Dave from 2018, an RFC number, a library bug from a dead dependency. This comment is a history lesson, and none of that helps you today. Just delete it. The code already tells you what it does without any need for a comment. And finally, there's the issue of formatting. Specifically using HTML tags. When rendered on a documentation site, these comments look beautiful. But in your editor, your eyes filter through tags just to read English. And if you need to change a word, you're editing around tags instead of text. The fix is simple: use plain text, which is readable everywhere. A good comment is clear, relevant, and readable Exactly where you write code. Anything else is noise. Follow for more clean code principles coming next.

---

## Lesson 10: The Refactoring Principle

### Source
- Post folder: `post_2026-03-08_13-18-12`
- Post date: `2026-03-08 13:18:12`
- Theme folder: `comments`
- Lesson folder: `10-the-refactoring-principle`

### Description
Stop commenting what your code does. Rename it, extract it, and let it explain itself.

#cleancode #code #programming #developer

### Hashtags
#cleancode, #code, #programming, #developer

### Transcript
Here's the problem with comments. Every comment you write is a second thing to maintain. Your code changes, and if you forget to update the comment, it becomes misinformation. The better approach: write code that doesn't need explaining. Take this condition, for example. It's complicated, so a comment seems necessary. But instead of describing the logic, let's name it, extract variables that explain each piece. Now the logic reads like plain English. No comment needed. But we can go Further, this entire block of logic is answering one question. Instead of dropping a comment above it, extract it into a function. Now the code reads like a sentence. This applies to variables too. This name tells you nothing, leaving the comment to fill the gap. A well-chosen name eliminates that gap entirely. And then there are magic numbers. A raw number in your code rarely explains its purpose. So naturally you add a comment. But a well-named constant does a better job. It ties the meaning directly to the value permanently. So the next time you're tempted to write a comment, take a pause and see if you can refactor instead. Clean code should always speak for itself. Follow for more clean code principles coming next.

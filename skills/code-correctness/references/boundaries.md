# Boundaries

Use this reference when third-party code spreads through the application or the application needs wrappers, owned interfaces, and adapters at external boundaries.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Wrap Third-Party Code
- 02: The Adapter Pattern

---

## Lesson 01: Wrap Third-Party Code

### Source
- Post folder: `post_2026-08-07_12-46-56`
- Post date: `2026-08-07 12:46:56`
- Theme folder: `boundaries`
- Lesson folder: `01-wrap-third-party-code`

### Description
You can't stop a library from changing but you can decide how much of your code it touches.

#cleancode #code #programming

### Hashtags
#cleancode, #code, #programming

### Transcript
There's nothing wrong with this checkout function. It imports the payment SDK and calls it right where the charge happens, exactly like the docs show. So the rest of your codebase did the same thing, everywhere. One search and you can see how deep it reaches into your code. And it all works, until there's a breaking change from the SDK. The new major version removes the old charge call and the build breaks everywhere it was used. You can't stop a library from changing, but what you control is how much of your your code calls it directly. Fixing every broken file would work, but only until the next change. So instead, you wrap the SDK in one small class that does what your app actually needs—charge an order, refund a payment—and the SDK's details stay hidden inside it. So checkout calls your class instead, in words your app owns. When the SDK has a breaking change again, only the wrapper needs to be updated and nothing else in your codebase needs to change. Every third-party library sits at a boundary. Wrap it and you depend on code you own, not code you don't. Follow for more clean code principles coming next.

---

## Lesson 02: The Adapter Pattern

### Source
- Post folder: `post_2026-08-09_12-06-50`
- Post date: `2026-08-09 12:06:50`
- Theme folder: `boundaries`
- Lesson folder: `02-the-adapter-pattern`

### Description
Translate at the border, not in the conversation.

#cleancode #programming #development

### Hashtags
#cleancode, #programming, #development

### Transcript
Sometimes the piece your code needs isn't ready yet. Maybe because the team responsible hasn't built it, or they haven't finalized the library. Instead of stopping your work, you can write the interface you wish you had. Its shape comes directly from what your own code needs. In this case, you provide the amount and card details, then expect a receipt back. Checkout takes it as an argument, and now you can write the real call, even though nothing behind it exists yet. It only has to implement that interface, so a fake that approves every charge is enough for now. The tests pass, and they're testing your logic, not theirs. Once the provider is picked, you can finally build against the real thing. But it may look nothing like the interface you wrote. Here it wants cents instead of dollars, and a token instead of the card. That mismatch has to be resolved somewhere, and the one place it must not spread is into the code you've already finished. So it all goes into one new class instead, an adapter that implements your interface and calls theirs. An adapter is really just a translator, taking what your code says and repeating it the way the provider needs to hear it. Now, if you look back at Checkout, not a single line of it has changed. Write the interface you need, build against it today, and let one adapter connect it to whatever finally ships. Follow for more clean code principles coming next.

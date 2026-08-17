# Error Handling

Use this reference for return codes, exception contracts, third-party exception types, special cases, expected alternatives, and defensive null handling.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Exceptions Over Return Codes
- 02: Write Try-Catch First
- 03: Wrap Third-Party APIs
- 04: The Special Case Pattern
- 05: The Null Problem

---

## Lesson 01: Exceptions Over Return Codes

### Source
- Post folder: `post_2026-04-12_13-50-31`
- Post date: `2026-04-12 13:50:31`
- Theme folder: `error-handling`
- Lesson folder: `01-exceptions-over-return-codes`

### Description
Use exceptions, not return codes. Let your algorithm breathe.

### Hashtags
None

### Transcript
What does this function do? Take a moment. Somewhere inside the nesting, there's an answer, a sequence of steps that is the function. But the error handling wraps every step so tightly that the algorithm disappears. You're reading two things at once: what happens when it works and what happens when it doesn't. Your eyes jump between the logic and the failure branches, trying to hold both in your head. And every new step makes it worse. Another check, another level of nesting, another else branch. Branch, pushing the real work further from view. That's the real cost of return codes. They force two concerns into one structure, and neither one is readable on its own. Now look at this. Same function with exceptions. The error handling moves to one place, and the algorithm stands on its own. Verify the session, resolve the channel, moderate the content, broadcast to members. Four steps. That's what the function does. You couldn't see it before because every step was wrapped in a check, and every check push the next step deeper. With exceptions, each concern is independent. The algorithm doesn't know about error handling. The error handling doesn't know about the algorithm. You can read either one without the other getting in the way. When two concerns share one function, separate them. Let the algorithm be an algorithm, and let the errors be errors. Follow for more clean code principles coming next.

---

## Lesson 02: Write Try-Catch First

### Source
- Post folder: `post_2026-04-22_12-39-30`
- Post date: `2026-04-22 12:39:30`
- Theme folder: `error-handling`
- Lesson folder: `02-write-try-catch-first`

### Description
Define the contract before you write the logic.

#code #cleancode #programming #developer

### Hashtags
#code, #cleancode, #programming, #developer

### Transcript
Write your try-catch-finally first when you expect the logic to throw an exception, even before writing the logic. Take this withdraw function. The whole codebase runs fine as long as this function runs fine. But the moment it breaks, everything that depends on it breaks with it. Now, we could wrap the logic in error handling here, but let's try a different approach. Start with the try-catch-finally. We start by writing a test for the failure we expect. Let's say when something goes wrong here, this function should throw transaction failed. Our test fails since the function doesn't throw any error. So in the catch, we translate anything that gets thrown into transaction failed. Inside the try, we fetch an invalid account, and the test passes. Every caller now knows this function can throw transaction failed. The try-catch is the contract, stating what the function handles and what the caller should expect. And the tests that were breaking across the codebase go green, because every caller knows what to expect from this function and handles it. And from here, anything we add inside the try stays inside the contract. So write it first. Define the contract before the logic, and whatever you add after stays contained. No other part of the system breaks with it. Follow for more clean code principles coming next.

---

## Lesson 03: Wrap Third-Party APIs

### Source
- Post folder: `post_2026-06-22_16-06-04`
- Post date: `2026-06-22 16:06:04`
- Theme folder: `error-handling`
- Lesson folder: `03-wrap-third-party-apis`

### Description
Stop catching a library's exceptions directly. Wrap third party APIs and design stays yours.

#cleancode #programming #development

### Hashtags
#cleancode, #programming, #development

### Transcript
Exception types are part of your code's design. But if you're catching a library's exceptions directly, you've inherited the library's shape as your own. Look at this catch block. 3 exception types from the library, but the code handles all 3 the same way. These aren't distinctions your code needs, they're distinctions the library has. Direct dependency on a library's structure is the problem. Your codebase shouldn't be tightly coupled to it. Your code should have a structure you chose. But you can't change the library. So how do you get there? Put a class in between. The wrapper holds the library. It knows the library's exception types and translates them into whatever your system actually needs. Maybe that's one exception. Maybe it's a different split entirely. Either way, the types your code catches are types you defined. From there, everything gets cleaner. The wrapper is the library's connector to your code. It also makes the library swappable. Want to replace S3 with Google Cloud Storage? Only the wrapper needs to be updated. Everything else in your system uses the same API your wrapper defined and catches the same StorageFailureException. Exception types are part of your code's design. They should belong to you, not to whichever library you happened to install. Wrap third party APIs and design becomes a decision again. Follow for more clean code principles coming next.

---

## Lesson 04: The Special Case Pattern

### Source
- Post folder: `post_2026-06-29_13-02-45`
- Post date: `2026-06-29 13:02:45`
- Theme folder: `error-handling`
- Lesson folder: `04-the-special-case-pattern`

### Description
Stop using "catch" as an "if".

#cleancode #programming #development #coding

### Hashtags
#cleancode, #programming, #development, #coding

### Transcript
This code calculates tax for an order. It looks up the rule for the order's region, applies it to the subtotal, and adds the result to the total. When no rule matches the region, the lookup throws an exception, and the catch block handles it by using the standard rate instead. But if we look at the actual flow, the catch is acting as a condition rather than an edge case. The calculation can go two ways, both normal, both producing tax. The exception isn't catching something that broke. It's catching one of the two regular paths the logic expects to take. So this shouldn't be an exception. And there's a better way to handle that. If we review this function, it returns a rule for known regions and throws when none matches. We make a tax rule for the default tax, same shape as the regional rules. Then in the lookup, we return that instead of throwing an exception. Now the lookup never fails and the caller doesn't need exception handling anymore. The existing flow that we had, it now becomes simpler. It's just one path, with no exception. Exceptions are for what actually breaks, not for branches the code already plans for. Follow for more clean code principles coming next.

---

## Lesson 05: The Null Problem

### Source
- Post folder: `post_2026-07-09_12-14-38`
- Post date: `2026-07-09 12:14:38`
- Theme folder: `error-handling`
- Lesson folder: `05-the-null-problem`

### Description
Don't guard against null. Stop returning it.

#cleancode #code #programming #development

### Hashtags
#cleancode, #code, #programming, #development

### Transcript
When a method returns null, every caller has to guard against it. This is why this code looks like a pyramid where each level checks the result of the call below. A missed check anywhere becomes a null pointer exception at runtime, usually caught far from where the problem started. This is the kind of code we want to avoid, and the fix isn't writing more checks. It's having fewer methods return null in the first place. We can't eliminate every one, but we can fix most. Take #getorders. When there are no orders, returning an empty list works just as well, since iterating an empty list does nothing, which is exactly what "no orders" should mean. The outer check is no longer needed. Same idea for the discount. Returning 0 when there isn't one means subtracting 0 does nothing, so the result stays the same. The inner check disappears too, and the pyramid flattens to a single loop. This works when the absence has a sensible value, where no orders is an empty list and no discount is 0. But null isn't always wrong. Sometimes null is the answer. The signed-in user might be null, and the caller checks that as part of the logic, not as a defense. What's left are the edge cases where something has actually gone wrong and returning null fails silently. Throw an exception instead. An exception names the cause and points to where it broke, so you can trace it and handle it at the right level. Follow for more clean code principles coming next.

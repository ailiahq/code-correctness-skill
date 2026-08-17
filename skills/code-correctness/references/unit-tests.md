# Unit Tests

Use this reference for TDD sequencing, test cleanliness, change safety, and readable setup-action-outcome structure.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: The Three Laws of TDD
- 02: Keep Your Tests Clean
- 03: Tests Enable the -ilities
- 04: Writing Clean Tests

---

## Lesson 01: The Three Laws of TDD

### Source
- Post folder: `post_2026-08-11_12-12-21`
- Post date: `2026-08-11 12:12:21`
- Theme folder: `unit-tests`
- Lesson folder: `01-the-three-laws-of-tdd`

### Description
Stop writing code your tests didn't ask for.

#cleancode #programming #development

### Hashtags
#cleancode, #programming, #development

### Transcript
We usually write the code first and add tests later, if we add them at all. But in Test Driven Development, you don't get to write production code until you have a test that fails. And you write just enough of that test to fail, and then you stop. Then you write just enough production code to pass that test, and no more. That's a lot of stopping, but it's why your tests always stay one step ahead of your code. Say the job is to work out whether someone is allowed to edit a post. So you start with the test, and it calls a function even if nobody has written that yet. It doesn't even compile, and that already counts as failing. So you stop writing the test and write the smallest thing that makes it pass, and that's enough. It says yes to everyone, which looks like cheating until the second test arrives. That one asks about someone who is not the author, and yes is the wrong answer. So again, you write just enough production code to pass it. Every line of production code exists because a test asked for it. So your code is always covered by tests, even before it's written. Follow for more clean code principles coming next.

---

## Lesson 02: Keep Your Tests Clean

### Source
- Post folder: `post_2026-08-14_12-23-27`
- Post date: `2026-08-14 12:23:27`
- Theme folder: `unit-tests`
- Lesson folder: `02-keep-your-tests-clean`

### Description
Hold your test to production's standard, or production will sink to theirs.

### Hashtags
None

### Transcript
Tests don't ship, so they don't have to be clean. That sounds reasonable. But every new feature starts here. You are in this code first, before production. So a change that should be small stops being small. You spend more time keeping the tests working than building the feature. Then a test breaks, and it is too tangled to tell you what it wanted, so you skip it. Do that enough times, and most of your tests are skipped. Every skip for the same reason: they stopped being readable. But behavior changes changes, and then the test has to change with it. But a test you can read is a test you can update. So write clean tests. You are the reader here, every single day. Follow for more clean code principles coming next.

---

## Lesson 03: Tests Enable the -ilities

### Source
- Post folder: `post_2026-08-15_14-15-15`
- Post date: `2026-08-15 14:15:15`
- Theme folder: `unit-tests`
- Lesson folder: `03-tests-enable-the-ilities`

### Description
Stop guarding code you're afraid of. Write the tests that make you willing to change it

### Hashtags
None

### Transcript
If it works, don't touch it. We have all said that one. Not because it is good code, half the time it is a mess and we know it, but it works, and if we break something in there, we might not find out. Unless we have tests that are checking the behaviour. Then how that behaviour is implemented is up to us. If it is slow, we can replace it with a completely different approach. And if it breaks something, a failing test says so, and says exactly what. So we fix what it pointed at, and the behaviour is back to what it was. Ours. And it does not have to be about speed. If it is just hard to read, we can clean it up the same way. Tests are what keep code flexible, maintainable, and reusable. Not by proving it is right, but by making it something we are still willing to change. Follow for more clean code principles coming next.

---

## Lesson 04: Writing Clean Tests

### Source
- Post folder: `post_2026-08-17_14-04-24`
- Post date: `2026-08-17 14:04:24`
- Theme folder: `unit-tests`
- Lesson folder: `04-writing-clean-tests`

### Description
Build the world, run the action, check the result.

### Hashtags
None

### Transcript
You can read this entire test and still have no idea what it actually checks. These 3 lines are the claim. Everything else is just the boilerplate it took to get there. A readable test breaks down into 3 distinct parts. You build the world it needs, you run the action once, and you check what came back. Each part should describe what it does, not how it does it. Let's look at another test. Here, we're building the world this test needs. The problem is this shows how that world was assembled rather than what state we actually care about. Instead, we rewrite the setup as clear facts about the world, not mechanical steps to create it. Below that setup, the test runs its action. We move the extra construction out so the focus stays entirely on the core action. Finally, we check the outcome. This line is just unpacking the result. When really this section should only contain the final claim. Now it reads clearly: Given today is January 2026 and a card expiring December 2020, validate the card and expect it rejected as expired. The setup logic we pulled out now serves the whole suite instead of cluttering a single test. Follow for more clean code principles coming next.

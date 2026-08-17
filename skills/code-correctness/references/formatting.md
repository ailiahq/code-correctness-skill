# Formatting

Use this reference for file reading flow, visual grouping, declaration placement, and structural readability within a source file.

Read this complete theme reference when the root skill selects it, then center the response on the few lessons that best explain the code in front of you.

## Lesson index

- 01: Code Reading Flow
- 02: Visual Code Layout
- 03: Placement and Rules

---

## Lesson 01: Code Reading Flow

### Source
- Post folder: `post_2026-03-10_13-49-31`
- Post date: `2026-03-10 13:49:31`
- Theme folder: `formatting`
- Lesson folder: `01-code-reading-flow`

### Description
Highest-level function at the top, every definition below its caller, and related functions grouped by purpose.

### Hashtags
None

### Transcript
Your source file should read like a newspaper. The headline tells you what happened, and in your code, that headline is your highest-level function. Place it at the top of your file. In 3 lines, any developer knows what this code does. Fetch data, build a report, save it. That's your headline. And just like a newspaper, the next detail should sit right below where it's mentioned. Place every function just below its caller, so the code reads in a natural downward flow, from high high-level concepts down to low-level details. Look at how fetch user data, build report, and save report are defined in the same order they were called. This builds trust with every reader. When they see a function call, they know its definition is coming right below. But there's another reason to keep functions close. Not because one calls the other, but because they serve a similar purpose. Look at format_date and format_score. They both format values and share a naming pattern. Clean code calls this conceptual affinity. Group them together and your file naturally organizes into layers. The big picture at the top, supporting functions flowing downward in call order, and shared utilities grouped by purpose at the bottom. That's how your code reads like a newspaper. Follow for more clean code principles coming next.

---

## Lesson 02: Visual Code Layout

### Source
- Post folder: `post_2026-03-14_12-51-51`
- Post date: `2026-03-14 12:51:51`
- Theme folder: `formatting`
- Lesson folder: `02-visual-code-layout`

### Description
The simplest formatting rules do the most heavy lifting.

#cleancode #code #programming #development

### Hashtags
#cleancode, #code, #programming, #development

### Transcript
This is a well-written code. The names reveal intent. The methods are focused. Yet it's still hard to read. All because there's no vertical spacing. As soon as we add that spacing, every blank line tells you: new concept starts here. You scan instead of reading every line. Navigate to any section in a glance. The mental effort drops because your brain processes groups far more easily than a wall of text. But spacing works both ways. If blank lines separate concepts, then related lines should stay vertically dense. Take this block of code. Spacing everywhere disconnects related code. Spacing nowhere makes it all look the same. Both are equally hard to scan. Instead, let density show what belongs together. Data extraction at the top, business logic in the middle, and the result at the end. 3 distinct groups, each with a single clear purpose. With our blocks defined, there's just one more layer of structure to add: proper indentation. Where each scope level gets its own indent, and your code becomes a visual hierarchy you can navigate at a glance. Good formatting means your code speaks before it's read. Follow for more clean code principles coming next.

---

## Lesson 03: Placement and Rules

### Source
- Post folder: `post_2026-03-17_13-56-44`
- Post date: `2026-03-17 13:56:44`
- Theme folder: `formatting`
- Lesson folder: `03-placement-and-rules`

### Description
Declare variables close to their usage. Group class properties in one place. Let the team decide the rest.

#cleancode #code #programming #development

### Hashtags
#cleancode, #code, #programming, #development

### Transcript
Every variable declared too early is baggage your brain carries until it's finally used. For example, these two variables are declared right at the top, but skipped_log is only used inside a nested block, and report isn't needed until the last few lines. When reading this code, we carry these variables in our mental stack throughout the function just to use them in two small places. So why not just move them there? #skippedLog moves inside its block, and #report moves right where it's used. Now you only encounter a variable when you need it. If this works for local variables, should it work for class properties too? For example, this validator is declared right above the function where it's used. Seems logical. But it's a class property for a reason, most likely because other functions rely on it too. And sure enough, export users uses the same validator right here. By design, class properties are shared. Placing them near one function only makes them harder to find for the rest. Instead, keep them in one designated place. Some languages place them at the bottom, but most prefer the top of the class. What matters is which standard the team decides to follow. And this applies to everything. Do your braces go on the same line or the next? Are these tabs or spaces? Does the team use single quotes or double? These are team decisions. The result is a codebase where formatting never gets in the way of understanding. Follow for more clean code principles coming next.

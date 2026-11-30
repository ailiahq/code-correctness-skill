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
A source file should read like a newspaper: the headline first, details below. Put the highest-level function at the top, so three lines of `processUserReport` (fetch data, build a report, save it) tell any reader what the file does. Place every function just below its caller and in the order it is called (`fetchUserData`, `buildReport`, `saveReport`), so the code flows downward from concepts to details and readers trust that a definition follows its call. Keep functions with conceptual affinity together even when neither calls the other, such as `formatDate` and `formatScore`, which share a purpose and a naming pattern. The file then falls into layers: the big picture at the top, supporting functions in call order, and shared utilities grouped by purpose at the bottom.

### Hashtags
None

### Transcript
Your source file should read like a newspaper (on screen: "The Daily Compiler", headline "Unreadable code costs company millions"). The headline tells you what happened, and in your code, that headline is your highest-level function. Place it at the top of your file.

```js
function processUserReport(userId) {
  let rawData = fetchUserData(userId);
  let report = buildReport(rawData);
  saveReport(report);
}
```

In 3 lines, any developer knows what this code does. Fetch data, build a report, save it. That's your headline. And just like a newspaper, the next detail should sit right below where it's mentioned. Place every function just below its caller, so the code reads in a natural downward flow, from high-level concepts down to low-level details.

```js
function processUserReport(userId) {
  let rawData = fetchUserData(userId);
  let report = buildReport(rawData);
  saveReport(report);
}

function fetchUserData(userId) {
  // ... get data from the database
}

function buildReport(data) {
  let cleanDate = formatDate(data.date);
  let cleanScore = formatScore(data.score);
  return data.name + ': ' + cleanScore + ', ' + cleanDate;
}

function saveReport(reportText) {
  // ... save to the database
}
```

Look at how fetch user data, build report, and save report are defined in the same order they were called. This builds trust with every reader. When they see a function call, they know its definition is coming right below. But there's another reason to keep functions close. Not because one calls the other, but because they serve a similar purpose. Look at format_date and format_score.

```js
function formatDate(dateString) {
  return new Date(dateString)
    .toLocaleDateString();
}

function formatScore(number) {
  return number.toFixed(1);
}
```

They both format values and share a naming pattern. Clean code calls this conceptual affinity. Group them together and your file naturally organizes into layers. The big picture at the top, supporting functions flowing downward in call order, and shared utilities grouped by purpose at the bottom. That's how your code reads like a newspaper.

```js
function processUserReport(userId) {
  let rawData = fetchUserData(userId);
  let report = buildReport(rawData);
  saveReport(report);
}

function fetchUserData(userId) {
  // ... get data from the database
}

function buildReport(data) {
  let cleanDate = formatDate(data.date);
  let cleanScore = formatScore(data.score);
  return data.name + ': ' + cleanScore + ', ' + cleanDate;
}

function saveReport(reportText) {
  // ... save to the database
}

function formatDate(dateString) {
  return new Date(dateString).toLocaleDateString();
}

function formatScore(number) {
  return number.toFixed(1);
}
```

---

## Lesson 02: Visual Code Layout

### Source
- Post folder: `post_2026-03-14_12-51-51`
- Post date: `2026-03-14 12:51:51`
- Theme folder: `formatting`
- Lesson folder: `02-visual-code-layout`

### Description
The simplest formatting rules do the most work. A well-named, focused class like `UserProfileService` is still hard to read as a wall of lines; blank lines between imports, properties, the constructor and each method tell the reader where a new concept starts, so they scan instead of reading. Spacing works both ways: related lines stay vertically dense. In `generateUserProfileBadge`, blank lines everywhere disconnect the logic and no blank lines make everything look the same; instead group it into data extraction, business logic and the result. Finally, indent each scope level so the code becomes a visual hierarchy you can navigate at a glance.

### Hashtags
#cleancode, #code, #programming, #development

### Transcript
This is a well-written code. The names reveal intent. The methods are focused. Yet it's still hard to read. All because there's no vertical spacing.

```ts
import { User } from './models';
import { CacheConfig } from './config';
class UserProfileService {
  private user: User;
  private cache: Map<string, string>;
  private isInitialized: boolean;
  constructor(user: User) { ... }
  generateUserProfileBadge() { ... }
  getDisplayName() { ... }
  updateUsername(newUsername: string) { ... }
  deleteProfile() { ... }
}
```

As soon as we add that spacing, every blank line tells you: new concept starts here (the properties, the methods, the imports each become their own group).

```ts
import { User } from './models';
import { CacheConfig } from './config';

class UserProfileService {
  private user: User;
  private cache: Map<string, string>;
  private isInitialized: boolean;

  constructor(user: User) { ... }

  generateUserProfileBadge() { ... }

  getDisplayName() { ... }

  updateUsername(newUsername: string) { ... }

  deleteProfile() { ... }
}
```

You scan instead of reading every line. Navigate to any section in a glance. The mental effort drops because your brain processes groups far more easily than a wall of text. But spacing works both ways. If blank lines separate concepts, then related lines should stay vertically dense. Take this block of code. Spacing everywhere disconnects related code. Spacing nowhere makes it all look the same.

```ts
generateUserProfileBadge() {
  const { firstName, lastName, role, joinDate } = this.user;
  const currentYear = new Date().getFullYear();
  const yearsActive = currentYear - joinDate.getFullYear();
  const titlePrefix = yearsActive > 5 ? "Veteran" : "Member";
  const fullName = `${firstName} ${lastName}`;
  return `[${titlePrefix} ${role}] - ${fullName}`;
}
```

Both are equally hard to scan. Instead, let density show what belongs together. Data extraction at the top, business logic in the middle, and the result at the end.

```ts
generateUserProfileBadge() {
  const { firstName, lastName, role, joinDate } = this.user;

  const currentYear = new Date().getFullYear();
  const yearsActive = currentYear - joinDate.getFullYear();
  const titlePrefix = yearsActive > 5 ? "Veteran" : "Member";
  const fullName = `${firstName} ${lastName}`;

  return `[${titlePrefix} ${role}] - ${fullName}`;
}
```

3 distinct groups, each with a single clear purpose. With our blocks defined, there's just one more layer of structure to add: proper indentation. Where each scope level gets its own indent, and your code becomes a visual hierarchy you can navigate at a glance.

```ts
  getDisplayName() {
    if (!this.user.displayName) {
      return this.user.email;
    }
    return this.user.displayName;
  }

  updateUsername(newUsername: string) {
    this.user.username = newUsername;
    this.cache.delete('displayName');
    this.isInitialized = false;
  }

  deleteProfile() {
    this.cache.clear();
    this.isInitialized = false;
  }
```

Good formatting means your code speaks before it's read.

---

## Lesson 03: Placement and Rules

### Source
- Post folder: `post_2026-03-17_13-56-44`
- Post date: `2026-03-17 13:56:44`
- Theme folder: `formatting`
- Lesson folder: `03-placement-and-rules`

### Description
Declare variables close to their use, keep class properties in one place, and let the team decide the rest. A local declared at the top of a long function, like `skippedLog` and `report` in `importUsers`, is baggage the reader carries until it is finally used; declare each inside the block or right where it's needed. Class properties are different: they are shared by design (`validator` is used by `importUsers` and `exportUsers`), so declaring one above a single method hides it from the others; keep all properties in one designated place, usually the top of the class. Everything else (brace placement, tabs or spaces, single or double quotes) is a team decision, applied consistently so formatting never gets in the way of understanding.

### Hashtags
#cleancode, #code, #programming, #development

### Transcript
Every variable declared too early is baggage your brain carries until it's finally used. For example, these two variables are declared right at the top, but skipped_log is only used inside a nested block, and report isn't needed until the last few lines.

```js
async importUsers(csvData) {
  let skippedLog;
  let report;
  const rows = parseCsv(csvData);
  if (rows.length === 0) {
    throw new Error('Empty file');
  }
  const validated = this.validator.validate(rows);
  const batches = splitIntoBatches(validated);
  await insertBatches(batches);
  await rebuildSearchIndex(validated);
  await syncExternalDirectory(validated);
  if (hasDuplicates(validated)) {
    skippedLog = buildDuplicateReport();
    notifyAdmin(skippedLog);
  }
  await updatePermissions(validated);
  await sendWelcomeEmails(validated);
  report = buildImportReport(validated, rows);
  archiveReport(report);
  notifyTeam(report.summary);
  return report;
}
```

When reading this code, we carry these variables in our mental stack throughout the function just to use them in two small places. So why not just move them there? skippedLog moves inside its block, and report moves right where it's used.

```js
  if (hasDuplicates(validated)) {
    const skippedLog = buildDuplicateReport();
    notifyAdmin(skippedLog);
  }
  ...
  const report = buildImportReport(validated, rows);
```

Now you only encounter a variable when you need it. If this works for local variables, should it work for class properties too? For example, this validator is declared right above the function where it's used.

```js
class UserDataService {
  validator = new SchemaValidator();
  importUsers(csvData) {
    ...
    const validated = this.validator.validate(rows);
    ...
  }
}
```

Seems logical. But it's a class property for a reason, most likely because other functions rely on it too. And sure enough, export users uses the same validator right here (`this.validator.ensure(user);`). By design, class properties are shared. Placing them near one function only makes them harder to find for the rest. Instead, keep them in one designated place. Some languages place them at the bottom, but most prefer the top of the class.

```js
class UserDataService {
  logger = new AuditLogger();
  validator = new SchemaValidator();

  configureSource(source) {}
  loadMapping(schema) {}
  exportUsers(query) {}
  purgeStaleRecords(cutoff) {}
  syncWithDirectory(users) {}
  importUsers(csvData) {}
}
```

What matters is which standard the team decides to follow. And this applies to everything. Do your braces go on the same line or the next? Are these tabs or spaces? Does the team use single quotes or double (`this.emit('configured')` against `this.emit("configured")`)? These are team decisions.

```js
  configureSource(source) {
    this.source = source;
    this.mapping.reload();
    this.emit("configured");
  }
```

The result is a codebase where formatting never gets in the way of understanding.

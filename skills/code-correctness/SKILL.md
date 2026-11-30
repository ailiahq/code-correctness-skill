---
name: code-correctness
description: Use this skill whenever the user wants a code review or refactor focused on readability, naming, functions, comments, formatting, file organization, duplication, side effects, object-versus-data design, error handling, third-party boundaries, unit tests, TDD, function context and naming, class responsibilities, SOLID principles, or design patterns such as factory, builder, singleton, and adapter. Route the task to the relevant lessons from the s4.codes curriculum and explain changes through lesson intentions rather than generic clean-code slogans, while preserving behavior unless the user asks otherwise.
license: GPL-3.0
metadata:
  authors: "koi"
  version: "0.4.1"
  website: "https://koik.com.br"
  github: "https://github.com/ailiahq/code-correctness-skill"
  support: "mailto:oi@koik.com.br"
---

# Code Correctness

This is now the entrypoint for the modular `code-correctness` lesson tree.

Do not treat this file as the full source of truth for every principle. Treat it as the routing layer that identifies the relevant themes, loads those lessons progressively, and then leans on the most relevant lesson intentions when explaining the work.

This lesson tree is grounded in the public `s4.codes` reel series. Keep that attribution intact when describing where the lesson principles came from, and expect the tree to grow as more videos in the series are released.

## What this skill does

- Identify the real readability or correctness problem in the user's code.
- Map that problem to the most relevant lesson themes.
- Load the relevant lesson themes before answering so the guidance stays grounded without spending context on unrelated modules.
- Explain proposed changes in terms of the lesson intention behind them.
- Keep the refactor restrained and behavior-preserving unless the user asks for change.

## How to use the modular lessons

Follow this sequence:

1. Understand the code and the user's actual problem.
2. Use the theme map below to select the smallest coherent set of relevant themes.
3. Read the complete reference file for each selected theme before proposing changes.
4. Add an adjacent theme only when the code reveals a real cross-theme concern.
5. Give guidance or make edits using the most relevant lesson intentions as the reason behind the change.

The lessons are meant to complement each other. Even when one lesson is the clear anchor, use the theme map to keep the wider curriculum in mind without loading unrelated transcripts into context.

## Load lesson references progressively

Select from these references:

- `references/meaningful-names.md`
- `references/functions.md`
- `references/comments.md`
- `references/formatting.md`
- `references/objects-and-data.md`
- `references/error-handling.md`
- `references/boundaries.md`
- `references/unit-tests.md`
- `references/function-design.md`
- `references/classes.md`
- `references/solid.md`
- `references/design-patterns.md`

Read each selected reference completely. A focused task should usually need one or two themes. A broad codebase audit may justify more, but expand theme by theme as the evidence demands rather than loading the full curriculum by default.

## Theme map

Each theme has an intention. When you reference a lesson, explain the intention in plain language: what the code is getting wrong, what the lesson is trying to protect, and why that matters for this edit.

### `meaningful-names/`
Use when the problem is about names that are vague, misleading, hard to search, hard to pronounce, over-encoded, or mentally expensive to decode.

Intention:
- Make names reveal purpose without forcing readers to decode them.
- Prevent names from lying about behavior, type, or role.

Reference:
- `references/meaningful-names.md`

Relevant lessons include Introduction, Avoid Disinformation, Meaningful Distinctions, and Avoid Mental Mapping.

Typical triggers:
- confusing variable names
- misleading names
- meaningless distinctions
- bad naming conventions

### `functions/`
Use when the problem is about long functions, mixed responsibilities, argument design, switches, side effects, command-query separation, duplication, or refactoring toward smaller units.

Intention:
- Make functions read like a short honest story.
- Keep responsibilities focused and side effects visible.
- Stop readers from jumping between high-level decisions and low-level mechanics.

Reference:
- `references/functions.md`

Relevant lessons include Short, Do One Thing, Level of Abstraction, Side Effects, and Command Query Separation.

Typical triggers:
- this function is too long
- this function does too much
- too many parameters
- hidden mutation
- duplicated logic

### `comments/`
Use when the problem is about comments that are stale, noisy, misleading, apologetic, redundant, visually cluttered, or standing in for missing refactors.

Intention:
- Keep comments for information the code cannot carry by itself.
- Remove comments that drift, distract, or compensate for weak structure.

Reference:
- `references/comments.md`

Relevant lessons include Introducing Comments, Explaining Context and Intent, Redundance and Noise, Misleading and Confusing, and The Refactoring Principle.

Typical triggers:
- should this comment exist
- clean up comments
- this code needs too many comments
- comments are outdated

### `formatting/`
Use when the problem is about file reading flow, visual grouping, declaration placement, or structural readability within a file.

Intention:
- Make the file read top-down with visual grouping that supports understanding.
- Use structure and placement so readers see the story before the details.

Reference:
- `references/formatting.md`

Relevant lessons include Code Reading Flow, Visual Code Layout, and Placement and Rules.

Typical triggers:
- hard to scan
- file feels messy
- code organization is confusing
- function order is awkward

### `objects-and-data/`
Use when the problem is about abstraction boundaries, exposing behavior versus raw data, or deciding between object-oriented and procedural designs.

Intention:
- Choose the representation that matches the likely direction of change.
- Avoid object-heavy design when data plus procedures is the clearer fit, and avoid raw data exposure when behavior should own the rules.

Reference:
- `references/objects-and-data.md`

Relevant lessons include Data Abstraction, Data / Object Anti-Symmetry, The Law of Demeter, and Hybrids, DTOs and Active Records.

Typical triggers:
- should this be a class
- too much raw data exposure
- object versus function design
- wrong abstraction boundary
- deep method chaining
- tell don't ask problems
- hybrid class smell
- dto versus active record confusion

### `error-handling/`
Use when the problem is about return codes obscuring the algorithm, exception contracts, third-party exception types, exceptions used as normal branching, or defensive null checks.

Intention:
- Keep the successful algorithm readable and failure handling explicit.
- Make exception types and absence semantics part of the application's design rather than accidental library behavior.

Reference:
- `references/error-handling.md`

Relevant lessons include Exceptions Over Return Codes, Write Try-Catch First, Wrap Third-Party APIs, The Special Case Pattern, and The Null Problem.

Typical triggers:
- nested return-code checks
- unclear try-catch structure
- library exceptions leaking through the codebase
- exceptions used for expected conditions
- repeated null guards

### `boundaries/`
Use when third-party code spreads through the application, an external API is unstable or unfinished, or the application needs an interface and adapter it owns.

Intention:
- Concentrate external change at the system boundary.
- Let application code speak in domain terms while wrappers and adapters translate provider-specific details.

Reference:
- `references/boundaries.md`

Relevant lessons include Wrap Third-Party Code and The Adapter Pattern.

Typical triggers:
- SDK imports throughout the codebase
- breaking third-party upgrades
- provider-specific types in domain logic
- designing against an unfinished dependency
- adapter or wrapper decisions

### `unit-tests/`
Use when the problem is about TDD sequencing, unreadable or fragile tests, fear of changing untested code, or separating test setup, action, and outcome.

Intention:
- Keep tests ahead of production behavior and readable enough to evolve with it.
- Use tests to preserve behavior while making production code flexible, maintainable, and safe to change.

Reference:
- `references/unit-tests.md`

Relevant lessons include The Three Laws of TDD, Keep Your Tests Clean, Tests Enable the -ilities, Writing Clean Tests, One Concept Per Test, and F.I.R.S.T.

Typical triggers:
- test-driven development
- tests are hard to maintain
- skipped or unreadable tests
- fear of refactoring legacy code
- arrange-act-assert or given-when-then structure
- one test asserting several unrelated behaviors
- slow, order-dependent, flaky, or log-reading tests

### `function-design/`
Use when the problem is about where a function lives and what it is called: public helpers that leak out of their context, names that restate the implementation, or name length that doesn't fit the scope.

Intention:
- Make the public/private boundary a statement about what is allowed to change.
- Name functions for why you call them, at a length set by how many neighbours they must be told apart from.

Reference:
- `references/function-design.md`

Relevant lessons include Function Contexts, Naming Altitude, and Name Length.

Typical triggers:
- other modules calling an internal helper
- function names that describe the mechanics
- long names on widely used functions, or vague names among similar helpers

### `classes/`
Use when the problem is about class responsibilities and boundaries: names that need "and" or a catch-all suffix, methods that live away from their data, long functions that hide classes, workflow mixed with detail, speculative refactoring, or splitting past the point of usefulness.

Intention:
- Keep logic with the data it uses and give each class one honest name.
- Reshape code for real requirements and stop splitting when the next class no longer earns its place.

Reference:
- `references/classes.md`

Relevant lessons include Naming Pressure, Feature Envy, Hidden Classes, Policy and Detail, Prefactoring, and Overengineering.

Typical triggers:
- Manager, Processor, Helper, or Data classes
- a method whose arguments all come from one object
- a long function where every block mutates the same locals
- orchestration code with inline calculations
- refactoring for a requirement that hasn't arrived
- too many tiny classes

### `solid/`
Use when the problem is about the SOLID principles: classes changing for several actors, edits to working code for every new type, subclasses that break parent behavior, fat interfaces, or high-level code tied to infrastructure.

Intention:
- Give each class one actor to answer to, and extend behavior with new code instead of edits.
- Keep inheritance and interfaces honest to their callers, and point dependencies at abstractions only where change actually happens.

Reference:
- `references/solid.md`

Relevant lessons include Single Responsibility Principle, A Reason to Change, Why SRP Matters, Open-Closed Principle, Strategic Closure, Liskov Substitution Principle, Interface Segregation Principle, and Dependency Inversion Principle.

Typical triggers:
- does this class violate SRP
- type checks repeated across functions
- instanceof checks or subclasses that throw
- interfaces with stub methods
- pages or services querying the database directly
- how far should this abstraction go

### `design-patterns/`
Use when the problem is about creating objects or fitting interfaces: choosing which class to instantiate, keeping families of objects consistent, constructors with many optional settings, repeated configuration, a single shared instance, or an incompatible interface.

Intention:
- Move creation decisions and interface translation into one place so the code that uses objects stays stable.
- Reach for a pattern only when the problem it solves is present in the code.

Reference:
- `references/design-patterns.md`

Relevant lessons include Factory, Abstract Factory, Builder, Prototype, Singleton, and Adapter.

Typical triggers:
- branching on a type to pick a constructor
- mismatched platform or theme components
- constructors with long optional argument lists
- objects rebuilt from the same settings everywhere
- state that must be shared app-wide
- converting a library's data at every call site

## Using the full curriculum

The lessons are meant to complement each other.

- Start with the lesson that best explains the main problem.
- Bring in supporting lessons when they sharpen the reasoning.
- Keep the explanation centered on the most relevant few lessons from the themes you loaded.
- Let the full curriculum shape your judgment, but do not dump every lesson into the response.

Common combinations:

- Meaningful Names / Avoid Disinformation + Functions / Do One Thing
  When misleading names are a symptom of mixed responsibilities.

- Functions / Level of Abstraction + Formatting / Code Reading Flow
  When the code is hard to follow because orchestration and details are mixed.

- Comments / Misleading and Confusing + Meaningful Names / Introduction
  When comments exist only because the names and structure are weak.

- Objects and Data / Data / Object Anti-Symmetry + Functions / Switch Statements
  When branching design and type design are tangled together.

- Error Handling / Wrap Third-Party APIs + Boundaries / Wrap Third-Party Code
  When both provider calls and provider exception types leak into application code.

- Boundaries / The Adapter Pattern + Unit Tests / The Three Laws of TDD
  When application behavior must be developed and tested before an external provider is ready.

- Unit Tests / Tests Enable the -ilities + Functions / The Writing Process
  When tests provide the safety needed to rewrite messy but working code.

- Classes / Hidden Classes + Functions / Short
  When a long function can't be split by length because its blocks share state.

- SOLID / A Reason to Change + Classes / Naming Pressure
  When a class name needs "and" and the actors behind each half are different.

- SOLID / Open-Closed Principle + Functions / Switch Statements + Design Patterns / Factory
  When type checks spread through the code and creation needs one home.

- SOLID / Dependency Inversion Principle + Boundaries / Wrap Third-Party Code
  When high-level code depends directly on a database, SDK, or provider.

- Design Patterns / Adapter + Boundaries / The Adapter Pattern
  When an external interface doesn't match the one the application already uses.

- Classes / Prefactoring + Classes / Overengineering + SOLID / Strategic Closure
  When deciding whether an abstraction is earned now or speculative.

## How to explain changes

When recommending or making a change:

- explain what the code is getting wrong,
- explain which lesson file or lesson principle applies,
- explain the intention behind that lesson,
- explain why that intention matters here,
- and then show the smallest useful fix.

The lesson reference should sound like a reason, not like a citation ritual.

Good pattern:

- `This name forces mental decoding, so I am applying Meaningful Names / Avoid Mental Mapping. The intention is to make the code understandable without a translation step.`

Good example:

- `Rename this because the current name is disinformation: it says list, but the value is a map. This matches Meaningful Names / Avoid Disinformation.`

Bad example:

- `This is more clean-code.`

Do not mention lesson names mechanically. Mention them when they help anchor the reasoning in a real principle.

## Restraint rules

- Do not load many lesson modules just because they exist.
- Do not use lesson references as permission to over-refactor.
- Do not introduce a design pattern or extra class unless the code shows the problem it solves; Classes / Overengineering and the Factory lesson both say when to skip it.
- If the code is already clear and honest, say so.
- If two lessons point in different directions, explain the tradeoff instead of pretending there is one obvious answer.

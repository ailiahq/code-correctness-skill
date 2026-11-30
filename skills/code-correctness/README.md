# code-correctness

clean code is not about making code look expensive. it is about making code easier to trust.

`code-correctness` is organized as one orchestrator skill with progressively loaded theme references.

- the top-level `SKILL.md` is the only discoverable skill
- twelve files in `references/` contain 72 lessons
- each lesson is grounded in one reel from the `s4.codes` series

## architecture

the reference library is organized by theme:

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

the active entrypoint is `SKILL.md`. it routes the task to the smallest coherent set of themes, loads those references progressively, and explains reviews and refactors using the intention of the most relevant lessons.

## what it helps with

- confusing names
- long or mixed-responsibility functions
- hidden side effects
- stale, noisy, or misleading comments
- file structure and readability issues
- weak abstraction boundaries
- error-handling structure and null semantics
- third-party wrappers and adapters
- TDD, test readability, and safe behavior-preserving change
- class responsibilities, SOLID principles, and when a design pattern earns its place
- code that is technically fine but annoying to read or risky to change

## what it does differently

- it grounds advice in the actual lesson curriculum instead of generic cleanup language
- it treats the lessons as a complementary system, not isolated tips
- it keeps restraint as a valid outcome
- it respects framework idioms and hot paths
- it spends context on relevant themes instead of loading every transcript for every task

## acknowledgements

the modular lesson tree is based on the public `s4.codes` clean-code reel series.

- instagram: `https://instagram.com/s4.codes`
- the saved reel descriptions and transcriptions are used as lesson source material
- the tree is intended to keep growing as more videos in the series come out

thanks to `s4.codes` for publishing the series and making the principles concrete enough to turn into a reusable skill system.

## install

### direct from github

```bash
npx skills add ailiahq/code-correctness-skill
```

list what the repo exposes:

```bash
npx skills add ailiahq/code-correctness-skill --list
```

install only this skill explicitly:

```bash
npx skills add ailiahq/code-correctness-skill --skill code-correctness
```

### manual

copy or symlink the folder into your local skills directory:

```bash
mkdir -p ~/.agents/skills
cp -r code-correctness ~/.agents/skills/
```

for Claude Code, a common location is:

```bash
mkdir -p ~/.claude/skills
cp -r code-correctness ~/.claude/skills/
```

## when to use it

use it when the task is about improving existing code, especially if the user says things like:

- this function is too long
- these names are confusing
- this code is hard to follow
- clean up these comments
- this file is messy
- should this be a class
- refactor without changing behavior
- make this easier to maintain

## files

- `SKILL.md` - main orchestrator and theme router
- `references/meaningful-names.md` - seven naming lessons
- `references/functions.md` - twelve function lessons
- `references/comments.md` - ten comment lessons
- `references/formatting.md` - three formatting lessons
- `references/objects-and-data.md` - four object-and-data lessons
- `references/error-handling.md` - five error-handling lessons
- `references/boundaries.md` - two boundary lessons
- `references/unit-tests.md` - six unit-testing lessons
- `references/function-design.md` - three function context and naming lessons
- `references/classes.md` - six class design lessons
- `references/solid.md` - eight SOLID lessons
- `references/design-patterns.md` - six design pattern lessons
- `README.md` - overview and install notes

## open source

yes, this is open source.

- license: `GPL-3.0`
- repo: `https://github.com/ailiahq/code-correctness-skill`

## support

- website: https://koik.com.br
- github: https://github.com/ailiahq/code-correctness-skill
- email: oi@koik.com.br

## author

koi

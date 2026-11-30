# code-correctness-skill

clean code is not decoration. it is how code tells the truth.

this repository publishes the modular `code-correctness` skill for the open agent skills ecosystem.

## what it is

this project contains:

- the top-level `code-correctness` orchestrator skill
- twelve progressively loaded theme references containing 72 lessons
- one lesson per reel from the saved `s4.codes` series
- a single discoverable skill entrypoint

the skill is designed to review and refactor code by grounding the reasoning in explicit lesson intentions instead of generic clean-code slogans.

## lesson themes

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

## repository layout

```text
skills/
  code-correctness/
    SKILL.md
    README.md
    references/
      meaningful-names.md
      functions.md
      comments.md
      formatting.md
      objects-and-data.md
      error-handling.md
      boundaries.md
      unit-tests.md
      function-design.md
      classes.md
      solid.md
      design-patterns.md
```

## what it helps with

- confusing or misleading names
- long or mixed-responsibility functions
- hidden side effects
- stale, noisy, or misleading comments
- file structure and readability issues
- weak abstraction boundaries
- error-handling structure and null semantics
- third-party wrappers and adapters
- TDD, test readability, and safe behavior-preserving change
- behavior-preserving refactors grounded in explicit lessons

## acknowledgements

the modular lesson tree is based on the public `s4.codes` clean-code reel series.

- instagram: `https://instagram.com/s4.codes`
- the saved reel descriptions and transcriptions are used as lesson source material
- the tree is intended to keep growing as more videos in the series come out

thanks to `s4.codes` for publishing the series and making the principles concrete enough to turn into a reusable skill system.

## install

```bash
npx skills add ailiahq/code-correctness-skill
```

list the available skill before installing:

```bash
npx skills add ailiahq/code-correctness-skill --list
```

install only `code-correctness`:

```bash
npx skills add ailiahq/code-correctness-skill --skill code-correctness
```

## open source

yes, this project is open source.

- license: `GPL-3.0`
- repository: `https://github.com/ailiahq/code-correctness-skill`

## support

- website: https://koik.com.br
- github: https://github.com/ailiahq/code-correctness-skill
- email: oi@koik.com.br

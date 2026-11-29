---
name: dadg-coding-guidelines
description: DADG C# coding rules and code style - hexagonal ports and adapters, interfaces as methods, small single-job classes (SOLID), no public static methods, no internal, game extension points over Harmony, unit tests, and layout rules (braces, method paragraphs, comments, field names). Load before writing, editing or reviewing any C# in the DADG solution or its controlled submodules.
---

# DADG Coding Guidelines

Read both references before writing code. They apply to all new and edited C#.

- [references/coding-rules.md](references/coding-rules.md): design. Where code goes and how its
  parts meet: hexagonal ports and adapters, interfaces as methods, classes under about 200 lines
  with one job, no public static methods, no `internal`, game extension points over Harmony, unit
  tests.
- [references/code-style.md](references/code-style.md): layout. Braces, method paragraphs,
  comments, field names.

## Scope

New and edited code follows these rules. Converting or reformatting untouched code is a refactor
of its own, done when asked, never slipped into an unrelated change. This is how the rules fit
with the always-on "Surgical Changes" guideline: the lines you write follow these rules, and the
lines around them stay as they are.

These rules were adopted from the CustomSpawns repository (`Modules/CustomSpawns/docs/`).

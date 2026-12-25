# The seventeen answers, built

The questions and the answers are in [plan-2026-12-25-questions.md](./plan-2026-12-25-questions.md). Each package's `decisions.md` has the detail. Built on 25 December 2026, on the branch `answers-2026-12-25` of each repository. Not released when this was written.

## What each answer became

| Answer | Where | What it does now |
|---|---|---|
| 1 | figma | A dry run exits 1 on a breaking step, or on a file the real run would refuse. With `--allow-breaking`, breaking steps pass; a refused file does not |
| 2 | figma | **Not built.** It contradicts the ruling of 27 October 2026; see below |
| 3 | figma | A sync stops where an enabled library already has its variables, and says the three ways out |
| 4, 5, 6 | postcss | Three new warnings, none of which stops a build. The one for a lost mixin comes only where an `@apply` in the stylesheet names the group |
| 7 | query | `check` ends with a `not-looked-at` line under the default build, with two or more modifiers |
| 8 | figma | A literal size outside a limit that is a token is refused in the FigCraft run |
| 9 | skills | Only `toghen-query`, `toghen-figma check`, `members` and `--help` run without asking |
| 10 | ui | A disabled chip or row answers no click, by mouse, by key or from a script |
| 11 | lib | *chain*, *link* and *hole* are in the glossary; the other two are plain words |
| 12 | gosfuig | README of about 650 words, with `guide.md`, `reference.md`, `specs.md` and `decisions.md` beside it. No text was lost, checked by script |
| 13 | forge pages | Texts shown to Egildo, not set |
| 14, 15, 16 | gosfuig, lib, postcss | Recorded as ruled |
| 17 | lib, postcss, figma | All done. figma's `check` finds the faults that the tokens alone show |

## What breaks for a user

- **figma.** Dry runs, `check` and conventions files fail where they passed and the run then stopped. A first sync of a library's own tokens beside that library stops.
- **query.** A saved session with a `check` of two or more modifiers, or a `value … how` with two or more links, must be recorded again.
- **postcss.** New warnings. A pipeline that fails on any PostCSS warning would stop.
- **lib.** The type `NormalizedShadow` is no longer exported. An error on load names the mode.
- **ui.** A listener above a disabled chip or row does not hear the click either.

## How it was checked

Each unit had a coder and a fresh reviewer. A last reader then linked all the packages together: lib 844 tests, postcss 615, query 73, ui 55, figma 2236, gosfuig 388, no failure. 1,000 random documents gave one answer across the packages, apart from known limits. A packed figma ran headless on FigCraft 0.20.0 and 0.21.0, and changed nothing in a file built by 0.3.1.

**Not measured:** Figma itself, the running FigCraft app, Firefox and Safari.

## Left to decide

1. **figma, the note for left-over sets (2a).** The ruling of 27 October says that a run on one file does not name the sets outside it. In a file with 58 sets, a run on one would name the other 57.
    - a. The note in every run, ten names at most, saying that it matters only if these files are the whole system.
    - b. Only in `sync`.
    - c. Keep the ruling of October.
2. **postcss, a false alarm on a font family** with no value by default. It stops a build under `'throw'`, though the value is right. Older than this round; a trial repair worked.
    - a. Repair it.
    - b. Leave it.
3. **postcss, the sibling of 6a without the chain.** One modifier points a token at a whole border, a second one changes a member there: it can be wrong, and nothing is said.
    - a. Warn.
    - b. Leave it.
4. **figma, a minimum over a maximum,** where one of the two is a token. FigCraft writes it again on every run.
    - a. Refuse it, as in 8a.
    - b. Leave it.
5. **figma, 8a inside a pinned mode.** The limit is read at the token's default, so a right file can be refused and a wrong one can pass.
    - a. Read the value of the pinned mode.
    - b. Leave it.
6. **figma, one shared name stops a sync beside a library (3a),** even where the rest of the document differs.
    - a. Keep it: a component that uses the library would find that name twice.
    - b. Stop only where most names are shared.
7. **lib, a refused value in figma's plan** names the token and not the context.
    - a. Let lib name the modifier and the context.
    - b. Leave it.
8. **lib, the public name `fallThrough`** keeps a word that is now no term.
    - a. Keep it: renaming breaks users for a word.
    - b. Rename it.

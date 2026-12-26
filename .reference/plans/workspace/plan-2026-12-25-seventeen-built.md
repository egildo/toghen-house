# The seventeen answers, built

The questions and the answers are in [plan-2026-12-25-questions.md](./plan-2026-12-25-questions.md). Each package's `decisions.md` has the detail. Built and released on 25 December 2026. Shown what was built, that answer 2 contradicts an older ruling, and the texts for the forge pages, Egildo said: "Yes do everything".

## Released

| Package | Version | Before |
|---|---|---|
| `@toghen/lib`, `@toghen/postcss`, `@toghen/query` | 0.4.2 | 0.4.1 |
| `@toghen/ui`, `@toghen/figma` | 0.3.2 | 0.3.1 |
| `gosfuig` | 0.5.2 | 0.5.1 |
| the skills plugin | 0.3.2 | 0.3.1 |

## What each answer became

| Answer | Where | What it does now |
|---|---|---|
| 1 | figma | A dry run exits 1 on a breaking step, or on a file the real run would refuse. With `--allow-breaking`, breaking steps pass; a refused file does not |
| 2 | figma | Every run gives one note for the sets and artboards that no file of the run declares, ten names at most. It replaces the ruling of 27 October 2026, that a run on one file says nothing of the others |
| 3 | figma | A sync stops where an enabled library already has its variables, and says the three ways out |
| 4, 5, 6 | postcss | Three new warnings, none of which stops a build. The one for a lost mixin comes only where an `@apply` in the stylesheet names the group |
| 7 | query | `check` ends with a `not-looked-at` line under the default build, with two or more modifiers |
| 8 | figma | A literal size outside a limit that is a token is refused in the FigCraft run |
| 9 | skills | Only `toghen-query`, `toghen-figma check`, `members` and `--help` run without asking |
| 10 | ui | A disabled chip or row answers no click, by mouse, by key or from a script |
| 11 | lib | *chain*, *link* and *hole* are in the glossary; the other two are plain words |
| 12 | gosfuig | README of about 650 words, with `guide.md`, `reference.md`, `specs.md` and `decisions.md` beside it. No text was lost, checked by script |
| 13 | forge pages | Set: the organisation's description and website, house's description, and gosfuig's on GitHub |
| 14, 15, 16 | gosfuig, lib, postcss | Recorded as ruled |
| 17 | lib, postcss, figma | All done. figma's `check` finds the faults that the tokens alone show |

## What breaks for a user

- **figma.** Dry runs, `check` and conventions files fail where they passed and the run then stopped. A first sync of a library's own tokens beside that library stops.
- **query.** A saved session with a `check` of two or more modifiers, or a `value … how` with two or more links, must be recorded again.
- **postcss.** New warnings. A pipeline that fails on any PostCSS warning would stop.
- **lib.** The type `NormalizedShadow` is no longer exported. An error on load names the mode.
- **ui.** A listener above a disabled chip or row does not hear the click either.

## How it was checked

Each unit had a coder and a fresh reviewer. A last reader then linked all the packages together: lib 844 tests, postcss 615, query 73, ui 55, figma 2241, gosfuig 388, no failure. 1,000 random documents gave one answer across the packages, apart from known limits. A packed figma ran headless on FigCraft 0.20.0 and 0.21.0, and changed nothing in a file built by 0.3.1.

**Not measured:** Figma itself, the running FigCraft app, Firefox and Safari.

## Left to decide

1. **figma, two token documents in one file.** A set's stamp does not say which document it was built from. So `--prune --allow-breaking` on one document removes the other's sets, and the new note names them. Older than this round; the guide and the skills warn of it.
    - a. Record the document in the stamp, and leave another document's sets alone. A set without the record is treated as today until its next build.
    - b. Leave it, with the warning.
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
9. **gosfuig's issues on GitHub** are open, though its page now sends people to Codeberg. The other mirrors have them off.
    - a. Switch them off.
    - b. Leave them on.

## Answers to the nine

Given one by one on 25 December 2026: 1a, 2a, 3a, 4a, 5a, 6a, 7a, 8a, and for 9 "fix gosfuig", taken as 9a.

- **To build:** 1, 2, 3, 4, 5 and 7.
- **Nothing to build:** 6 and 8 keep what is there.
- **Done:** 9. Issues and the wiki, which had no page, are off on gosfuig's GitHub page, as on the other mirrors.
- **With 1a:** a `components` run without `--resolver` has no document to record, so it refuses to delete a set whose stamp names one.
- **With 4a:** where the minimum and the maximum are both tokens, nothing changes: the file settles.
- **With 5a:** this is the next step that figma's `decisions.md` foresaw, for when a pinned mode makes a written value wrong.

## Six more, found while building the nine

The agents that built and checked the repairs left six questions. Each was given with a recommendation, and all six were answered *a* on 26 December 2026.

1. **figma, `components --prune` without `--resolver`.** It leaves the sets that record a document alone, names them in a warning, and exits 0. Nothing to build: it is what 1a does.
2. **figma, a set two documents both declare.** A build that takes a set another document built says so in a warning, as a sync does for variables (16a). Nothing else changes.
3. **figma, two systems that take one name from their folder.** A real removal (`--prune --allow-breaking`) with loose token files and no `--name` stops before it writes, and the message gives the name in use now. Dry runs and ordinary runs are as before. It does not reach resolver documents, which ignore `--name`, nor two systems given one name on purpose.
4. **postcss, two silent cases beside 3a.** Where the modifier that points the token leaves the member at its default, and where no modifier points it but two change the composite: warn, and never more than a warning.
5. **postcss, a member wrong under one modifier alone.** Repair it: the modifier's block writes a member whose reference has moved, though its value is the same, as 35a does for a whole token. Where no line is right beside another modifier, a warning.
6. **figma, values written in place inside a pinned mode.** They take the value of the modes the layer stands in, and the message names them. This is the rest of the next step in the entry *Built: the field writer* of figma's `decisions.md`. Sets already built must be corrected too.

### Built, 26 December 2026

Answers 2 to 6 were built and checked on `nine-answers`. The gates, linked together: lib 845 tests, postcss 640, query 73, ui 55, figma 2,280, no failure. Not measured: Figma itself, the running FigCraft app, a browser.

Left open by the builders and checkers:

1. **postcss, nested elements.** *Answered on 26 December 2026: accepted, and the release notes say so.* The line that repairs a border in dark can replace a right value inherited from an outer element in compact. In 1,200 random stylesheets 178 such values became right and 18 wrong, 15 of them unsaid.
2. **postcss, dark alone against dark with an earlier compact.** Where one line cannot be right for both, the CSS stays as it was and a warning says so. Keep it?
3. **postcss, the older two-modifier messages.** Should they give the new way out for members too?
4. **postcss, two messages for one property.** May "is wrong in context" name a property an older message names?
5. **figma, the note about `--name`.** A dry run prints it without `--allow-breaking` too. Keep it?
6. **figma, the Build pane** gives no warning when it takes another document's set.
7. **figma, the Apply pane** still writes values at the defaults.
8. **figma, an alpha the tokens change later** does not reach a layer in no pinned mode. Recording every alpha in the stamp would let it.
9. **figma, a pin the file drops** stays on the layer: bound fields follow it, written values go back to the defaults.
10. **figma, `check` reads the defaults only,** so a value refused in a pinned mode stops the sync midway.
11. **figma, older than this round:** in FigCraft, content in a slot of an instance that sits in another instance's slot is not kept, and every run creates it again.

### Released, 26 December 2026

lib and postcss 0.4.3, figma 0.3.3 and the skills plugin 0.3.3 hold the nine answers and the six. What changes for a user is in [the release notes](release-notes-2026-12-26.md). query and ui did not change. The packed figma was run headless on FigCraft 0.20.0 and 0.21.0: a file built by 0.3.2 is corrected in one step, and the next run changes nothing. The open points above, 2 to 11, wait.

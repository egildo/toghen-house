# The eighteen answers, built, and the documents gone over

The questions and their answers are in [plan-2026-12-24-questions.md](./plan-2026-12-24-questions.md), the plan of the documents in [plan-2026-12-25-docs.md](./plan-2026-12-25-docs.md). This page says how both were done, what was released, what breaks and what is still open. Each package's `decisions.md` has the detail.

## What was asked, and how it was done

- **The word.** "all recommendations taken, pleas plan for agents to complete the job. Send also a swarm of agents to check docs after having, each of them, the technical writing skill and give back a report of what should be added or corrected to docs. When reports are in, make sense of an overall docs (and skill) improvement plan, then carefully draft instruction for a swarm of agents to do the writing. At the end wrap it up, lil version bump and publish." Then: "no hurry for npm right now."
- **The code.** One coder for each unit, then a fresh reviewer who tried to break it and repaired what they proved.
- **The documents.** Thirteen reports, each checked by a reader who tried to refute it; one plan; fourteen writers, each followed by a fresh checker; then four last readers over the whole set: the code across packages, a newcomer's path, the agreement between documents, and an agent given only the skills.

## Released, 25 December 2026

| Package | Version | Before |
|---|---|---|
| `@toghen/lib` | 0.4.1 | 0.4.0 |
| `@toghen/postcss` | 0.4.1 | 0.4.0 |
| `@toghen/query` | 0.4.1 | 0.4.0 |
| `@toghen/ui` | 0.3.1 | 0.3.0 |
| `@toghen/figma` | 0.3.1 | 0.3.0 |
| `gosfuig` | 0.5.1 | 0.5.0 |
| the skills plugin | 0.3.1 | 0.3.0 |

Each was gated on what npm serves, not on a neighbour's folder.

## What each answer became

Answers 1, 2, 9, 10, 11 and 17 confirm what the released code did. The others:

| Answer | Where | What it does now |
|---|---|---|
| 3, 4 | postcss | Two warnings, for a token that two modifiers both write, and for one that only two together change. Warnings always, under `'throw'` too |
| 5 | figma | The warning of a computed value names the pair of contexts where it is wrong |
| 6 | figma | What never settles is refused: in `check` where it is wrong in either target, in a FigCraft run where only FigCraft fails |
| 7 | figma | A file that drops `layoutMode` stops before it writes |
| 8 | gosfuig | The note names a dull colour that turns a gray ramp |
| 12, 13 | figma | A style renamed by hand is one row; the same document loaded again keeps the picture |
| 14, 15 | lib | A `$type` that comes by `$extends` wins over the one at the root of a file; `check()` lists `mismatchedTypes` |
| 15, 16 | query | `check` prints `mismatched-types` and `changing-types`, and still passes |

18 waits with ruling 29a, on the maintainer's word: the branch `r12-publish` of house and gosfuig is not merged.

## What breaks for a user

- **lib.** A document that relied on the root's `$type` winning over an inherited one reads the other type. `contextsOf()` may give a base or a step another shape where a token's type changes between contexts.
- **postcss.** New warnings, none of which stops a build. A list of font families that refers to another list, in a chain, is written as separate names, where it was one quoted name of a font that does not exist.
- **query.** A saved session that holds a `check` must be recorded again: it lacks two lines.
- **figma.** Component files that never settled are refused, a file that drops its layout stops, and a tool that read a style rename's `WARNING` reads `RENAME_STYLE`'s `message`.
- **gosfuig.** A new sentence in the note, and a new field `turn` on `Swatch`. No palette changes.

## gosfuig: the note says when a dull color turns a gray ramp

gosfuig has no `decisions.md`, so its entry is here.

A color with less than 0.01 chroma was never reported for its hue, because its hue barely shows. In a gray family everything is that dull, so a warm pin turned a cool gray warm and the note said nothing. Now the note names such a color, with the sentence it already uses for a hue conflict: "the color at 700 pulls the ramp hue by +170° — it may belong on another step".

It does so only when the ramp visibly takes the color's hue: at least one step with no color of its own has a hue nearer to that color's than to the family's, and is 0.01 or more away, in OKLab, from the same step at the family's hue. The 0.01 is `MINOR_CHROMA_LOSS`, the line the notes already draw for chroma that shows; `STRAIN_HUE`, 12°, still says from which pull a hue conflict is named. Where two colors stand beside a step, the one that turns it more is named: by its chroma, its pull and how near it is. A near-black such as `#231f20` near the dark end of a family of peak chroma 0.1 or more goes unreported, since the steps beside it stay nearer to the family's hue. In a muted family of peak chroma 0.05 it is reported at some hues, where the steps beside it do take its hue.

A visible turn of less than half of the way stays silent. In a gray of peak chroma 0.01, a warm pin at 500 turns step 400 by 81° without a note.

Rejected: degrees alone, because a ramp close to an exact gray can turn 170° and nobody sees it; and counting whether more than half of the ramp turned, because a ramp that turns up to the next pin and stops there went unreported.

`Swatch` has one new field, `turn`: the degrees the named colors turned that step away from the hue curve. No palette changes.

Found in review: the notes threw "Reduce of empty array" on a family with no pins that had been saved to JSON by 0.5.0, since its steps have no `turn`. Such a family is read again, without the new remark. Three tests were added: that one, one for two dull colors that each turn the steps near them, and one for a more colorful color standing beside the one that turns the ramp.

Also in gosfuig: the command leaves by its exit code instead of `process.exit`, which could cut its output short, and the help says what `--template`, `--emit-template` and `--strict` do.

## The documents

- **Links to headings.** Codeberg makes an anchor by turning each run of punctuation or spaces into one hyphen; GitHub drops the punctuation. 99 links followed GitHub's rule and led to the page but not to the section. They follow Codeberg's now, the projects' home, so on the GitHub mirrors those links open the page alone. Nine more stand in the `decisions.md` files, which are not rewritten.
- **The skills.** Only the beginning of a skill is sure to come back after a conversation is compacted, so the pipeline skill has its rules first, and what some runs need in files of its own.
- **Nothing was split or renamed.** figma's reference has some 40,000 words, lib's 16,000: contents lists were added instead.

## Not measured

Everything in Figma itself, the running FigCraft app, Firefox and Safari. A value that only three contexts change together is still written to Figma with no warning.

Measured on the package itself: figma 0.3.1 was packed, installed in an empty project with lib 0.4.1 from npm, and run headless on FigCraft 0.21.0 and 0.20.0. A second run into a new file plans nothing, and neither does a first run into a file built by 0.3.0; the same held for a file built by 0.2.1, with the code of the release under its old number.

## What the last readers found

- **query needs lib 0.4.1:** with 0.4.0, which its old range let in, `check` crashed. The range moved with the release. The published 0.4.0 of postcss and 0.3.0 of figma work with lib 0.4.1: on 2,000 random documents postcss wrote the same CSS.
- **pnpm 11 ends the install of figma with an error**, though the package works. The guide says what to write.
- **A renamed component leaves its old set in the file**, and only `--prune` says so. The skill says it now; a note in a plain run is the owner's to decide.
- **Left, in postcss:** a token with no value in a context of the modifier that writes it can show a wrong value with no warning, as in 0.4.0. `check()` lists it.

What the round left to decide is in [plan-2026-12-25-questions.md](./plan-2026-12-25-questions.md).

# The rulings of 24 December 2026, built

The thirty-nine questions and their answers are in [plan-2026-12-23-rulings.md](./plan-2026-12-23-rulings.md). This page says how they were built, what was released, what the reviews found and what is still open. Each package's `decisions.md` has the detail.

## What was asked, and how it was done

- **The word.** "Given this rulings now do a round of planning of what it is needed to code, then send a swarm of agents in parallel to do all the coding. commit. When the coding agents are back, send a second swarm of agents to do a review, fixes and report back for a final commit, merge and push." Then: "merge the contrasts, and publish to npm at the end, lib first."
- **Planning.** Six area plans, joined in one that settled where they met.
- **Coding.** Twelve units in three waves: lib, ui, gosfuig, house and four of figma; then postcss, query and figma's tokens on the new lib; then the skills. Every fix has a test that failed before it.
- **Reviewing.** Six fresh readers, one for each area, then one for the joints between the packages and one for the skills. They tried to break the code, compared it with what npm served, and repaired what they proved.
- **The pictures of ruling 24** were shown to the maintainer before ui and figma were merged, as the ruling asks, and approved.

## Released

| Package | Version | Before |
|---|---|---|
| `@toghen/lib` | 0.4.0 | 0.3.0 |
| `@toghen/postcss` | 0.4.0 | 0.3.0 |
| `@toghen/query` | 0.4.0 | 0.3.1 |
| `@toghen/ui` | 0.3.0 | 0.2.1 |
| `@toghen/figma` | 0.3.0 | 0.2.1 |
| `gosfuig` | 0.5.0 | 0.4.0 |
| the skills plugin | 0.3.0 | 0.2.0 |

Each was gated on what npm serves, not on a neighbour's folder.

## What the reviews found that the coders had not

1. **lib gave a wrong value in silence** when one group extended another that extended a third: the farther group could win over the nearer. A `$ref` in a later source was also ignored over an earlier `$value`.
2. **postcss stopped builds that were right.** Ruling 37's new warning named tokens whose value was correct, and under `'throw'` that fails a build.
3. **gosfuig turned a blue family pink** between two dull pins.
4. **figma wrote the default context's value everywhere** for the hover of a component that extends another, and an inherited text style lost its variables. Only the reader of the joints saw it: each package was right by itself. figma waited for the fix, and a fresh reader took it again. On 1283 random documents, the wrong values that no warning names went from 448 to none.
5. **The skills promised that a renamed document stops nothing.** Its component files stop until the old name is given with `--collection`.

## Proved, and left

- In CSS with `references: 'var'` and no `bind`, two modifiers that both write a token as a value: the later block wins whole, and nothing is said. Older than the round.
- In CSS, a token that no modifier changes alone, and two change together, is written in no block, and nothing is said. Older too.
- Some component files pass the check and never settle in FigCraft, such as a frame that hugs its width with a child that fills it beside another. figma's `decisions.md` has the list.
- In gosfuig, the studio drops the `$extensions` of other tools when it saves.
- A computed value that is wrong only where two modifiers act together is written to Figma without a warning.

## What breaks for a user

- **lib.** A dot in a token's name, twin contexts and a misspelt `resolutionOrder` are refused. A context that gave part of a shadow or colour must give all of it.
- **postcss.** A context or a part whose text style leaves out letter spacing goes back to `normal`. There are new warnings, and ruling 37's fails a build under `'throw'`.
- **query.** `check` fails on a value that cannot be computed.
- **figma.** A file built before needs one run with `--allow-breaking` where a computed value moves to its modifier's collection. A FigCraft file that holds an easing cannot be opened by FigCraft 0.20.0.
- **ui.** New colours and one new token.
- **gosfuig.** `flat` is gone, and families with a pin off their hue change colour, once.

## Not in force yet

**29a, npm publishes only what is on `main`.** The workflow is written, on the branch `r12-publish` of house and gosfuig, and is not merged. The environment `npm` must first exist on each mirror, and npm must trust it. A GitHub environment judges a run only by the name of its ref, so the run starts from `main` and looks for the tag there. Whoever can push to `main` can still publish.

**30g.** The two names are on the purity list and in the seven mirrors' secret. They remain in figma's public history before 23 November 2026.

## Not measured

figma 0.3.0 was packed, installed in an empty project and run headless on FigCraft 0.20.0 and 0.21.0, on a new file and on one built by 0.2.1. Not measured: everything in Figma itself, the running FigCraft app, Firefox and Safari, and the new publish workflow on GitHub.

## gosfuig: rulings 25a, 26b, 27c, 28a, and its part of 29a

**Status:** done, in gosfuig 0.5.0. The repository has no `decisions.md`, so its entry is here.

**25a. The file wins.** The studio reads a config's `families` always. Its own block under `$extensions` only adds what a family cannot say, such as "chroma is auto", and only for a family that a save of the block's state would write as the file has it, whatever the order of the fields, numbers rounded to six decimals, or a default step count left out. After a load, the note names first the families whose steps, colors or pins the studio cannot show as the file gives them. The next save still writes those as the studio shows them.

**26b. A pin's hue counts by its chroma.** Between two anchors the hue is weighed by chroma: a pin by its own, a free end by the family's highest. There is no threshold and no option. Between two pins the family's own hue counts too, by the chroma the two lack together: without it, white and a near-black turned a blue family pink. That goes beyond the weighting first planned, and is put to the maintainer. Lightness and chroma are routed as before, and every pin stays exact. The note no longer reports a hue for a pin under 0.01 chroma.

**27c. The template `flat` is removed.** It failed the contract at every hue tried. The other three pass at all 72, and a test holds them to it.

**28a. A house style keeps the chroma** when two families or more all state the same one. A palette of one family saves none, since its number may come from one brand's color.

**29a.** gosfuig's new publish workflow waits on the branch `r12-publish`. It starts from `main`, publishes only a tag that is on `main`, and keeps installing and testing out of the job that can mint the token. It must not be merged before npm trusts the environment `npm`.

**What breaks.** Families with a pin off their hue change color, once. A family whose pins lie on its hue does not move. Some families with a near-black pin lose a pass of the contract that they had because the wrong hue was darker. `--template flat` exits 1, and `findTemplate('flat')` gives `undefined`. A saved house style can now set chroma, which turns a family's automatic chroma off in the studio. Whoever edited `families` by hand and relied on the studio ignoring it will see the edit.

**Measured, 0.4.0 against this, before the review's correction of 26b.** 8 near-blacks at 72 hues, 576 families: the median hue drift at step 500 falls from 52.8 to 5.6 degrees with no step given (11 passes lost), and from 49.4 to 4.8 when pinned at 950 (67 lost, 1 won). 3000 random pins within 40 degrees of the hue: 2803 families move, 4 passes lost and 9 won. Every pin is exact. The unpinned default stays at 4.72 at worst. The load note was checked by hand in the browser. The shell of the workflow's `release` job was run on seven cases in a scratch repository.

**Not measured.** The workflow on GitHub, and npm's side of it.

**The cost in contrast, after the review.** With white at 25 and a near-black at 950, the families that pass the contract are 1390 of 2000, against 1853 in 0.4.0. The tool reports each failure.

What the build left to decide is in [plan-2026-12-24-questions.md](./plan-2026-12-24-questions.md).

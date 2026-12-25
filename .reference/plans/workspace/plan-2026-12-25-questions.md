# Questions left by the eighteen answers and the documents

Raised by the coders, the writers and the readers on 24 and 25 December 2026. None blocks anything: each says what the released code does today. The recommended option comes first. Answer by number and letter.

## Green where the real run fails, or silent

1. **figma, a dry run that finds trouble.** It lists a `breaking:` step, or a file that drops its layout, and exits 0. In a job the check is green, and the build after it stops.
    - a. Exit 1, as `--prune --dry-run` does already.
    - b. Keep 0. A job reads the output, as the guide says.
2. **figma, a renamed or deleted component.** The old set stays in the file, and only `--prune` says so. Variables and styles left over get a note in every run.
    - a. The same note for sets and artboards.
    - b. Leave it to `--prune`.
3. **figma, a library that is only enabled in the file.** A `sync` of the same tokens goes through and makes a second set of everything. The next `--use` run then stops at each name.
    - a. Stop the sync, as it stops once something has been taken from the library.
    - b. Leave it. The skill warns of it.
4. **postcss, a token with no value in one context**, where another modifier gives it one. The value of the page stays there, wrong, and nothing is said. Older than this round.
    - a. A warning, which stops no build.
    - b. An error under `'throw'`, like its neighbours. Some builds that pass today would stop.
    - c. Leave it. `check` lists the token as incomplete.
5. **postcss, a group that loses its mixin.** One key that is no CSS property, such as `scale-factor`, and the whole group gets none, without a word.
    - a. Warn, and name the key.
    - b. Leave it, as the guide says now.
6. **postcss, `bind: 'chain'` and a composite.** A token refers to a whole shadow that two modifiers change. One of its members can be wrong, and nothing is said.
    - a. Give it the warning the others have.
    - b. Leave it.
7. **query, `check` under the default build** passes some documents that `--build product` refuses, because the fault shows only where two contexts meet.
    - a. Print a line that says what was not looked at.
    - b. Leave it, as the guide says now.
8. **FigCraft, a size outside a limit that is a token**, such as width 30 with a `minWidth` of `{space.lg}`. It is written again on every run.
    - a. Refuse it, in the FigCraft run only.
    - b. Leave it.

## Safety and access

9. **The skills let an agent run any shell command without asking**, `--allow-breaking` and `--overwrite-drift` included: their `allowed-tools` says `Bash`.
    - a. Allow only the commands that read, such as `toghen-query` and `toghen-figma check`. The others ask first.
    - b. Keep it. Fewer questions while working.
10. **ui, a disabled chip or row still answers a click.** Each page has to check for it.
    - a. Stop the click in the component.
    - b. Leave it to the page, as the guide says.

## Names and documents

11. **Words the specs use and nobody settled:** *chain* (a token's value across contexts), *link* (one modifier's say in it), *hole* (a combination where nothing gives the value), *home modifier*, *fall-through*.
    - a. Settle *chain*, *link* and *hole* in lib's glossary. Say the other two in plain words.
    - b. Settle all five.
    - c. Leave them as they are.
12. **gosfuig's README has 7,400 words** and does four jobs.
    - a. Split it as the other packages are, with a `decisions.md` of its own.
    - b. Leave it whole.
13. **The forge pages.** The Codeberg organisation and house have no description, and gosfuig on GitHub does not say that it is a mirror.
    - a. Set all three. The texts are ready, and you see them first.
    - b. Leave them.

## Confirm what the code does

14. **gosfuig, a gray ramp that turns by less than half of the way** to a pin's hue gets no note.
    - a. Keep it. More notes would say little.
    - b. Say it too.
15. **lib, `check()` on a document broken only where two contexts meet** sometimes throws, and names the token.
    - a. Keep it: the document is broken.
    - b. List it instead.
16. **postcss, the polyfill's `preserve: true`.** The guide showed it without a reason. It shows the default now, which writes less CSS.
    - a. Keep the default.
    - b. Go back.

## Small repairs, all together

17. Font names of two rare shapes that lose their quotes; `.blueprint.kdl` read as a component file; an unknown type name in a conventions file, which matches nothing; faults of a component file that the tokens alone show, found only by a run; a needless chain warning under `'resolve'`; two operation names and one export that nothing uses; an error of lib that does not name the mode.
    - a. Do them all in the next round.
    - b. Leave them written down.

## Answers

Given on 25 December 2026: "all recommendations, go". So 1a, 2a, 3a, 4a, 5a, 6a, 7a, 8a, 9a, 10a, 11a, 12a, 13a, 14a, 15a, 16a and 17a. For 13 the texts are shown first, as the option says.

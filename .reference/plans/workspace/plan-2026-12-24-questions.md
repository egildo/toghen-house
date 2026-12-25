# Questions left by the build of the rulings

Raised by the coders and the reviewers on 24 December 2026. None blocks anything: each says what the released code does today. The recommended option comes first. Answer by number and letter.

## Shipped, and to confirm

1. **gosfuig, the hue between two dull pins.** Ruling 26b weighs a pin's hue by its chroma. With white and a near-black pinned, a blue family still turned pink. So 0.5.0 also counts the family's own hue, by the chroma the two pins lack. It goes further than the ruling's words. The cost: with those two pins, 1390 of 2000 families pass the contrast contract, against 1853 in 0.4.0, and the tool reports each failure.
    - a. Keep it. The blue family stays blue.
    - b. Take it back. The ramp follows the pins alone, and can turn pink.
2. **gosfuig, a palette of one family** saves no chroma in its house style, because the number may be one brand's.
    - a. Keep it so.
    - b. Save it, since "every family has the same" is true of one.

## Wrong today without a word

3. **CSS, two modifiers that both write a token as a value**, with `references: 'var'` and no `bind`. Dark makes `t` white, compact makes it black: the later block wins, and nothing is said. Under `'resolve'` the plugin warns.
    - a. Warn here too. Many existing builds will gain warnings.
    - b. Leave it, and say so in the reference.
4. **CSS, a token that only two modifiers together change.** Compact points `t` at `rule`, dark changes `rule`: where both apply, `t` keeps its old value, and nothing is said.
    - a. Warn, and name `bind: 'chain'`.
    - b. Leave it, and say so in the reference.
5. **Figma, a computed value that is wrong only where two modifiers act together.** No collection can hold the right one.
    - a. Warn.
    - b. Leave it, as the reference says today.
6. **FigCraft, component files that pass the check and never settle**, such as a frame that hugs its width with a child that fills it beside another. Every run writes them again, or calls its own work a hand edit.
    - a. Refuse the measured pairs in the check, as ruling 31 does for sizes.
    - b. Warn, and build.
7. **FigCraft, a file that drops `layoutMode`.** The layout stays, and the children's `x` and `y` are written on every run with no effect.
    - a. Stop, and say so.
    - b. Turn the layout off.
8. **gosfuig, a gray family with a dull pin of another hue** can turn from cool to warm, and the note says nothing.
    - a. Say it in the note.
    - b. Leave it.

## A choice of behaviour

9. **Figma, a renamed document.** `Kit 2.0` becomes `Kit 3.0`: a second base collection is made, and the component files stop. Since 0.3.0 the message gives the way out, `--collection "Kit 2.0"`.
    - a. Keep the message.
    - b. Take the old collection over by itself. Another document that shares token names looks the same, and would lose its variables.
10. **Figma, a component with no hover that refers to one that has it.** `small.bg` is `{button.bg}`: in the mode hover, `small` shows the button's hover colour.
    - a. Keep it: `small` follows the button in full.
    - b. Hold the button's colour at rest. Files that work today would change.
11. **CSS, a part whose text style has a letter spacing in one context only**, in a group with its own `letterSpacing`. In the other contexts:
    - a. The part shows `normal`, as 0.4.0 does and as ruling 9 reads.
    - b. It shows the group's own letter spacing.
12. **The plugin, a style renamed by hand** gives two rows, an update and a warning. A variable gives one.
    - a. One row, with the sentence on it.
    - b. Leave two.
13. **The plugin, loading the document that is already loaded** clears the picture of the tokens, so a sync from the command line does too.
    - a. Keep the picture when it is the same document.
    - b. Clear it, as today.
14. **lib, a `$type` at the root of a file against one that comes by `$extends`.** The standard puts the inherited one first; lib does the reverse, and then refuses the token.
    - a. Follow the standard.
    - b. Keep it, as a written limit.
15. **lib, a group with a `$type` other than that of the group it extends.** The standard leans towards calling it an error. Today it is silent.
    - a. List it in `check()`.
    - b. Refuse it.
    - c. Leave it.
16. **query, a token whose type changes between contexts.** CSS can write it, Figma cannot, and `check` says nothing.
    - a. Name it in `check`, which still passes.
    - b. Make `check` fail.
    - c. Leave it to figma, which warns.
17. **postcss, ruling 37's error under `'throw'`** cannot be silenced by someone who has written the combination by hand.
    - a. Leave it: `bind: 'chain'` answers it.
    - b. Add a way to say that the combination is handled.
18. **The mirrors' `main` is not protected.** Once ruling 29a is in force, whoever can push to `main` can publish.
    - a. Protect `main` on the six mirrors that publish, together with 29a.
    - b. Leave it: today one person pushes.

## Answers

Egildo, 24 December 2026, in his words: "all recommendations taken".

So *a* for all eighteen. 1, 2, 9, 10, 11 and 17 confirm what the released code does. 18 goes in together with ruling 29a, once npm trusts the environment `npm`.

Built and released: [plan-2026-12-25-answers-built.md](./plan-2026-12-25-answers-built.md).

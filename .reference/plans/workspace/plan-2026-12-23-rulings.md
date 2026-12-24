# Plan: the rulings of 23 December 2026

**Status**: Answered on 24 December 2026. The work is being planned.

## Where this comes from

The review of December 2026 left 34 findings that no written rule settles. The rulings still open from November were read again beside them, against the code as it is today, and the two lists became one of thirty. The review of the fixes and of the documents added nine.

## The whole picture

Almost all of them ask one thing: what does Toghen do when it cannot do exactly what was asked? Four sentences answer it, and the recommendations apply them.

- **At the door.** What the standard allows works. What it forbids, or Toghen cannot do yet, is refused at load, by name. (1 to 7)
- **A value is one thing.** It is replaced whole, never in part. (8, 9)
- **The output is right, or the tool says it is not.** (10 to 14)
- **The file is the source.** A run may take, write over or delete, but never in silence, and a loss needs the breaking flag. (15 to 21)

The second sentence is new. The other three are already in the constitution or in the packages' decisions.

## Questions

In each list, *a* is the recommendation.

### lib

1. **A dot in a document's name.** `Kit 2.0` loads, and then no token of it can be read, in any package.
   - a. lib writes the dot as a hyphen in the collection's name. A valid name works, and only lib changes. The collection then reads `Kit 2-0`.
   - b. Refuse it. Simplest, but the standard allows the name.
   - c. Support dots everywhere. Cleanest, and it changes four repositories.
2. **A dot in a token's name**, such as `1.5` in a spacing scale. The standard forbids it. The plain value reads right, but lib answers that the token does not depend on density when it does.
   - a. Refuse it at load, and suggest `1_5`. No wrong answers. Scales written so must be renamed.
   - b. Load it, and list it in `check()`. Nothing breaks, and the answers stay wrong.
   - c. Support it, with an escape in paths. Every path becomes harder to read.
3. **Three forms lib does not support**: `$extends`, `$root`, and a `$ref` in place of a token or a group. `button-small` extends `button`, and the inherited `gap` vanishes without a word.
   - a. Refuse them by name. A missing token is found at load. Some valid files from other tools stop loading.
   - b. Load, and list them in `check()`. Softer, and easy to miss.
   - c. Support them now. The right end, but a feature of its own.
4. **Two mistakes lib lets through.** With `resolutionOrder` misspelt, the document loads empty and `check` passes. With contexts `dark` and `Dark`, one gives the other's values.
   - a. Refuse both. Each is a mistake, and the message can say which. A document with such twins must rename one.
   - b. Refuse the first; for twins, the exact spelling wins. Nothing is lost, but input is matched regardless of case everywhere else.
   - c. Leave both.
5. **A context named `default` that is not its modifier's default.** Contrast has `high`, its default, and `default`. Asking for `default` gives `high`, and the CSS block is left out.
   - a. The word means the context of that name; leaving the mode out means the default one. Both adapters become right on their own.
   - b. Refuse the name. Simple, but the name is valid.
   - c. Only correct the reference.
6. **The type of a group loaded by fragment.** From `color.tokens.json#/color` the group's `$type` is lost, so `"not a colour"` is accepted as a colour.
   - a. Each source hands its type down to its own tokens. Right also when two fragments meet in one set.
   - b. Read the type at the root of the set. Less code, but the second fragment's type replaces the first's.
   - c. Refuse such a fragment. The reference teaches this form.
7. **`check()` calls a token clean that throws on every read.** `btn.pad` is a dimension that refers to `8px 12px`. This also closes the older question on a list placed inside a string.
   - a. List both, in a list of their own. `check` then keeps its promise. A green check may turn red.
   - b. Say in the reference that `check()` looks at references only.
8. **Whole or merged: what a context does to a value.** Veil is white at half opacity. Dark says only black, and the result is black at half opacity, still carrying the hex of white.
   - a. Replace the value whole, as the standard says; `$extensions` keep merging. The partial case leaves lib altogether. A dark shadow that gives only its colour must then be written in full. No document in these repositories relies on the merge, except a test of it.
   - b. Merge, but treat a colour as one value. Short overrides stay, with an exception to remember.
   - c. Leave it.

### postcss and query

9. **A text style on hover that leaves out letter spacing.** At rest it is `0.02em`. The hover style does not mention it, and `0.02em` stays.
   - a. Back to `normal`: the hover style is a whole value, as in 8. To keep the spacing, state it.
   - b. Keep the rest's. Shorter files, but a style then means different things in different places.
10. **`t()` inside `@property` or `@font-face`.** CSS allows no `var()` there, so the browser drops the rule and the build says nothing.
    - a. Write the plain value. It works with no change by the author. It does not follow a context, and nothing could there.
    - b. Report it, and ask for `as value`. Explicit, and one more thing to know.
11. **Reading one part of a border.** On hover the border goes from 1px to 2px. `t(button.border)` follows, and `t(button.border.width)` stays at 1px.
    - a. Warn at such a read, and say it in the reference. Someone who wants the resting width gets a warning too.
    - b. Make the parts follow. Complete, but at least three more declarations for each border, in every stylesheet.
    - c. Only say it in the reference.
12. **Two modifiers written with `light-dark()` on one token.** Theme and contrast both change `bg`. The pair written is right in some documents and wrong in others.
    - a. Take the pair from both light and both dark. Always right, and nothing is refused.
    - b. Refuse when the pair would be wrong.
    - c. Always refuse. Simplest, but it stops documents that work today.
13. **A token a mixin cannot write**, such as a gradient. It is left out with a warning, and the stylesheet shows no trace.
    - a. Leave a comment in its place, as for a context that cannot be written. It can be found later. One more line of CSS.
    - b. Keep the warning alone.
14. **A name with a space in a query.** `brand colors.dark blue` cannot be asked.
    - a. Double quotes, in the prompt and in sessions. Works everywhere. A little more grammar.
    - b. Quotes in the shell only. Sessions could not test it.
    - c. Not supported, and said in the guide.

### figma

15. **Replacing one of ten modes.** Figma's limit is ten. Swap one brand for another and the plan asks for an eleventh, which Figma refuses halfway.
    - a. With breaking steps allowed, delete the old mode first, only at the limit. One run settles it. If the run stops in between, the next one finishes.
    - b. Stop, and ask for two runs. Safest, and slower.
    - c. Rename the old mode. Frames pinned to the old brand then show the new one, in silence.
16. **Two documents with a `theme` in one Figma file.** Each sync takes the other's variables without a word.
    - a. Take them, with one warning that names the other document. A renamed document, `Kit 2.0` to `Kit 3.0`, keeps working. The two can still fight, in plain sight.
    - b. Stop unless a flag allows it. No fight, but every rename needs the flag.
    - c. Leave them alone. A rename then doubles every variable.
17. **Variables whose token was deleted** stay in Figma, and the sync says `unchanged`. The same for styles.
    - a. `--prune` covers them, as it does components: the dry run lists them, and removal needs the breaking flag. Every sync also says how many are left over.
    - b. Every sync removes them, behind the breaking flag. Nothing to remember, but a layer bound to one loses its variable sooner.
    - c. Only count them.
18. **A component set's description edited by hand** is written over in silence.
    - a. Write over it, and say so. The set's definition belongs to the file. The hand-written text is lost.
    - b. Keep it until told otherwise, as for a layer. The purer rule, at the price of a new record on every set.
19. **A child that stretches with its parent.** Toghen changes the parent's padding, the child resizes, and every later run calls it a hand edit. Seen in FigCraft, not measured in Figma.
    - a. Write the child's declared size again in the same run. An update equals a fresh build. A few more writes.
    - b. Accept the computed size as the new record. Fewer writes, but the file and the design differ.
20. **What Figma's variables can now hold**: a colour's opacity, with its unit now documented as a percentage, and durations and easings.
    - a. Opacity now, motion later. Opacity is a small change. Nobody has asked for motion, and how Figma reads an easing back is not measured.
    - b. Both now.
    - c. Neither.
21. **Slot limits in FigCraft**, such as "one to three items". From 0.21.0 FigCraft can hold them, and Toghen keeps them only in its own notes.
    - a. Write them where the version allows. Older versions keep working. Two paths to maintain.
    - b. Require 0.21.0. One path, but Homebrew's command line on this Mac is 0.20.0.
    - c. Only correct the docs.

### The plugin's screen

22. **Two places where the code breaks the rulebook.** Four drifted tokens count as `4 skip` and `4 drifted`, and one event should count once. Any run wipes the picture of the tokens, which should survive with its date.
    - a. The code follows the rulebook. The picture may be out of date, and it says when it was taken.
    - b. The rulebook follows the code. No work, and two rules written from real defects get weaker.
23. **Three sign-offs in the rulebook.** The status bar keeps the connection and the size switch. The "Allow breaking steps" checkbox stays under the rows it permits, as an exception. "Selection" becomes "Apply", the pane's name today.
    - a. Yes to the three.
    - b. Name the one to refuse.
24. **Contrast in the plugin.** WCAG asks 4.5 to 1. The faint words have 2.5 to 2.8, the primary button 3.5, the green CREATE label 3.3 in light.
    - a. Raise all three, with a before and after picture before it is merged. Readable, and the faint words become less faint.
    - b. Raise the button and the green, and leave the faint words.
    - c. Leave them.

### gosfuig

25. **When the file and the studio disagree.** A blue family with `#111111` pinned opens as gray, and the note says "loaded". A hue edited by hand in a studio file is ignored, and the next save erases it.
    - a. The file wins, and the studio names the families it could not show as they are. One rule for the studio and the command line.
    - b. Refuse such files. Safe, and stricter than needed.
    - c. Only correct the README.
26. **A near-black pulls the hue.** With `#231f20` as the darkest step, a blue ramp turns purple in the middle. With an exact gray it stays blue.
    - a. Below a threshold of colourfulness, a pin does not pull. Only palettes with near-grays move, and they move once.
    - b. Weigh by colourfulness everywhere. More elegant, and every palette with a pin moves.
    - c. Leave it.
27. **The template `flat` fails the contrast contract** at all 72 hues tried: 4.01 where 4.5 is needed.
    - a. Widen its ramp. It then passes everywhere, at 4.63 at worst. Palettes that use it change colour.
    - b. Say so in its description. Nothing moves, and a built-in breaks the first promise.
    - c. Remove it.
28. **Saving a house style drops the chroma curve.**
    - a. Save it when every family has the same one. It is then the house's, not one brand's.
    - b. Never save it, and say so.

### Releases, and the small ones

29. **Two doors to npm left ajar.** gosfuig installs and tests in the same job that may publish, so a dependency's code could publish. And in every package a tag that is not on `main` publishes all the same.
    - a. Close both: gosfuig takes house's two-job workflow, and a tag must be on `main`. A patch from an old branch is no longer possible. The check of the tag has to be a rule of the GitHub environment that npm trusts: a step in the workflow can be edited out in the tag itself.
    - b. Only gosfuig.
    - c. Leave both.
30. **Seven small ones, one yes.** "30 yes", or "30 yes, not d".
    - a. lib accepts both spellings of the Resolver's version, `2025-11-01` and `2025.10`, since the standard's text and its schema disagree.
    - b. A colour with alpha `none` becomes transparent, as in CSS. Two rarer rules of `color-mix()` are listed as limits.
    - c. `maxLines` without truncation is an error for Figma, which drops it, and stays valid for FigCraft.
    - d. The docs shipped with figma link to Codeberg by full address.
    - e. ui and figma declare the licence `MIT AND OFL-1.1`, since they embed fonts under the second.
    - f. Two things stay as they are, and the docs say so: ui's `cursor` tokens, for which the standard has no type, and the lock written before the check with `--use`, since what it records is true either way.
    - g. The two project names the November review found go on the purity list, and in the mirrors' secret.

### Nine that came from the review of the fixes and of the documents

31. **A component file that says two things about one size.** `width=200` beside "fill the parent"; "fill" on a layer placed by hand; a size outside its own minimum or maximum; a text that sizes itself and is also given a size. In FigCraft each of these is written again on every run, or reads as a hand edit.
    - a. The check refuses the pair, and names the line and both fields. Files written that way must drop one.
    - b. The size is ignored, with a warning. Nothing stops, and the file keeps a line that does nothing.
    - c. Leave it.
32. **Auto layout values on a frame that has no auto layout**, such as `itemSpacing` with no `layoutMode`. FigCraft turns auto layout on when one is written, and some mixes never settle.
    - a. The check refuses them, as it already refuses "fill" and "hug" there.
    - b. FigCraft is not sent them. The file keeps a line that does nothing.
    - c. Leave it.
33. **A hand edit that makes the file's change impossible.** A person takes a frame off its grid; the file then adds a child with a cell. The hand edit is kept, and every run stops half-way with Figma's own error.
    - a. The run sees it before it writes anything, and names the layer and `--overwrite-drift`. A small piece of work of its own.
    - b. Leave it.
34. **An instance that becomes another component keeps the old one's untouched text**: a Badge that becomes a Chip still says "Badge".
    - a. Leave it, and say it in the guide.
    - b. Write the new component's default wherever the old default still shows.
    - c. Reset the instance and write the file's values again. It would also undo what a person set there.
35. **In CSS, a token that points elsewhere and lands on the same value.** Dark changes `ink`, and changes what `line` points to, and `line` comes out equal. `line` is left out of dark's block, and then follows `ink` to the wrong value. It happens only with references written as variables and without chains.
    - a. Write the token too, where what it pointed to changes. A few stylesheets gain a line.
    - b. Write every token whose text differs. Simpler, and more output changes that was already right.
    - c. Leave it, and say so in the reference.
36. **A style renamed by hand in Figma keeps its new name**, and then every component file that uses it stops with "names no text style". A renamed variable gets its name back on the next sync.
    - a. A style gets its name back too, with a line that says so. One rule for both. A name chosen by hand is lost, as it is for a variable.
    - b. The name stays, and component files find the style by Toghen's stamp instead of its name. Nothing chosen by hand is lost, and the file and Figma use two names for one thing.
    - c. Leave it, and say it in the guide, as today.
37. **In CSS, a token that one modifier changes and a second gives back as it was.** Dark makes `t` red, compact sets it to its default again. Where both apply it should have its default, and it stays red, with no warning, because compact's block leaves out a value equal to the default. With `bind: 'chain'` it is right.
    - a. Warn, and name `bind: 'chain'`, as the plugin already does for a member and for a text style. A build under `'throw'` can then fail.
    - b. Write the value in the second block too. Right on one element, and wrong again where the blocks are nested the other way.
    - c. Leave it, and say so in the reference.
38. **In Figma and FigCraft, a value computed from a token that a context changes.** `bg.mixed` is `color-mix(in srgb, {bg.base} 80%, black)`, and dark changes `bg.base`. A plain reference becomes an alias and follows the mode. A computed value cannot be an alias, so the variable holds one number, the default's, and is wrong in dark. The CSS is right. Since figma 0.2.1 the plan warns of it.
    - a. Put the variable in the modifier's collection, with a value for each mode, when one modifier changes what it is computed from. Right in every mode with nothing written by hand. In a file already built the variable moves collection, which is a breaking step, once. Two modifiers at once keep the warning.
    - b. Leave the warning. The person writes the computed token again in dark's file. Nothing moves.
39. **In FigCraft, an opacity set by hand beside a colour that a variable gives.** Your ruling 8a of October says that such a paint is compared by its variable only, in both targets, so the hand change is not seen. figma 0.2.1 already departs from it in FigCraft: to repair the translucent colours that older versions painted too faint, it reads that opacity, and so it also keeps and names one set by hand. This was built before it was asked. In Figma 8a stands as it was.
    - a. Keep it, and record 8a as narrowed to Figma. A hand change is told, as everywhere else, and `--overwrite-drift` takes it back.
    - b. Back to 8a: the run still repairs the old faint colours, and says nothing of a hand change. One rule for both targets, and a hand change stays unseen.

## Closed on the way

- **Font weights in Figma**: ruled on 20 December 2026.
- **Whether `CLAUDE.md` is tracked**: no repository tracks it any more, and gosfuig's commit is pushed.

## Answers

Egildo, 24 December 2026, in his words: "1a, 2a, 3c, 4a, 5a, 6a, 7a, 8a, 9a, 10a, 11a, 12a, 13a 14a 15a 16a 17a 18a 19a 20b 21a 22a 23a 24a 25a 26b 27c 28a 29a", "30 yes", "31a 32a 33a 34b 35a 36a 37a 38a 39a".

So *a* everywhere, but for **3c**, **20b**, **26b**, **27c** and **34b**. Of 30, all seven.

Built and released the same day: [plan-2026-12-24-rulings-built.md](./plan-2026-12-24-rulings-built.md). Of 29, the workflow is written and waits for npm.

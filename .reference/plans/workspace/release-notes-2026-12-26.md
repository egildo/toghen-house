# Release notes, 26 December 2026

lib 0.4.3, postcss 0.4.3 and figma 0.3.3, each since the version before it. query and ui did not change; query shows lib's new message once it has the new lib. Nothing here was measured in Figma itself, in the running FigCraft app or in a browser.

---

## @toghen/lib 0.4.3

**What changes**

- An error for a value that its type refuses now also names the modifier and the context the value is written in: `Token "ds.space.md" (mode "density=compact"): …`. `contextsOf()` gives it, and `check()` gives the same one.
- A value of a set is written in no context, so its message names the token alone, as before. Where a context changes the token's type to one that refuses the value, the message names that context.
- The context named is where the value is written. That mode alone may still resolve, where another modifier covers the value at its default.

**What may break**

- Code that compares the whole text of this error. The class is still `InvalidTokenError`, and the reason after the colon is the same.
- What is accepted and what is refused does not change.

---

## @toghen/postcss 0.4.3

**What changes**

- **A wrong value in the CSS is repaired, under `references: 'var'`.** It is about a member, such as a border's width, that a token takes from a whole other composite. Example: `card.border` is `{line.thin}`, whose width is `{w}`. Dark halves `w` and makes that width `calc({w} * 2)`. The width is the same, but the page showed half of it. Dark's block now writes the member. `@toghen declare` does the same.
- **Where that line would take away a value that is right beside another modifier, it is not written.** The CSS stays as it was, and a warning says so: `--card-border-width is wrong in context 'dark' of 'theme'. …`.
- **Two more warnings for such members, under `'var'` without `bind`.** One is for a modifier that points a token at a composite which a second modifier changes. The other is for a second modifier that gives the value by default, and so leaves it out of its block. Each names the property and the way out. They never stop a build.
- **A token with no value by default is judged by its type in any context.**
  - A false alarm on a font family whose name needs quotes is gone. It could stop a build under `onUnresolved: 'throw'`.
  - A text style that was wrong with nothing said is now reported, under `references: 'resolve'` with `typography: 'font'`.
- The guide has a recipe for a build that has no PostCSS step: Bun, Rspack, or a script that calls Lightning CSS. Vite does not need it.

**What may break**

- **The stylesheet can change under `'var'`,** by a few added lines. In random documents made to provoke the fault, 61 stylesheets of 1,200 changed. lib's five examples and the tokens of `@toghen/ui` give the same CSS and the same warnings. Under `'resolve'` the CSS does not change.
- **A build under `onUnresolved: 'throw'` can stop where it passed:**
  - on a text style that was wrong before with nothing said;
  - on a member with a `calc()`, which is now compared as its own text. Some of the older messages, *gives it back as by default* among them, now come where they were missing.
- **A build under `'throw'` can pass where it stopped.** The false alarm on font families is one case. Another is a member that dark's block now holds: a later block wins over it, and that is only a warning.
- **A script that allows no warning** may meet the new ones.
- **Nested elements.** An element that sets dark alone, inside one that sets compact, can now show dark's own line in place of the value it inherited from compact. Any token that both modifiers change already did this. On random documents 178 such values became right and 18 became wrong, 15 of them with no message.

**Still not said**

- A value that takes three modifiers together to go wrong.
- Some values beside a modifier written with `light-dark()`: compact gives a token a literal colour, and a later dark gives the default's text again and changes the token in it.

---

## @toghen/figma 0.3.3

**What changes**

- **A value the target cannot bind takes the modes the layer stands in.** Such values are `x`, `y`, a dash pattern, a line height that is no pixel value, the parts of a gradient or a shadow with no variable, and, in Figma, a colour's alpha. They were always written at the defaults, also inside a frame pinned to dark. The report now names the modes: `… is written as its value in theme=dark density=compact`. A layer in no pinned mode is written as before.
- **A set already built is corrected by its next run,** with `--skip-unchanged` too.
- **An opacity a person set by hand on a bound paint in Figma stays.** The run corrects it only where it is still the one Toghen left.
- **Each set and artboard records the token document it was built from,** by the document's name. `--prune`, and the note of what no file declares, leave another document's alone.
- **A run warns when it takes a set or an artboard another document built,** in `components` and `sync`, dry or real. The exit code does not change.
- **FigCraft: a minimum over a maximum is refused where one of the two is a token** and the other a literal. FigCraft never settled on such a file.
- **FigCraft: a limit that is a token is read in the modes the layer stands in.** Some files that settle were refused, and some that never settle passed.
- **FigCraft: the first run that copies in a library's component knows the modes it is pinned to.** Only the second one did.
- **A refused value is named with its context** in the variable plan. It also no longer stops the whole sync where another token is computed from it: that one token is left out, with a warning.

**What may break**

- **`--prune --allow-breaking` on token files with no `--name` now stops, exit code 1, before it writes.** This holds for `variables`, `sync` and `components --resolver`, for one token file as for several, and also when there is nothing to remove. The message gives the name in use: pass it with `--name` to keep everything as it is. Resolver documents are not stopped.
- **A dry run does not fail for that missing `--name`.** It says it in a `note:` line, and its exit code does not change for it.
- **`components --prune` without `--resolver` removes no set that records a document.** It says so in a warning, and the exit code does not change. A job that reads only the exit code does not notice.
- **FigCraft refuses some files it built before:** those with a minimum over a maximum as above, and those with a literal size outside a limit in a pinned mode. The line says what to change.
- **A value that Figma cannot take in a pinned mode alone now stops that file.** `check` reads the defaults only, so it passes it. A `sync` then stops at that file after the tokens and the files before it are written; with `--figcraft-file` nothing is saved.
- **A job that relied on the stop for a refused value will no longer see one:** the sync leaves out that token, warns and exits 0.
- **The first run after the update reads every set and artboard once,** with `--skip-unchanged` too.

**Once, after the update**

- Sets built by 0.3.2 or earlier record no document. Where two systems are built into one file, build both once before you prune, and read what the dry run lists. A set no file declares any more gets no record, so either system lists it.
- Do not run 0.3.2 on the file again: it drops the record of each set it writes.

**Limits**

- Two documents of one name count as one. A renamed document is another one: prune before you rename.
- A mode a person pins by hand is not read. A pin the file stops writing stays on the layer and counts as one of those: bound fields follow it, and written values go back to the defaults.
- In Figma, an alpha that the tokens change later does not reach a layer in no pinned mode, as before.
- The plugin's Build pane gives no warning when it takes another document's set. Its Apply pane still writes values at the defaults.

# Plan: Toghen for builds without PostCSS

**Created**: 25 December 2026

**Status**: Ruled on 25 December 2026. Only the recipe in the guide is to be written. See *Answer*, at the end.

**Input**: Egildo, 25 December 2026: "send another agent to start planning the lightningCSS plugin".

**Before this**: [the plan of 23 November](./plan-2026-11-23-lightningcss.md) and its ruling, "1a 2b 3a". This plan checks what changed since, and does not repeat what that one settled.

## Summary

1. It can be done now, and it is small: a prototype of 20 lines works.
2. The prototype is not a Lightning CSS visitor. It runs Toghen on the text first, then hands the result to Lightning CSS.
3. PostCSS is inside it as a library. The author never configures it.
4. So paths such as `t(gray.500)` and the mixins work as they are written today.
5. The 17 example inputs give the same bytes as PostCSS followed by Lightning CSS.
6. A true visitor still cannot read `t(gray.500)`: it receives the same thing for `gray.5`, `gray.50` and `gray.500`.
7. Few tools take a visitor at all. Bun, Rspack's built-in loader, Parcel's and Turbopack do not.
8. Of the four conditions of November, one is met, one is half met, two are not. The route proposed here needs neither of the technical two.
9. No one who needs it is on record. That is the one real reason to wait.
10. Recommended: a second entry in `@toghen/postcss`, not a new package. First a recipe in the guide, then the entry.

**How to read the evidence.** *Measured* means run for this plan. *Read* means seen in a tool's own source, docs or tracker, on 25 December 2026. *Assumed* means neither. The experiments were in a scratch folder, removed after the release of 26 December 2026; the trial of the wrapper is at the end of this file. They ran on Node 24.7, with Lightning CSS 1.33.0, Vite 8.4.6, Rspack 2.3.7, Bun 1.4.5, PostCSS 8.5.35 and `@csstools/postcss-mixins` 1.2.0. They used the built `@toghen/postcss` of `main`, 0.4.2.

---

## The four conditions, today

| Condition of 23 November | Today | Evidence |
|---|---|---|
| A consumer whose pipeline has no PostCSS | **Not met.** None is on record | Read: a search of the packages' docs and of the notes names none. Today's request names none either |
| A Lightning CSS release that fixes the visitor regression, #1065 | **Half met.** Fixed, not released | Read: the fix, [#1357](https://github.com/parcel-bundler/lightningcss/pull/1357), was merged on 24 November 2026, and [#1065](https://github.com/parcel-bundler/lightningcss/issues/1065) is closed. The latest release is still 1.33.0, of 20 July 2026. Measured: 1.33.0 still fails |
| Answers on paths and on mixins | **Not met.** Never asked | Read: questions 4 and 5 of November were left out by the answer "1a" |
| That round's fixes merged | **Met** | Read: both rounds of 23 November are merged in postcss's `main` |

Today's request may lift the wait. That is Egildo's to say: it is the first question.

The second and third conditions belong to a visitor. The route recommended here has no visitor, so it does not need them.

---

## Findings

### Lightning CSS today

- **Version.** 1.33.0 is the latest, five months old. About 328 issues are open. *Read: npm, GitHub.*
- **It is maintained.** Commits land every week, the last on 22 December. There is no date for the next release. *Read.*
- **The visitor API has not changed** since November, as there was no release. *Read.*
- **A visitor still cannot warn, and a declaration still carries no position.** *Read in November; the missing position measured again.*

### Which tools take a visitor

| Tool | Takes a visitor? | Where Toghen can run instead | Evidence |
|---|---|---|---|
| `lightningcss` called from a script | Yes | On the text, before the call | Measured |
| Vite, default setting | No: PostCSS transforms, Lightning CSS only minifies | As a PostCSS plugin, written in `vite.config.js`, with no other file | Measured |
| Vite, `css.transformer: 'lightningcss'` (experimental) | Yes. The minify step drops it on purpose | A Vite plugin before it, with a hole: see below | Measured |
| Bun | No. It has its own port of Lightning CSS | A Bun plugin, `onLoad` | Measured |
| Rspack, `builtin:lightningcss-loader` | No. Its config has no such field, and the maintainers [declined it](https://github.com/web-infra-dev/rspack/issues/7608) in July 2025 | A loader listed after it, which runs first | Read; the loader measured |
| Parcel | No. It passes on a fixed list of options, without a visitor | Its PostCSS step, which runs first | Read: `CSSTransformer.js`, default config |
| Turbopack | No. Its Lightning CSS is called from Rust | Its PostCSS step, or a webpack loader | Read: `process.rs`, docs |
| Tailwind | No. Its optimise step has fixed options | Before Tailwind | Read: `optimize.ts` |

- **This corrects November's plan,** which said that Parcel's and Rspack's configurations take a visitor. They do not.
- **Vite and Next.js install PostCSS themselves,** as their own dependency. *Read: npm.* A Vite user has it whether or not they ask for it.

So a visitor would serve two cases: a script that calls Lightning CSS, and one experimental setting of Vite.

### The first hazard: numbers in a path

What a visitor receives. *Measured.*

| Written | Received | Printed back |
|---|---|---|
| `t(gray.500)` | `gray`, 0.5 | `t(gray.5)` |
| `t(gray.50)` | `gray`, 0.5 | `t(gray.5)` |
| `t(gray.5)` | `gray`, 0.5 | `t(gray.5)` |
| `t(space.0)` | `space`, 0 | `t(space0)` |
| `t("gray.500")` | the string `gray.500` | unchanged |
| `t(gray\.500)` | the name `gray.500` | unchanged |

The first three are one and the same to a visitor. No cleverness can tell them apart.

| Way round | What it costs the author | Works? |
|---|---|---|
| Run Toghen on the text first | Nothing | Yes. Measured |
| Quote the path, `t("gray.500")` | A second way to write a path. Every such path is rewritten | A visitor receives it whole. Measured. `@toghen/postcss` refuses it today, so it would have to learn it too |
| Escape the dot, `t(gray\.500)` | The same, and harder to read | As above |
| Guess from the tokens that exist | Nothing, until a palette has both 50 and 500. Most have | No |

### The second hazard: mixins

Lightning CSS keeps `@mixin` and `@apply` and expands neither. *Measured again: Vite's build left `@apply --button;` in the file. Bun's moved it out of its rule.*

| Way round | What it costs the author | Works? |
|---|---|---|
| Run Toghen and the mixins polyfill on the text first | `@toghen mixins;` in each file that applies one, as today | Yes. Measured |
| A visitor that expands Toghen's own mixins | Nothing, but Toghen then maintains part of a polyfill | In part. On the tutorial's stylesheet the result is the same but for the order of declarations inside a rule. It needed the workaround for #1065. An `@apply` with a block arrives as loose pieces, and was not solved. Measured |
| Leave mixins out | No components | Not useful |

### The prototype: text first

`wrap.mjs`, 20 lines. It has three functions:

- `compile` runs Toghen and the polyfill on a text.
- `transform` does that, then calls Lightning CSS.
- `bundle` does it for each file as Lightning CSS reads it, so `@import` works.

*All measured:*

- **Same bytes.** All 17 example inputs, with default options, give exactly what PostCSS followed by Lightning CSS gives.
- **Numbers.** `t(gray.500)`, `t(gray.50)`, `t(space.0)` and `t(space.100)` are read right.
- **Warnings** come out in Lightning CSS's own `warnings` list, with file, line and column. Under `onUnresolved: 'throw'` the error has them too.
- **Source maps** point at the file the author wrote.
- **`@import`** works in `bundle`, in Bun and in Rspack.
- **Speed.** Toghen and the polyfill take 26 ms on the tutorial's stylesheet. PostCSS's reading and printing are 0.2 ms of that. Taking PostCSS out would not make it faster.
- **Size.** PostCSS and what it needs is about 0.7 MB on disk, and the polyfill 0.2 MB. Lightning CSS is 8.9 MB.

Three limits, also measured:

- **Vite with `transformer: 'lightningcss'` skips imported files.** Vite reads an `@import` from disk itself, so a plugin never sees it. `t(gray.100)` in an imported file came out as `t(gray.1)`, and nothing was said. Vite's default setting has no such hole.
- **A layer given on the import is not seen.** `@import "tokens.css" layer(tokens)` writes the contexts without their inner layers `defaults`, `theme` and `density`. `@layer tokens { @toghen contexts; }` inside the file writes them.
- **Comments are lost,** so `descriptions: 'comment'` does nothing. That is Lightning CSS, as today.

### How much of the plugin depends on PostCSS

- `index.ts` has 2,931 lines, about 2,070 of them code. **159 lines touch a PostCSS object.** *Measured by a text search, so approximate.*
- What the rest needs from PostCSS is short: the rules and layers around a directive, the property being written, which mixins the sheet applies, a place to report, and a mark for what was already written.
- What it writes is already plain objects, not PostCSS nodes. *Read.*
- The branch `nine-answers` adds about 65 lines to the same file, and no new kind of dependency. *Read.*

So a shared core could be cut out. It is work in the file every fix touches, and it buys only the absence of PostCSS from `node_modules`.

---

## The options

**(a) A visitor.** The author adds it to Lightning CSS's `visitor` option.

- Serves a script, and one experimental setting of Vite.
- Needs a new way to write paths, an expander for the mixins, the shared core, its own channel for warnings, and Lightning CSS's next release.
- For the author: numbered paths are written differently from everywhere else.

**(b) Text first, then Lightning CSS.** The prototype.

- Serves a script, Bun, Rspack, and anything else that lets a function change a file's text.
- Needs nothing new in the plugin. `index.ts` does not change, so the PostCSS output cannot.
- PostCSS is installed, but there is no PostCSS step to set up.
- It could later run on a shared core without PostCSS, and no author would notice.

**(c) A bundler plugin,** for Vite or for several tools through `unplugin`.

- In Vite it gains nothing over the default setting, and has the hole above with the other one.
- In Bun and Rspack it is (b) with five lines around it. The guide can show those lines.
- `unplugin` would be a new dependency to save five lines.

**(d) Not building it.** The guide shows the recipe, and no code is published.

- The author copies about ten lines. They must get four things right alone: the order, the `light-dark()` exclusion, the source map and the warnings.
- Costs a guide section and a test.

---

## Recommended route

**(b), starting with (d).** The recipe comes first, since it is useful by itself and is the text of the later docs. Then the code, as a second entry of the package that exists: `@toghen/postcss/lightningcss`.

**Why an entry and not a new package.**

- It is about a hundred lines around the plugin. It has the same version, the same tests and the same docs, so it cannot fall behind.
- A new package needs a repository, house's shared files, a section in the constitution and a release of its own.
- If it grows, it can move out later, and the entry stays as an alias.

**What the author writes:**

```js
import { transform } from '@toghen/postcss/lightningcss';
import { system } from './tokens/system.js';

const { code, warnings } = await transform({
  filename: 'app.css',
  code: css,
  minify: true,
  toghen: { system },
});
```

**The first version has:**

- `transform`, with Lightning CSS's own options and one more, `toghen`.
- `bundleAsync`, the same for a file with imports. The caller passes the function that reads a file, as lib's `load()` asks for one. The rule that the plugin assumes no filesystem then stands.
- `compile`, text in and text out, for Bun, Rspack and the rest.
- `light-dark()` kept as written, unless the author asks for its lowering.

**It leaves out:** a visitor, a Vite plugin, `unplugin`, the synchronous `bundle`, style attributes, WASM, and descriptions as comments. The last is refused with a sentence, since the comments would be lost in silence.

**Dependencies.** `lightningcss` (1.33.0 or later) and `@csstools/postcss-mixins` become optional peers. Who uses only the PostCSS plugin installs nothing new. If one is missing, the entry says which.

**How the output is kept the same:**

- `src/index.ts` is not edited. A stage that has to edit it stops and says so.
- The present golden files stay byte for byte.
- The entry is tested against the pair it replaces, PostCSS then Lightning CSS. The comparison covers every example input with every set of options the tests use.
- New tests cover what the pair cannot show: numbered paths, positions of warnings, the source map, imports, `light-dark()`, and a missing peer.

---

## Stages

Each ends at a gate. A stage that fails its gate stops the ones after it.

| Stage | What | Gate |
|---|---|---|
| 0 | `nine-answers` is merged. The questions below are answered | Egildo's word |
| 1. The recipe | A guide section in postcss, *When the build has no PostCSS*: a script, Bun, Rspack. For Vite: keep the default setting and list the plugins in `vite.config.js`. One test runs the script's recipe | `pnpm check`. Someone who has not read this plan follows it in an empty folder, and it works. **The work can end here** |
| 2. The entry | `src/lightningcss.ts`, its exports, the two optional peers, the tests above | `pnpm check`. `index.ts` and the golden files unchanged. The packed package installed in an empty folder, with the peers and without |
| 3. The docs | Reference, specs, a decisions entry. The recipe now uses the entry | A fresh reader. The purity check |
| 4. Release | A minor version of postcss. The pipeline skill gets the new build and its pins | Egildo's word, for each publish |

**A visitor stays a later path.** It waits for a user who needs one, for the Lightning CSS release with #1357, and for the answers on paths and mixins. The shared core belongs to that stage.

---

## Risks

1. **Nobody uses it.** No user is on record, and a published entry has to be kept. Stage 1 costs little and shows whether anyone asks.
2. **"Without PostCSS" may mean not installed at all.** Then (b) disappoints. The docs must say in the first line that PostCSS is inside.
3. **The hole in Vite.** Someone will copy the recipe into a Vite plugin. The guide has to say why not, with the wrong output shown.
4. **Files are compiled one by one.** Each file that applies a mixin needs its own `@toghen mixins;`. A forgotten one leaves the `@apply` in place. Lightning CSS then warns "Unknown at rule: @apply".
5. **The polyfill.** postcss tests with 1.1.0, and the experiments ran 1.2.0. Stage 2 picks the range and tests both.
6. **A Lightning CSS release changes the output.** The version is pinned in the tests, so it is noticed there first.
7. **Only default options were compared.** The other sets of options are part of stage 2. A difference is not expected, because the same plugin runs. *Assumed.*

**Not checked:** Parcel, Turbopack and Tailwind were read, not run. The fix for #1065 was not built and tried. Deno, Windows and the WASM build were not tried.

---

## Questions for Egildo

1. **Does today's request lift the wait of 23 November, and for what?**

   *Context*: in November the second adapter was to wait for someone who needs it. No such person is on record. What has changed is the price: text first needs no new way to write tokens and no change in the plugin.

   *Example*: someone builds with Bun, which has no PostCSS step. Today they get `t(gray.5)` in the page where they wrote `t(gray.500)`. With this, the page has the colour.

   - a. **Yes: the recipe first, then the entry.** Four stages. PostCSS is inside, and the author does not set it up. *Recommended, since you asked for it and it is small.*
   - b. **Only the recipe, for now.** The code waits until someone asks. The cheapest, and nothing new to maintain.
   - c. **A true visitor, with no PostCSS installed.** The most work. It waits for Lightning CSS's next release, and the questions on paths and mixins come back.

   *Replaces*: the wait in the ruling of 23 November, answer 1a. The rest of it stands: the plugin stays on PostCSS.

2. **Where does it live?** Only if the first answer is a.

   *Context*: Toghen has one repository per package. This is about a hundred lines around a plugin that already has one.

   *Example*: the author writes `import { transform } from '@toghen/postcss/lightningcss'`, or `from '@toghen/lightningcss'`.

   - a. **Inside `@toghen/postcss`, as a second entry.** One version, one set of tests. The name says "postcss" to people who do not use it. *Recommended.*
   - b. **A package of its own, `@toghen/lightningcss`.** Easier to find on npm. It needs a repository, a section in the constitution, and a release each time postcss has one.

   *Replaces*: nothing. November's sixth question proposed a renamed package, and was never asked.

3. **What happens to `light-dark()` by default?** Only if the first answer is a.

   *Context*: for older browsers Lightning CSS rewrites `light-dark()`, and the colour can vanish. It was measured in November. Today the guide tells people to turn that off themselves.

   *Example*: `--color-bg: light-dark(#fff, #000)`. Rewritten, a page with no `color-scheme` in the same file has a transparent background.

   - a. **Keep it as written, unless the author asks for the rewriting.** Browsers older than `light-dark()` do not get the colour. *Recommended: it is what the guide already advises.*
   - b. **Leave Lightning CSS's own behaviour.** Nothing hidden, and everyone has to know about it.

   *Replaces*: nothing. It extends answer 3a of 23 November, which was advice in the guide.

## Answer

Given on 25 December 2026, to the first question: "only the recipe for now". So 1b.

- **To do:** the recipe in `@toghen/postcss`'s guide. No entry, no package, no plugin.
- **The wait of 23 November stands** for the rest.
- **Questions 2 and 3** were for the entry, and were not asked. The recipe keeps `light-dark()` as written, as the guide already advises.

## The trial of the wrapper, whole

`wrap.mjs`, as it ran. `sys.mjs` beside it only built the sample system and gave `toghen`, the plugin with that system.

```js
// the candidate: Toghen as text first, Lightning CSS after
import postcss from 'postcss'; import mixins from '@csstools/postcss-mixins';
import { transform as lc, bundleAsync as lcBundle, Features } from 'lightningcss';
import { readFile } from 'node:fs/promises'; import { dirname, resolve } from 'node:path';
import { toghen } from './sys.mjs';
export async function compile(css, { from, map = false, ...options }) {
  const r = await postcss([toghen(options), mixins()]).process(css, { from, map: map && { inline: false, annotation: false } });
  return { css: r.css, map: r.map?.toString(), warnings: r.warnings().map(w => ({ message: w.text, loc: { filename: from, line: w.line, column: w.column } })) };
}
const base = o => ({ ...o, exclude: (o.exclude ?? 0) | Features.LightDark });
export async function transform({ toghen: t, ...o }) {
  const c = await compile(String(o.code), { from: o.filename, map: o.sourceMap, ...t });
  const r = lc({ ...base(o), code: Buffer.from(c.css), inputSourceMap: c.map });
  return { ...r, warnings: [...c.warnings, ...r.warnings] };
}
export async function bundle({ toghen: t, ...o }) {
  const warnings = [];
  const r = await lcBundle({ ...base(o), resolver: { resolve: (s, from) => resolve(dirname(from), s), async read(f) { const c = await compile(await readFile(f, 'utf8'), { from: f, ...t }); warnings.push(...c.warnings); return c.css; } } });
  return { ...r, warnings: [...warnings, ...r.warnings] };
}
```

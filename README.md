# Toghen

Toghen is a design-tokens toolkit. It reads one portable token source, written in the [W3C Design Tokens format](https://www.w3.org/community/reports/design-tokens/CG-FINAL-format-20251028/) and [Resolver](https://www.w3.org/community/reports/design-tokens/CG-FINAL-resolver-20251028/), and turns it into what each target needs: CSS at build time, and Figma variables, styles and component sets. Toghen is general-purpose. It holds no knowledge of any one design system.

## The model

A component, such as a button, is a group of tokens. A part is a state or a variant of it, such as hover, that changes some of them. A modifier, such as theme, is chosen for a whole page or area. [The component model](https://codeberg.org/Toghen/lib/src/branch/main/model.md) says what each word means, who sets each choice, and how a choice reaches CSS and Figma.

## Start here

- **A first stylesheet.** [The tutorial](https://codeberg.org/Toghen/postcss/src/branch/main/tutorial.md) builds a button, one step at a time, with the packages from npm.
- **A first Figma file.** [From the repository to Figma](https://codeberg.org/Toghen/figma/src/branch/main/guide.md#from-the-repository-to-figma) goes from a checkout to a synced file. Do the tutorial first, so that you have tokens to sync.
- **No colours yet.** [gosfuig](https://codeberg.org/Toghen/gosfuig/src/branch/main/README.md) makes a palette and writes it as a token file, which `@toghen/lib` loads.

The `@toghen` packages ask for Node 24 and are ES modules only.

## Packages

| Package | What it does |
|---|---|
| [`@toghen/lib`](https://codeberg.org/Toghen/lib) | The core engine: tokens, groups, resolution, the Resolver, and queries across modifiers. Adapters translate its output and never redefine it. |
| [`@toghen/postcss`](https://codeberg.org/Toghen/postcss) | Resolves tokens in stylesheets at build time, writes contexts as cascade layers, and writes each component as mixins. |
| [`@toghen/figma`](https://codeberg.org/Toghen/figma) | Syncs tokens to Figma variables and styles, and builds component sets from component files. It also audits a file's layers against naming conventions, and exports one mode of the tokens as a token file. The `toghen-figma` command runs a whole sync from a repository, into Figma or into FigCraft. |
| [`@toghen/query`](https://codeberg.org/Toghen/query) | A command line that asks the core a question and prints the answer, one command for each of the core's nine questions. |
| [`@toghen/ui`](https://codeberg.org/Toghen/ui) | The design system of the Figma plugin's screen, and Toghen's playground. |
| [`toghen-skills`](https://codeberg.org/Toghen/skills) | A Claude Code plugin marketplace: skills for the pipeline from a repository to Figma and FigCraft, and for each app at a pinned version. No code. |
| [`gosfuig`](https://codeberg.org/Toghen/gosfuig) | A perceptual (OKLCH) palette generator, with contrast checks and W3C design-token export. |

## A small example

Here is a stylesheet, with the running example's document `ds` as its tokens:

```css
@layer tokens {
    @toghen contexts;
}

@toghen mixins;

.button {
    display: inline-flex;
    @apply --button;
}

.button-icon {
    @apply --button-icon;
}
```

The PostCSS plugin writes the mixins, and `@csstools/postcss-mixins`, which runs after it, expands them. The `.button` rule then begins like this:

```css
.button {
    display: inline-flex;
    --_button-background-color: initial;
    --_button-color: initial;
    background-color: var(--_button-background-color, var(--button-background-color, #ffffff));
    color: var(--_button-color, var(--button-color, #1a1a1a));
    padding-block: var(--button-padding-block, 8px);
    /* … */
}
```

[The tutorial](https://codeberg.org/Toghen/postcss/src/branch/main/tutorial.md) builds this from the tokens, one step at a time.

## Where the docs are

Each package has a guide for tasks, specs for how it works and why, and decisions for dated rulings and open questions. lib, postcss, figma and gosfuig, which have an API, also have a reference. The component model explains the words: read it when one is unclear, or before you write tokens of your own.

| Package | Guide | Reference | Specs | Decisions | Also |
|---|---|---|---|---|---|
| `@toghen/lib` | [guide](https://codeberg.org/Toghen/lib/src/branch/main/guide.md) | [reference](https://codeberg.org/Toghen/lib/src/branch/main/reference.md) | [specs](https://codeberg.org/Toghen/lib/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/lib/src/branch/main/decisions.md) | [component model](https://codeberg.org/Toghen/lib/src/branch/main/model.md) |
| `@toghen/postcss` | [guide](https://codeberg.org/Toghen/postcss/src/branch/main/guide.md) | [reference](https://codeberg.org/Toghen/postcss/src/branch/main/reference.md) | [specs](https://codeberg.org/Toghen/postcss/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/postcss/src/branch/main/decisions.md) | [tutorial](https://codeberg.org/Toghen/postcss/src/branch/main/tutorial.md), [measurements](https://codeberg.org/Toghen/postcss/src/branch/main/measurements/README.md) and [results](https://codeberg.org/Toghen/postcss/src/branch/main/measurements/RESULTS.md) |
| `@toghen/figma` | [guide](https://codeberg.org/Toghen/figma/src/branch/main/guide.md) | [reference](https://codeberg.org/Toghen/figma/src/branch/main/reference.md) | [specs](https://codeberg.org/Toghen/figma/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/figma/src/branch/main/decisions.md) | [component files](https://codeberg.org/Toghen/figma/src/branch/main/component-files.md), [screen](https://codeberg.org/Toghen/figma/src/branch/main/ui.md), [UX map](https://codeberg.org/Toghen/figma/src/branch/main/ux-map.md), [UX rulebook](https://codeberg.org/Toghen/figma/src/branch/main/ux-rulebook.md), [UX smell log](https://codeberg.org/Toghen/figma/src/branch/main/ux-smell-log.md) |
| `@toghen/query` | [guide](https://codeberg.org/Toghen/query/src/branch/main/guide.md) | None: it exposes transcripts, not an API | [specs](https://codeberg.org/Toghen/query/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/query/src/branch/main/decisions.md) | [sessions](https://codeberg.org/Toghen/query/src/branch/main/sessions/) |
| `@toghen/ui` | [guide](https://codeberg.org/Toghen/ui/src/branch/main/guide.md) | None: it exposes documents, not an API | [specs](https://codeberg.org/Toghen/ui/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/ui/src/branch/main/decisions.md) | |
| `toghen-skills` | [guide](https://codeberg.org/Toghen/skills/src/branch/main/guide.md) | None: it holds skills, not code | [specs](https://codeberg.org/Toghen/skills/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/skills/src/branch/main/decisions.md) | |
| `gosfuig` | [guide](https://codeberg.org/Toghen/gosfuig/src/branch/main/guide.md) | [reference](https://codeberg.org/Toghen/gosfuig/src/branch/main/reference.md) | [specs](https://codeberg.org/Toghen/gosfuig/src/branch/main/specs.md) | [decisions](https://codeberg.org/Toghen/gosfuig/src/branch/main/decisions.md) | |

Contributors: the [constitution](./.specify/memory/constitution.md) says which of these bind you, and the invariants that keep Toghen general-purpose.

## Build and test

Each repository builds and tests on its own. In a clone of one of the five code packages:

```sh
pnpm install
pnpm check
```

`pnpm check` is the gate CI runs: Biome, the type check, the tests, the build and the purity check. In figma it ends with a check of the built plugin. house and skills hold no package; their gate is the purity check alone (`node shared/check-purity.mjs` in house, `node scripts/check-purity.mjs` in skills). gosfuig uses npm: run `npm ci`, then `npm run check`.

To work across packages on one machine, put the checkouts in one folder and copy house's `workspace/` files into it. That folder is not a repository: `pnpm install` there links lib, postcss, query, ui and figma to each other, and `pnpm build`, `pnpm typecheck` and `pnpm test` there run across all five.

In a clone of figma, `pnpm build` writes the Figma plugin into `dist/`. The npm package `@toghen/figma` holds it already built. [Sync a repository into a Figma file](https://codeberg.org/Toghen/figma/src/branch/main/guide.md#from-the-repository-to-figma) walks through importing the plugin and the first sync. To see the plugin's screen in a browser, run `pnpm preview` there after the build. See [the preview page](https://codeberg.org/Toghen/figma/src/branch/main/ui.md#the-preview-page).

A shell may resolve `node` to an old version and fail without a clear message. Put Node 24 first on your `PATH`, the version `.node-version` names.

## Send a change

Open issues and pull requests on Codeberg, in the package's repository. The GitHub repositories are mirrors, and CI runs there after a maintainer pushes, so run the gate yourself before you send a change.

On your machine the purity check ends with `nothing checked` and passes: it looks for names Toghen must never contain, and that list is private. CI has the list and fails on a hit, so keep every example and test synthetic, as the constitution asks.

If you work with a coding agent, copy house's `claude-md/<name>.md` to the root of your clone as `CLAUDE.md`. It says what the package is, and lists its docs and commands. gosfuig has neither this file nor the purity check.

## License

MIT. See [LICENSE](./LICENSE).

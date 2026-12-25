# @toghen/figma

An adapter: tokens become Figma Variables and Styles, one collection per modifier. It also holds:

- convention-driven binding, audit and export;
- component files (`.component.kdl`, on kdlet), which build and reconcile component sets;
- the `toghen-figma` command line, which syncs a repository into an open Figma file through the plugin, or into FigCraft.

Toghen is a design-tokens toolkit split into one repository per package. What the repositories share lives in house.

The rules are in the constitution, at `.specify/memory/constitution.md`: the shared principles and this package's own section. Read it before changing anything. This file holds only what is not a rule.

## The docs

| Doc | What it is |
|---|---|
| `guide.md` | How to use it: setup, workflows, examples |
| `reference.md` | The API surface: signatures, protocol, schemas |
| `specs.md` | Why it is built this way: architecture, contracts, decisions, open questions |
| `decisions.md` | The archive: dated rulings, what was considered and rejected, what the build found, superseded sections, open questions |
| `component-files.md` | The format of a `.component.kdl` file, complete for whoever writes one |
| `ui.md` | What the plugin's screen is and how it behaves |
| `ux-map.md` · `ux-rulebook.md` · `ux-smell-log.md` | The rulebook holds the agreed placement rules; the map says what each screen area is for; the log records smells and their status |

## Commands

```sh
pnpm typecheck
pnpm test
pnpm build
pnpm check   # the gate CI runs: Biome, then the three above, then the purity and leak checks
```

# AGENTS.md

Guidance for coding agents working in this repository.

## Project

Better Trading: a browser extension for the pathofexile.com trade site (PoE 1 and 2), rewritten from Ember.js
to WXT + React 19 + TypeScript. The legacy Ember code may sit in `old-extension/` (git-ignored, often absent, excluded
from `tsc` and ESLint); it is only a porting reference, never edit it. The behavioural reference is the upstream repo
`exile-center/better-trading` (checked out at `~/www/better-trading`). Domain terms (Game Version, Folder, Trade, …)
are defined in `GLOSSARY.md`; decisions in `docs/adr/`.

## Commands

Package manager is pnpm (Node `lts/jod`, see `.nvmrc`).

- `pnpm dev` / `pnpm dev:firefox` — WXT dev mode (opens Chromium on `https://www.pathofexile.com/trade`)
- `pnpm build` / `pnpm zip` (add `:firefox` variants) — production build / store zip into `.output/`
- `pnpm storybook` — Storybook on :6006; the primary way to develop UI components in isolation
- `pnpm compile` — `tsc --noEmit` type check
- `pnpm lint` / `pnpm lint:fix`, `pnpm format` / `pnpm format:check`
- `pnpm test` / `pnpm test:watch` — vitest (`vitest.config.ts`, WXT's vitest plugin). Single file or test:
  `pnpm test services/pob/mods.test.ts` / `pnpm test -t '<name>'`. Tests sit next to the code as `*.test.ts`; most
  cover `services/pob/` (ported from the pob2bt CLI) with Build Code fixtures in `services/pob/fixtures/` and
  snapshots in `__snapshots__/`. Work test-first there: add a failing test for the behavior, then change the code.

**Non-TTY shells (agents, scripts):** run `wxt`, `pnpm` and `git commit` (its hook calls pnpm) as
`CI=true timeout 20 <cmd> < /dev/null`. Without `CI=true`, Vite watches stdin: a closed stdin makes `wxt build`
exit 0 mid-build with an empty `.output/`, and a never-closing one makes `wxt prepare` (the `postinstall`) hang.
For `git commit -F- <<'EOF'` the heredoc is the closed stdin: add no other redirect (`< /dev/stdin` fails in agent
shells with "No such device or address").

The husky pre-commit hook runs `lint-staged` (prettier + eslint --fix) and then `pnpm compile`, so type errors block
commits. It does not run the tests.

`bin/next-tickets` lists open GitHub issues in dependency waves (which ticket to pick next).

**Releasing:** set `changelog` in `package.json` to a new slug and write `changelogs/<slug>.md` (shown in the
in-app changelog banner; WXT takes the manifest version from `package.json`), commit, then
`pnpm release <patch|minor|major|prerelease|x.y.z>` (`scripts/release.sh`: checks you're on a clean `main` and the
changelog file exists, pulls, runs `npm version` to bump, commit and tag `vX.Y.Z`, then `git push --follow-tags`). The tag
triggers `.github/workflows/build.yml`, which builds both browsers and creates a GitHub Release with the zips
(incl. the sources zip AMO asks for). The job fails if the tag doesn't match `package.json` `version`.

## Architecture

**Entrypoints** (`entrypoints/`):
- `content/` — content script injected on all PoE trade domains; mounts a React root via WXT `createIntegratedUi`
  into `body` (`#better-trading-container`). `App.tsx` is the shell: it nests the context providers, renders the
  header, changelog banner and the current root page (bookmarks / history / pinned items, or settings), and
  remembers the page in local storage.
- `background.ts` — service worker. Its only job is proxying `poe.ninja` API requests
  (`{ query: 'poe-ninja', resource }` message) because content scripts can't fetch cross-origin. Called via
  `utils/extension-background.ts` from `services/poe-ninja.ts`.

**Strings flow top-down.** Components never call i18n. `hooks/useMessages.ts` resolves every user-visible string
from `locales/<lang>.yml` (`@wxt-dev/i18n`, `#i18n`; `en` is the default, other languages may cover only some keys and
fall back to it) and `App.tsx` spreads them into components as props (`{...messages.header}`). In Storybook,
`.storybook/i18n-mock.ts` serves the same yml files in the toolbar locale, so stories spread `buildMessages()` from
`hooks/useMessages.ts` too (see `PageSettings.stories.tsx`). Only story sample content that is not a UI string (demo
labels, body text, changelog markdown) keeps per-locale maps via `.storybook/locale-utils.ts` (`defineMessages` /
`resolveLocaleValue`).

**Layers** (all imported with the `@/` alias):
- `components/<Name>/index.tsx` + `styles.module.scss` + `<Name>.stories.tsx` — UI. `Page*` components are the
  root pages.
- `contexts/` — app state: `BookmarksContext` (folders, wraps `services/bookmarks/storage.ts`, refreshes after every
  mutation), `TradeHistoryContext`, `FlashMessagesContext`, `ItemResultsContext` (wires the result enhancers and
  pinned items). `hooks/` holds thin wrappers and DOM/storage hooks.
- `services/` — non-React logic: `bookmarks/storage.ts` (persistence), `poe-ninja.ts` (chaos ratios, cached 1 h),
  `item-results/enhancers/*` (stateful enhancers), `pob/` (Path of Building build code → trade search import).
- `utils/` — pure helpers (storage, trade-location parsing, bookmark export/backup, DOM item parsing, and the
  stateless enhancers in `utils/item-results/enhancers/`).
- `types/` — shared types (`*Struct` naming for persisted shapes).

**Item enhancement flow**: `useItemEnhancer` runs a `MutationObserver` on the trade site's `#trade` element,
finds un-enhanced `.resultset > div.row[data-id]` rows (marked with the `bt-enhanced` attribute afterwards), and
runs each enhancer's `initialize` → `prepare` → `enhance` (per item) / `clear`, sequentially through a promise
queue. Enhancers implement `ItemResultsEnhancerService` (`types/item-results.ts`), are registered in
`ItemResultsContext`, and can be disabled by `slug` from settings.

**Storage** (`utils/storage.ts`, keys prefixed `bt-`): two tiers. `getValue` / `setValue` / `setEphemeralValue`
are async over `chrome.storage.local` with optional expiry (`{ value, expiresAt }`) — bookmarks, trade history
(max 50), poe.ninja cache. `getLocalValue` / `setLocalValue` are sync over `localStorage` for UI state (current
page, collapsed panel, disabled enhancers). Both degrade to no-op if unavailable.

**PoB stat data** (ADR 0002): `public/pob-stats.ndjson` (PoE 1) and `public/pob-stats-poe2.ndjson` (PoE 2) are
committed and shipped as public assets; the background script fetches the imported game's and `services/pob/mods.ts`
indexes it. They are generated by `scripts/pob-stats.ts` (`pnpm pob-stats [poe2]`, PoE 1 by default), nothing is
downloaded at build or test time. All four `public/pob-*` files are gzipped by the `build:done` hook in
`wxt.config.ts` (the build ships only `.gz`; tests read the plain files) and the background inflates the imported
game's pair on its first import (ADR 0004). `pnpm pob-stats` prunes stat lines to Character Stats: the stat numbers of
the game's Mod Pools, of every unique source line and of `scripts/pob-item-stats[-poe2].json` (written by
`pnpm pob-unique-mods` from PoB's unique definitions and item mod lists); options and pseudo stats stay. A test that
loses a stat after regenerating means the rule or the item stats are wrong, not the snapshot. The file has two kinds
of lines:

- Stat lines (matchers, trade ids) in Awakened PoE Trade's `stats.ndjson` format, slimmed to the fields `mods.ts`
  reads. They come from dat-mcp (`~/www/poehubdev/dat-mcp`), which generates them from the game files.
- Unique lines `{ unique: <name>, fixed?, multiBase? }`: those of `scripts/pob-unique-mods.ndjson`, overlaid field by
  field with those of `scripts/pob-uniques.ndjson` (which wins). The first is generated from Path of Building's unique
  definitions (`src/Data/Uniques/*.lua`, not the ones PoB builds in code) by `pnpm pob-unique-mods [PoB checkout]`:
  `fixed` is every explicit line of the definition in any variant, so a mod beyond them (Paradoxica's crafted rolls)
  is searched. Rerun it when PoB changes uniques, then `pnpm pob-stats`. The second comes from APT:
  `fixed` lists the trade stat numbers (`stat_<n>`, `effect_<n>`) every copy has; the import searches the unique's other explicit
  mods as random. `multiBase` marks a name shared by several bases, so the search also sets the base type. Game data
  can't produce these, so they follow APT's hand-kept `items.ndjson`: `pnpm pob-uniques [sha]` applies what APT
  changed since the commit in `scripts/pob-uniques.apt-sha` (default: up to APT master) and prints a commit message
  listing each added, updated and removed unique with its stat texts, plus the APT commits. A unique edited here
  keeps our version and is listed as a conflict, so hand edits survive (add a unique when the import searches stats
  every copy has, or misses its base). The weekly `pob-uniques-sync` workflow runs it per game and opens one PR per
  game with the regenerated stat data (`pnpm pob-stats [poe2]` without a file re-appends the unique lines to the
  current stat lines) and the test result; nothing is written when no unique line changed.
- PoE 2 has the same pair with a `-poe2` suffix: `pnpm pob-unique-mods poe2` reads Path of Building 2
  (`~/www/PathOfBuilding-PoE2`), and `pnpm pob-uniques poe2 [sha]` follows Exiled Exchange 2's `items.ndjson` from
  `scripts/pob-uniques-poe2.ee2-sha`. Nearly every PoE 2 unique also comes on a Runemastered base, so most of its
  lines are `multiBase`. Fetch and fast-forward the PoB checkout before generating.

**Mod Pools** (ADR 0003): `public/pob-pools.json` (PoE 1) and `public/pob-pools-poe2.json` (PoE 2) are dat-mcp's
pools assets, committed and loaded like the stat data (`services/pob/pools.ts`). The import drops every filter whose
stat the item's base can never carry (any item level); a unique's explicit mods are not checked. A base missing from
the asset is imported unchecked, with a console warning, and so is a mod line that loses every filter (a gap in the
pools: fix it in dat-mcp's recipe).

**New patch** (per game; PoE 1 patches are `3.x`, PoE 2's `0.x`). Fetch and fast-forward the reference checkouts
first: Path of Building (`~/www/PathOfBuilding`) or Path of Building 2 (`~/www/PathOfBuilding-PoE2`), and for PoE 2
Exiled Exchange 2 (`~/www/Exiled-Exchange-2`). With `<g>` = `poe1` or `poe2`, `<suffix>` = `` or `-poe2`, and `[poe2]`
only for PoE 2 (PoE 1 is the default):

1. In dat-mcp (`~/www/poehubdev/dat-mcp`; it builds the dump on its own, `npm run build -- <g>` otherwise, and
   `scripts/fetch-trade-stats.mjs <g>` needs to have run): `npm run stats -- <g> <patch>` and
   `npm run pools -- <g> <patch>`.
2. Here, in this order (pruning reads the pools and the item stats; unique lines match against dat-mcp's unpruned
   stats, never the committed ones):
   `cp ~/www/poehubdev/dat-mcp/data/<g>-<patch>-pools.json public/pob-pools<suffix>.json`,
   `pnpm pob-unique-mods [poe2] --stats ~/www/poehubdev/dat-mcp/data/<g>-<patch>-stats.ndjson`,
   `pnpm pob-stats [poe2] ~/www/poehubdev/dat-mcp/data/<g>-<patch>-stats.ndjson`, and `pnpm pob-bases <g>` when the
   patch added bases (`services/pob/bases[-poe2].json`).
3. `pnpm test`, then commit the regenerated files. Snapshot changes are expected only where the patch changed stat texts,
   ids or Mod Pools; a test that loses a stat means a pruning or recipe gap, so fix that, not the snapshot.
4. PoE 2 only: a new ascendancy needs its icon, see below.

**Two games.** The decoded Build Code's root element (`PathOfBuilding` / `PathOfBuilding2`) tells the game
(`Build.game`, a Game Version); Trade locations and the Folder carry it. Each game has its own files, and the
background loads only those of the imported code's game (`buildGame`), on its first import of that game.
`toExportString` selects the game's data (`selectStats` / `selectPools`) for the rest of the module; tests load both
games through `test-utils.ts` and leave PoE 1 selected. The base table `services/pob/bases[-poe2].json` comes from
Path of Building's `src/Data/Bases/*.lua` by `pnpm pob-bases <poe1|poe2>` (checkout defaults `~/www/PathOfBuilding[-PoE2]`).
PoE 2 fixtures sit in `services/pob/fixtures/poe2/`, tested in `poe2.test.ts`.

**PoE 2 ascendancy icons** (`public/assets/images/bookmark-folder/poe2/ascendancy/`, source and licence in the README's
Credits) are the game's character select portraits (`common/icon*_<Ascendancy.Id>.dds`), cropped to 90x70 by dat-mcp:
`node --no-warnings scripts/ascendancy-icons.mjs <this dir>` there (`npm run ascendancy-icons --`; needs a poe2 dump
and `magick`). It writes `<kebab-case name>.png` for every playable ascendancy and lists those without a portrait. A
new ascendancy also needs its value in the class's `BookmarksFolderAscendancyPoE2*Icon` enum (`types/bookmarks.ts`); the
import finds the icon by ascendancy name. Witchhunter keeps its icon `poe2-witch-hunter` (`FILE_NAMES` in
`BookmarkFolderIcon`).

**Storybook**: stories run the real contexts and services; `.storybook/chrome-storage-mock.ts` is an in-memory
`chrome.storage.local`, and `.storybook/mock-providers.tsx` has mock providers (`MockTradeHistoryProvider`, …) for
seeding context state. Story `play` functions are not run by `pnpm test` (vitest has no Storybook project): open the
story in `pnpm storybook` to run one. `Modal` (react-modal) renders into `document.body`, outside the story canvas,
so a `play` finds its buttons with `within(document.body)`.

**Dev tooling**: in `pnpm dev`, JSX elements carry `data-insp-path="file:line:col:tag"` (see `wxt.config.ts`), so
an element on the page maps straight to its source. Saving a global Sass partial touches `styles/app.scss` to force
a rebuild.

## Conventions

ESLint enforces (see `eslint.config.ts`): arrow-function expressions only (`func-style`), `import type` for
type-only imports, a specific `import-x/order` (index → sibling → parent → `@/` internal → external → builtin →
type), and `export` statements last in the file. No parent-relative imports (`../`) in TS or SCSS `@use`: use the
`@/` alias (e.g. `@/components/Button`, `@/.storybook/locale-utils`, `@use '@/styles/variables'`); only
same-directory `./` imports stay relative. Prettier: single quotes, no parens on single-arg arrows, 120 columns,
trailing commas. Styles are SCSS modules; global trade-site tweaks live in `styles/globals/`. SVG icons in
`assets/icons/` are imported as React components through `vite-plugin-svgr` (`modules/svgr.ts`), sized 1em by
default.

**Every new component needs a Storybook story** (`<Name>.stories.tsx` next to it). Stories must work with the
Storybook locale switcher (toolbar `locale` global, see `.storybook/preview.tsx`): take user-visible strings from
`buildMessages()` (translations go in `locales/<lang>.yml`, not in the story), and check the component under other
locales, because fonts and text length change per language. Never assume English-only layout or hardcode strings in
components.

**Port, don't copy.** When migrating something from the Ember version, review the old solution first: keep it if it
worked well, redesign it if there is a clearly better approach. Parity is about behavior, not about code structure.

**Look at the page before judging it.** When the user talks about an object on a page (an element, a layout, a
style, a rendered item, a visual bug), assess it live with the Chrome DevTools MCP (e.g. `mcp__chrome-9222__*`:
`take_snapshot`, `take_screenshot`, `get_css_styles`, `evaluate_script`) instead of guessing from the source code.
Before the first MCP call, check the setup and report what's missing instead of working around it:
1. Chrome is up: `list_pages` succeeds. If it fails, Chrome isn't running with debugging on port 9222; ask the
   user to start it, don't launch one yourself.
2. The extension is current: `pnpm dev` is running (`pgrep -af wxt`), or `.output/` was rebuilt after your last
   change and the extension was reloaded.
3. The page works: a `pathofexile.com/trade` tab is open and loaded (not a login or Cloudflare page), and
   `document.querySelector('#better-trading-container')` returns an element.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for `poehubdev/better-trading` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See
`docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

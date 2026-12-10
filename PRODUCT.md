# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Path of Exile players (PoE 1 and PoE 2) on the official trade site, `pathofexile.com/trade`, in four situations:

- **Active traders**: hours on the trade site every league, dozens of saved searches, live searches, comparing prices.
- **Gearing a build**: kitting out a new character from a Path of Building import, working through a Folder of
  searches slot by slot and ticking off what they bought.
- **Casual players**: visit the trade site now and then; want to not lose a search and to see prices in chaos or
  divine.
- **Users of the old version**: existing users of the Ember extension (Chrome and Firefox) who expect their
  bookmarks to survive the move and the features they rely on to still be there.

## Product Purpose

The trade site doesn't save your searches. Better Trading does: Bookmarks (Folders of Trades), Trade History, Pinned
Items, and result-list enhancements (equivalent pricings from poe.ninja, regrouping similar results, stat filter
highlights, maximum sockets), all in a side panel inside the trade page. Success: a player never rebuilds a search
by hand, and gearing a character from a build goes from an evening to a coffee break.

## Positioning

It lives inside the official trade page instead of beside it, and it turns a Path of Building Build Code (either
game) into a ready Folder of trade searches, with filters checked against each base's Mod Pool so no search asks
for a stat the item can never carry.

## Operating Context

- A browser extension (WXT, React 19, TypeScript) for Chrome and Firefox; a content script mounts the panel into
  the trade page next to the site's own filters and results.
- Used alongside the game client, Path of Building, and poe.ninja; often on a second monitor during play.
- Builds are shared as PoB Build Codes; Folders are shared as Export Strings; a whole collection moves between
  machines as a Backup.
- Domain terms (Game Version, Folder, Trade, Loadout, Mod Pool, ...) are defined in `GLOSSARY.md`.

## Capabilities and Constraints

- Both games: Folders and Trades belong to one Game Version; the panel keeps PoE 1 and PoE 2 apart.
- **Never break the site**: the panel must not cover the site's results or filters or interfere with its native
  controls.
- **Ten languages**: every user-visible string comes from `locales/<lang>.yml` (en, de, es, fr, ja, ko, pt_BR, ru,
  th, zh_CN); layouts must hold up to longer strings and CJK/Thai scripts.
- The legacy Ember extension (`exile-center/better-trading`) is the behavioural reference; parity is about behaviour,
  and its UI may be redesigned where there is a clearly better approach.
- Every component has a Storybook story that works under the locale switcher.
- Not affiliated with or endorsed by Grinding Gear Games; the trade site's endpoints are unofficial.

## Brand Commitments

- Name: Better Trading. Logo: `public/assets/images/logo.svg`.
- Its own recognisable identity on top of the trade site, without fighting the site.
- Folder icons include PoE 2 ascendancy portraits taken from the game (credited in the README).

## Evidence on Hand

- README feature copy and store listings (Chrome Web Store, Firefox Add-ons).
- README screenshots are placeholders (TODOs in `docs/readme/screenshots/`); no real screenshots yet.
- No testimonials, user counts beyond store badges, or press: do not invent them.

## Product Principles

1. The trade site comes first: the panel adds to it and never gets in its way.
2. Nothing the user saved is ever lost: bookmarks survive migrations, exports and new machines.
3. Fast for the heavy user, obvious for the casual one.
4. Every language is a first-class language.

## Accessibility & Inclusion

Keyboard-operable throughout, WCAG 2.2 AA contrast and focus visibility, and layouts that survive translated text
in all ten locales.

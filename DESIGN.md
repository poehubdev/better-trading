---
name: Better Trading
description: Bookmarks, history, pinned items and price conversion inside the Path of Exile trade page.
colors:
  panel-black: "#0a0a0a"
  black: "#161616"
  field-gray: "#1e2124"
  gray: "#373737"
  gray-alt: "#7a7a7a"
  white: "#ffffff"
  site-text: "#e2e2e2"
  beige: "#fff8e1"
  folder-blue: "#0f304d"
  folder-blue-edge: "#4c4c7d"
  active-gold: "#5a3806"
  active-gold-edge: "#8a5609"
  gold-light: "#e9cf9f"
  hover-bronze: "#533e22"
  alert-red: "#5a0a09"
  alert-red-edge: "#6d2725"
  warning-olive: "#666521"
  warning-olive-edge: "#7a7921"
  success-green: "#4b7e42"
  success-green-edge: "#5e9954"
  brown: "#634928"
typography:
  brand:
    fontFamily: "FontinSmallCaps, Verdana, Arial, Helvetica, sans-serif"
    fontSize: "20px"
    fontWeight: 400
  title:
    fontFamily: "FontinSmallCaps, Verdana, Arial, Helvetica, sans-serif"
    fontSize: "15px"
    fontWeight: 400
  body:
    fontFamily: "FontinSmallCaps, Verdana, Arial, Helvetica, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "FontinSmallCaps, Verdana, Arial, Helvetica, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1
  menu:
    fontFamily: "Verdana, Arial, Helvetica, sans-serif"
    fontSize: "13px"
    fontWeight: 400
rounded:
  none: "0px"
spacing:
  xs: "5px"
  sm: "10px"
  md: "20px"
components:
  button-blue:
    backgroundColor: "{colors.folder-blue}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    height: "32px"
    padding: "0 10px"
  button-gold:
    backgroundColor: "{colors.active-gold}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    height: "32px"
    padding: "0 10px"
  button-red:
    backgroundColor: "{colors.alert-red}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    height: "32px"
    padding: "0 10px"
  input:
    backgroundColor: "{colors.field-gray}"
    textColor: "{colors.white}"
    rounded: "{rounded.none}"
    height: "30px"
    padding: "0 10px"
  tab:
    textColor: "{colors.white}"
    padding: "5px 0"
  tab-active:
    backgroundColor: "{colors.active-gold}"
    textColor: "{colors.gold-light}"
  tab-hover:
    backgroundColor: "{colors.hover-bronze}"
    textColor: "{colors.gold-light}"
  folder-header:
    backgroundColor: "{colors.folder-blue}"
    textColor: "{colors.white}"
    typography: "{typography.title}"
  contextual-menu:
    backgroundColor: "{colors.gray}"
    textColor: "{colors.white}"
    typography: "{typography.menu}"
    width: "200px"
    padding: "4px 8px"
  modal:
    backgroundColor: "#141414cc"
    textColor: "{colors.white}"
    width: "650px"
    padding: "20px"
---

# Design System: Better Trading

## Overview

**Creative North Star: "The Stash Tab"**

The panel is a stash tab bolted onto the trade site: ordered compartments, colour by role, dense and businesslike. A
player opens it to find a saved search in a second, not to admire it. Everything sits in a fixed 400px column on the
right of the page, on near-black blurred glass that keeps the site's artwork as a tint, and speaks the game's own UI
language: Fontin SmallCaps, square 1px-bordered slabs, a dark blue for containers and a tarnished gold for whatever
is active.

The panel has its own identity, but it never competes with the site. Where it mirrors a site control (the bookmark
search box copies the trade site's "Search Items..." field), it copies it on purpose so the two read as one.

Rejected outright: rounded SaaS cards with soft drop shadows, any light theme, and saturated neon or gamer-overlay
gradients.

**Key Characteristics:**
- Fixed 400px right-hand column on near-black blurred glass.
- Fontin SmallCaps everywhere, with per-locale fallbacks.
- Square corners, 1px borders a shade lighter than their fill.
- Blue means container, gold means active, red means destructive.
- Motion is short (0.2s ease) and mostly hover feedback.

## Colors

A dark, low-saturation palette lifted from the game's UI: each role is a deep fill paired with a lighter edge.

### Primary

- **Folder Blue** (#0f304d): Folder headers and the default (blue) button. The colour of a compartment.
- **Folder Blue Edge** (#4c4c7d): Borders of Folders and blue buttons, the dividers inside a Folder, drop-target
  highlight, and the pinned-item glow on the site's results.

### Secondary

- **Active Gold** (#5a3806): The active root-page tab, the gold button and the changelog banner.
- **Active Gold Edge** (#8a5609): Borders of gold elements and the gradient on hovered trade links.
- **Gold Light** (#e9cf9f): Text on gold surfaces, search-match highlights, hovered clear buttons.
- **Hover Bronze** (#533e22): Background of a hovered tab, the step between none and Active Gold.

### Status

- **Alert Red** (#5a0a09) / edge (#6d2725): Destructive buttons and error alerts.
- **Warning Olive** (#666521) / edge (#7a7921): Warning alerts.
- **Success Green** (#4b7e42) / edge (#5e9954): Success alerts.

### Neutral

- **Panel Black** (#0a0a0a): The panel backdrop at 88% opacity under a 6px blur, and scrollbar tracks.
- **Black** (#161616) and the modal's #141414 at 80%: deepest surfaces.
- **Field Gray** (#1e2124): Inputs and the search box, matching the trade site's own fields.
- **Gray** (#373737) / **Gray Alt** (#7a7a7a): Tab-strip rule, contextual menu, scrollbar thumb; Gray Alt for muted
  text and quiet icons.
- **White** (#ffffff), **Site Text** (#e2e2e2), **Beige** (#fff8e1): Text; Site Text inside site-matched fields;
  Beige for the drag handle's focus outline.
- **Brown** (#634928): The checkbox frame.

### Named Rules

**The Fill-and-Edge Rule.** Every coloured surface is a deep fill with a 1px border in its lighter twin (blue with
#4c4c7d, gold with #8a5609, red with #6d2725). A coloured fill without its edge is off-system.

**The Gold Means Now Rule.** Gold marks what is active or new (current tab, changelog, hover on a trade). Never use
it for decoration or for a container.

## Typography

**Display, Body and Label Font:** FontinSmallCaps (falling back to Verdana, Arial, Helvetica), the game's own face,
with `font-size-adjust: 0.54` so fallbacks keep the same x-height. The contextual menu alone uses Verdana for dense
lists.

Per-locale faces replace Fontin where it lacks glyphs: Microsoft YaHei (zh-CN), Microsoft JhengHei (zh-TW),
FrizQuadrataC (ru), Malgun Gothic (ko) and Noto Sans JP (ja), the last two tightened by -0.025em.

### Hierarchy

- **Brand** (400, 20px): The "Better Trading" wordmark in the header.
- **Title** (400, 15px): Folder headers; modal titles at 15px uppercase with 0.5px tracking.
- **Body** (400, 14px, 1.4): Page text, empty states, search input (14.3px to match the site).
- **Label** (400, 13px, line-height 1): Buttons, checkboxes, settings counts.
- **Small** (12px, 9-10px): Clear buttons and the completed-trade tick only.

Hierarchy comes from size and colour, never from weight: everything is set at 400.

## Layout

- The panel is a fixed column, 400px wide (`$extension-width`), full height, on the right edge. The site's `#trade`
  shrinks and shifts left by half the panel width so nothing sits under it; collapsing slides both back (0.2s).
- The header is sticky, with a black-to-transparent gradient so content fades out beneath it.
- Spacing runs on 5px steps: 5px inside rows and between toolbar items, 10px panel padding and section gaps, 20px
  modal padding. Rows are compact (5-7px vertical padding).
- Lists are full-width stacks; the only grid is the settings counters (6 columns).
- No breakpoints: the panel is the same width everywhere; modals are 650px centred over a 60% black overlay.

## Elevation & Depth

Flat. Depth comes from translucency and blur, not shadows: the panel backdrop (88% black, 6px blur), the sticky
header gradient (6px blur), the modal (80% black, 2px blur) over a 60% black overlay.

**Shadow Vocabulary** (inset only, never cast):
- `inset 0 0 10px 2px #4c4c7d`: a pinned item on the site's results, pulsing to `inset 0 0 20px 10px` once when pinned.
- `inset 0 1px 6px #000`: a recessed well in the bookmarks page.

**The No Drop Shadow Rule.** Nothing casts a shadow. Separation is a border, a fill change or glass.

## Shapes

Square everywhere (0 radius); the only circles are the loading spinner and the hold-to-reset ring in settings.
Borders are 1px solid, coloured by role (see the Fill-and-Edge Rule); dividers inside lists are the edge colour at
40% opacity. Icons are SVG at 1em, header icons 22px, folder icons sized to the header row.

## Components

**Buttons.** Solid slabs. 32px tall, 0 10px padding, 1px border, 13px Fontin, white text. Variants: blue (default),
gold, red. Hover and focus lighten the fill by 5% (gold keeps its fill); 0.2s background transition. An icon sits 5px
left of the label.

**Inputs.** Borderless Field Gray slab, 30px tall, 0 10px padding, white text. The bookmarks search box is 34px with
a 1px black border, a magnifier and its own clear button, matching the site's field.

**Root page tabs.** Two halves of a strip with a Gray rule underneath. Idle: transparent, white. Hover/focus: Hover
Bronze, Gold Light text. Active: Active Gold with an Active Gold Edge bottom border sitting on the rule.

**Folder (signature).** A Folder Blue header (15px Fontin, icon, ellipsised title, chevron that turns 180° when
open, actions after a 1px divider) inside a Folder Blue Edge frame. Trades are rows with 40% edge dividers; a hovered
trade link gets a gold gradient sweeping from the left. Dragging dims an item to 40%; a Trade dragged over another
Folder lights its header Folder Blue Edge. Search matches are Gold Light with a gold underline.

**Contextual menu.** 200px Gray box with a Gray Alt border, 13px Verdana items, gradient hover, fades in (0.2s).

**Alerts and flash messages.** Fill-and-edge boxes in red, olive or green, 8px padding, icon 6px left of the text.
Flash messages stack bottom-right and slide-fade in.

**Checkbox.** 12px square with a 2px Brown frame; the white inner square scales in when checked.

**Modal.** 650px, 20px padding, translucent black with blur, uppercase title with the logo, close button on the right.

## Do's and Don'ts

### Do:
- **Do** keep every corner square (0 radius).
- **Do** pair each coloured fill with its 1px lighter edge.
- **Do** use gold only for what is active, new or hovered.
- **Do** set text in FontinSmallCaps at weight 400 and keep the per-locale font overrides.
- **Do** keep motion at 0.2s ease, and show keyboard focus (`:focus-visible`) on every control.
- **Do** keep the panel at 400px and shift the site aside rather than cover it.

### Don't:
- **Don't** add rounded cards or drop shadows; only the inset pin glow and inset wells exist.
- **Don't** introduce a light theme or light surfaces.
- **Don't** use saturated neon accents or flashy gradients; the only gradients are the hover sweep and the header fade.
- **Don't** use bold weights for hierarchy.

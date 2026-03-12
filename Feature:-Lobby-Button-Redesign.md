[[Home]] · [[Features]] · Lobby Button Redesign

# Feature: Lobby Button Redesign

**Status:** Implemented | **Module:** `css/style.css`, `index.html`, `js/multiplayer-ui.js`, `js/new-game-menu.js` | **Category:** UI / Lobby

## Overview

Redesigns the lobby settings row to remove all text labels, standardise all control heights to 36px, and update button text to be more descriptive. The lobby panel now presents four equal-height full-width controls with no accompanying labels.

## User-Facing Behaviour

- **No labels** — the "TC", "Variant", "Colors", and "Cam" text labels are gone; each control stands alone
- **Uniform height** — all four setting controls are 36px tall
- **TC shows full name** — time control displays e.g. "Rapid 5+0", "Bullet 1+0", "Classical 15+10" instead of just "5+0"
- **TC text centered** — time control value is horizontally and vertically centered
- **Variant text** — cycles between **Chess** and **Chess960** (was "Standard"/"Chess960")
- **Colors text** — shows **I am White** or **I am Black** (was "White"/"Black")
- **Cam cycle** — Board - Face → King - Cam → Split Cam → No-Cam (Split Cam is a placeholder for a future feature)

## Technical Details

### File: `index.html`
Removed four `<span class="lobby-setting-label">` elements (TC, Variant, Colors, Cam) from the lobby settings row.

### File: `css/style.css`

| Selector | Change |
|----------|--------|
| `.lobby-setting-item` | Removed `gap: 6px` (no longer needed without labels) |
| `.lobby-setting-btn` | `height: 36px`, `width: 100%`, `padding: 0 10px`, `white-space: nowrap` |
| `.lobby-setting-value` | `height: 36px`, `width: 100%`, `display: flex`, `align-items: center`, `justify-content: center`, `box-sizing: border-box` |
| `.lobby-tc-select` | `height: 36px`, `width: 100%`, `box-sizing: border-box` |

### File: `js/multiplayer-ui.js`
- `_renderLobbyPanel()`: TC now uses a `TC_LABELS` map to display full names; variant text changed to "Chess"/"Chess960"; color text changed to "I am White"/"I am Black"
- `showLobby()`: cam button reset text updated to "Board - Face"
- Cam cycle array extended: `['board-face', 'king-cam', 'split-cam', 'none']` with labels "Board - Face", "King - Cam", "Split Cam", "No-Cam"

### File: `js/new-game-menu.js`
- `_bindCamCycle()`: same cam cycle and labels as multiplayer-ui.js

## Screenshots

![Default lobby state — Chess, I am White, Board - Face, Rapid 5+0](images/lobby-button-redesign-default.png)

Default lobby state: four equal-height controls with no labels.

![Alternate state — Chess960, I am Black, No-Cam](images/lobby-button-redesign-alt.png)

Alternate state showing Chess960 and I am Black selected.

## Integration

- **`multiplayer-ui.js`** — `_renderLobbyPanel()` drives all button text on lobby state updates
- **`new-game-menu.js`** — `_bindCamCycle()` uses the same cam mode list for the new game settings modal
- Split Cam (`split-cam` mode) is a UI placeholder; the game engine does not yet handle this mode

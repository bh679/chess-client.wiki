[[Home]] · [[Features]] · Replay UI Below Board

# Feature: Replay UI Below Board

**Status:** Implemented | **Module:** `index.html`, `css/style.css`, `js/replay-controller.js`, `js/live-move-bar.js`, `js/app.js` | **Category:** UI / Refactor

## Overview

Consolidated all replay and analysis controls into the existing `#live-move-bar` below the board. Previously, `#replay-controls` had no CSS `order` property and defaulted to `order: 0` in the flex layout, causing a duplicate set of move buttons and history to appear **above the board**.

## User-Facing Behaviour

- All replay controls (move strip, nav buttons, analyze toggle, result text, analysis detail, accuracy bars, Game Summary button) appear **below the board** only
- No duplicate controls appear above the board during replay or analysis
- The `#live-move-bar` row is shared between live game navigation and replay — the same buttons serve both modes
- Replay-only elements (play button, crit buttons, analyze toggle, analysis/result/summary) are hidden by default and revealed when replay mode is entered

## Technical Details

### Root Cause

`#replay-controls` had no `order` CSS property set. In a flex column layout where all other elements used `order: 1–6`, the default `order: 0` placed it above everything else.

### Solution

- Removed `#replay-controls` entirely from `index.html`
- Expanded `#live-move-bar` to a two-row layout:
  - **Row 1** (`live-move-bar-row`): move strip + nav buttons + replay-only elements (hidden until replay)
  - **Row 2** (`#replay-extras`): analysis progress, result, analysis detail, accuracy bars, Game Summary button (hidden until replay)
- `ReplayController` now activates/deactivates `#live-move-bar` using the `faded` CSS class (not `hidden`)
- `LiveMoveBar._wireButtons()` guards start/prev button handlers with `_getIsReplayMode()` to prevent accidental live-review entry when replay mode is active

### Files Changed

| File | Change |
|------|--------|
| `index.html` | Two-row `#live-move-bar`; removed `#replay-controls` |
| `css/style.css` | Added `live-move-bar-row`, `replay-extras`, `live-move-btn-play`; removed `replay-main-controls` CSS |
| `js/app.js` | DOM refs point to live-move-bar elements; added `replayExtrasEl` |
| `js/replay-controller.js` | `faded` class toggle; show/hide replay-only elements on enter/exit |
| `js/live-move-bar.js` | `_getIsReplayMode()` guard on start/prev handlers |

## Screenshots

![Replay mode active with all controls below the board](images/replay-ui-below-board-active.png)

Replay mode showing move strip, nav buttons, analysis classification ("Mistake"), eval, best move, accuracy bars — all below the board with no duplicate controls above.

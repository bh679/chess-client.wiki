[[Home]] · [[Features]] · Split-Cam Color Fix

# Feature: Split-Cam Color Fix

**Status:** Implemented | **Module:** `js/board.js` | **Category:** Bug Fix / Video

## Overview

Fixes a bug where the camera feed in Side by Side (split-cam) and Top/Bottom (split-cam-h) modes would disappear whenever the board was re-oriented — for example, when changing color preference in the lobby.

## User-Facing Behaviour

- Camera feeds in **Side by Side** and **Top/Bottom** cam modes now persist through board flips
- Changing color preference (white / black / random) in the lobby no longer causes the video overlay to vanish
- No change to visible behaviour in any other context

## Technical Details

### File: `js/board.js`

`_buildGrid()` is called by `setFlipped()` every time the board orientation changes. It clears `container.innerHTML` to rebuild the grid squares, then re-inserts certain preserved child elements.

Previously, only `.video-board-layer` (used by board-face mode) was saved and restored. The `.split-cam-layer` and `.split-cam-h-layer` elements were destroyed along with `innerHTML` and never recovered, causing the camera feed to disappear.

**Fix:** save all three video layer elements before the clear and re-insert them after squares are rebuilt.

| Class | Mode |
|-------|------|
| `.video-board-layer` | Board Face (was already preserved) |
| `.split-cam-layer` | Side by Side (fix) |
| `.split-cam-h-layer` | Top/Bottom (fix) |

## Configuration

No configuration changes. The fix is purely structural — additive DOM preservation with no logic change.

## Integration

- `js/split-cam.js` — creates and manages `.split-cam-layer`
- `js/split-cam-h.js` — creates and manages `.split-cam-h-layer`
- `js/board.js` — `_buildGrid()` now preserves both layers alongside `.video-board-layer`

[[Home]] · [[Features]] · Board Tint Opacity

# Feature: Board Tint Opacity

**Status:** Implemented | **Module:** `js/video-board.js`, `js/app.js` | **Category:** Display

## Overview

Adds a user-adjustable "Board Tint" slider to the Display settings that controls the opacity of board-colored tint overlays on the video board. The default was increased from 10% to 55%, then later to 75%, to make the board pattern more visible over webcam feeds.

## User-Facing Behaviour

- A "Board Tint" slider appears in Settings → Display, below the art style picker
- Slider range: 0% (fully transparent) to 100% (fully opaque), in 5% steps
- Default value: 75%
- Dragging the slider updates the tint in real-time during video board sessions
- The setting persists across sessions via server sync

## Technical Details

### File: `js/video-board.js`

`updateTurnTint(turn, playerColor, baseOpacity)` accepts a base opacity parameter (default 0.55). Applies ±5% variation to indicate whose turn it is — the active player's side is slightly more transparent.

### File: `js/app.js`

- `boardTintSlider` and `boardTintValue` — DOM references for the slider and label
- `input` event updates the label text and calls `updateTurnTint` in real-time
- `change` event triggers `saveSettingsToServer()` for persistence
- `boardTint` field added to the settings object saved/loaded via `/api/chess/settings`

### File: `css/style.css`

- `.video-board-light-tint` and `.video-board-dark-tint` default opacity changed from `0.1` to `0.55`
- `.tint-slider-label` — flex layout for the slider row

## Screenshots

![Board Tint slider in settings at 55% default](images/board-tint-settings.png)

Settings panel showing the Board Tint slider at the default 55% value.

![Board Tint slider adjusted to 30%](images/board-tint-30.png)

Slider dragged down to 30%, showing the value label updates in real-time.

## Configuration

| Setting | Default | Storage | Description |
|---------|---------|---------|-------------|
| `boardTint` | `75` | `/api/chess/settings` | Tint overlay opacity percentage (0–100) |

## Integration

- **VideoBoard** (`video-board.js`) — consumes the opacity value in `updateTurnTint()`
- **Settings sync** (`app.js`) — saved/loaded alongside other settings (evalBar, premoves, pieceStyle, etc.)
- **Multiplayer** (`app.js`) — all 5 call sites for `updateTurnTint` pass the current slider value

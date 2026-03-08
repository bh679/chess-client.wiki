[[Home]] · [[Features]] · Video Feed Color Tint

# Feature: Video Feed Color Tint

**Status:** Implemented | **Module:** `video-board.js`, `style.css`, `app.js` | **Category:** Game Modes

## Overview

Adds board-colored tint overlays on video feeds in Board-Face multiplayer mode. Each video feed gets a tint matching its square color (light or dark), with opacity varying by turn: 10% when it's that side's turn (subtle) and 30% when waiting (stronger). This provides a visual turn indicator while preserving the video feed visibility.

## User-Facing Behaviour

- During a multiplayer video game with Board-Face mode active:
  - Light squares (white player's camera) show a warm beige tint (`--board-light`)
  - Dark squares (black player's camera) show a brown tint (`--board-dark`)
  - The active side's tint is lighter (10% opacity), the waiting side is stronger (30% opacity)
  - Tint transitions smoothly (0.3s) when turns change
- No tint appears in non-video modes (single player, AI, replay)
- Tint restores correctly after reconnection or rematch

## Technical Details

### File: `js/video-board.js`

| Method | Purpose |
|--------|---------|
| `_createTint(className)` | Creates a tint overlay `<div>` element |
| `updateTurnTint(turn, playerColor)` | Sets tint opacity based on whose turn it is |
| `_buildLayer()` | Extended to create `_lightTint` and `_darkTint` overlays alongside video elements |
| `disable()` | Extended to clean up tint references |

### File: `css/style.css`

Two new CSS classes with the same checkerboard masks as the video feeds:
- `.video-board-light-tint` — `background-color: var(--board-light)`, same mask as `.video-board-light-feed`
- `.video-board-dark-tint` — `background-color: var(--board-dark)`, same mask as `.video-board-dark-feed`

Both include `transition: opacity 0.3s ease` for smooth turn changes.

### File: `js/app.js`

`videoBoard.updateTurnTint()` is called at 5 turn-change points:
1. Game start (`handleGameStart`)
2. Local move sent
3. Opponent move received
4. Player reconnect
5. Opponent reconnect

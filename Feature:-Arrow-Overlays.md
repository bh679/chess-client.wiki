[[Home]] · [[Features]] · Arrow Overlays

# Feature: Arrow Overlays

**Status:** Implemented | **Module:** `js/arrows.js`, `js/board.js` | **Category:** Analysis

## Overview

SVG arrow overlays on the chess board for visualizing engine recommendations and user annotations. Engine arrows (blue) automatically appear during analysis/replay showing the best move and principal variation. User arrows (red) are drawn via right-click-drag for commentary and planning.

## User-Facing Behaviour

- During analysis/replay, **blue arrows** appear on the board showing the engine's best move (thick) and continuation line (lighter, up to 3 moves)
- Engine arrows update automatically when stepping through moves in replay mode
- **Right-click-drag** from one square to another draws a **red arrow** on the board
- **Right-click** a square (no drag) toggles a **red highlight** on that square
- Drawing the same arrow again removes it (toggle behaviour)
- **Left-clicking** anywhere or making a move clears all user arrows and highlights
- Engine arrows and user arrows coexist — clearing user arrows does not affect engine arrows
- Arrows scale automatically with the board when the window is resized

## Technical Details

### File: `js/arrows.js`

The `ArrowOverlay` class manages an SVG element positioned on top of a board container.

| Method | Purpose |
|---|---|
| `constructor(boardEl)` | Creates SVG with `viewBox="0 0 8 8"`, defines arrowhead markers, creates engine/user layer groups |
| `setEngineArrows(bestMoveUci, bestLineUci)` | Draws best move (blue `#3b82f6`, width 0.25) and PV continuation (light blue `#93c5fd`, width 0.18) |
| `clearEngineArrows()` | Removes engine arrows only |
| `addUserArrow(from, to)` | Adds red arrow; toggles off if duplicate |
| `toggleHighlight(square)` | Toggles red square highlight |
| `clearUserAnnotations()` | Removes all user arrows and highlights |
| `clear()` | Removes everything |

**Coordinate system:** The SVG `viewBox="0 0 8 8"` maps directly to the 8x8 grid. Square centers are at `(fileIdx + 0.5, rankIdx + 0.5)`. This means arrows scale automatically with the board — no resize listener needed.

**Arrow rendering:** Each arrow is an SVG `<line>` with a `<marker>` arrowhead. Endpoints are shortened by 0.2 units so arrowheads don't cover piece centers.

### File: `js/board.js`

- Imports and instantiates `ArrowOverlay` in the Board constructor
- Exposes `getArrowOverlay()` for external access (used by `app.js`)
- Right-click event handlers: `contextmenu` (prevent default), `mousedown` button 2 (start), `mouseup` button 2 (end)
- Clears user annotations on left-click, `_executeMove()`, and `executeAIMove()`

### File: `js/app.js`

- `updateEngineArrows()` reads analysis data for the current ply and calls `setEngineArrows()`
- Called from `replayGoToMove()` (on each navigation step) and `setMainBoardAnalysis()` (when analysis completes)
- `clear()` called in `exitReplayMode()` and `startNewGame()`

## Screenshots

![User red arrow from e2 to e4](images/arrow-overlays-user-arrow.png)

User-drawn red arrow showing intended pawn advance.

![Engine analysis arrows in replay mode](images/arrow-overlays-engine-arrows.png)

Blue engine arrows during replay analysis — thick arrow for best move, lighter arrows for PV continuation.

![Both engine and user arrows together](images/arrow-overlays-both.png)

Red user arrow coexisting with blue engine arrows during replay.

## Configuration

| Setting | Value | Location |
|---|---|---|
| Engine best move color | `#3b82f6` (blue) | `js/arrows.js` |
| Engine PV color | `#93c5fd` (light blue) | `js/arrows.js` |
| User arrow color | `#dc2626` (red) | `js/arrows.js` |
| SVG z-index | 50 | `css/style.css` |

## Integration

- **Board Analysis** (`js/analysis.js`) — provides `bestMoveUci` and `bestLineUci` data consumed by arrow overlay
- **Review on Main Board** (`js/app.js`) — arrows displayed during main-board replay mode
- **Board** (`js/board.js`) — arrow overlay attached to board container, event handlers integrated

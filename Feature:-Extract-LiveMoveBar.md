[[Home]] · [[Features]] · Extract LiveMoveBar

# Feature: Extract LiveMoveBar

**Status:** Implemented | **Module:** `js/live-move-bar.js`, `js/app.js` | **Category:** Refactor

## Overview

Extracts all live move bar and live review logic from `app.js` into a dedicated `LiveMoveBar` ES6 class module. This is a pure refactor with no user-facing behaviour changes — it reduces `app.js` by ~320 lines and improves cohesion by keeping all live-game move strip logic in one place.

## User-Facing Behaviour

No change. The live move bar and live review mode behave identically before and after this refactor.

## Technical Details

### File: `js/live-move-bar.js`

New 442-line module containing the `LiveMoveBar` class.

| Method | Purpose |
|--------|---------|
| `constructor({...})` | Accepts board, game, ai, timer, DOM elements, and getter callbacks; wires button listeners |
| `activate()` / `fade()` / `reset()` | Show/hide/clear the move strip |
| `appendMove(san, side, plyIndex)` | Add a move chip to the strip with click-to-review behaviour |
| `updateButtons()` | Enable/disable nav buttons based on review state and move count |
| `highlightPly(plyIndex)` | Highlight the active move chip and scroll it into view |
| `enter(targetPly)` | Enter live review mode, saving game state and disabling board |
| `exit()` | Exit live review, restoring game state and applying buffered moves |
| `goToMove(plyIndex)` | Navigate to a specific ply in review mode |
| `next()` / `prev()` / `goToStart()` / `goToEnd()` | Review navigation shortcuts |
| `pushReviewMove(moveData)` | Append a move to the review history (used by reconnect/opponent handlers) |
| `pushPendingMove(payload)` | Buffer a move received during review |
| `getLastReviewFen()` | Return the FEN of the last recorded review position |

**Public getters:** `isReviewing`, `reviewMoves`, `reviewStartingFen`

**Settable callbacks:**
- `onNeedEval` — called when the eval bar should refresh (position changed during review)
- `onExitReview` — called after review teardown; app.js handles multiplayer turn logic, AI re-trigger, status update

### File: `js/app.js`

- Added `import { LiveMoveBar } from './live-move-bar.js'`
- Instantiates `liveMoveBar` with constructor injection for all DOM elements and getter callbacks
- Sets `onNeedEval` and `onExitReview` callbacks after construction
- Updated `replayController` callbacks (`fadeLiveMoveBar`, `exitLiveReview`, `isLiveReview`) to delegate to `liveMoveBar`
- Removed ~320 lines of old function definitions and button event listeners

## Configuration

No new settings. Existing live review behaviour is unchanged.

## Integration

`LiveMoveBar` depends on:
- `Board` — `render()`, `setInteractive()`, `clearPremove()`, `getArrowOverlay()`
- `Game` — `chess.history()`, `chess.loadPgn()`, `chess.load()`, `makeMoveSan()`, `isGameOver()`, `_lastMove`
- `AI` — `stop()`
- `Timer` — `isEnabled()`, `setTime()`
- `ReplayController` — receives callbacks so replay mode can fade/exit live review

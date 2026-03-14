[[Home]] · [[Features]] · Extract Replay Controller

# Feature: Extract Replay Controller

**Status:** Implemented | **Module:** `js/replay-controller.js` | **Category:** Refactor

## Overview

Extracted ~500 lines of replay-mode code from `app.js` into a new `ReplayController` ES6 class module. This is a pure refactor with no behaviour changes, reducing `app.js` size and improving maintainability through better separation of concerns.

## User-Facing Behaviour

No user-facing changes. All existing replay functionality works identically:
- Enter replay mode from game browser or post-game summary
- Navigate forward/back with buttons and keyboard shortcuts
- Auto-play through game moves
- Clock reconstruction from move timestamps
- Move list highlighting
- Analysis integration (accuracy, move classification, engine arrows)

## Technical Details

### File: `js/replay-controller.js`

New ES6 class extracted from `app.js`. Uses dependency injection via constructor.

| Method | Description |
|--------|-------------|
| `enter(gameRecord)` | Enter replay mode with a game record |
| `exit(startNew)` | Exit replay mode, optionally start new game |
| `goToMove(ply)` | Navigate to specific ply index |
| `next()` / `prev()` | Step forward/backward one move |
| `goToStart()` / `goToEnd()` | Jump to beginning/end |
| `togglePlayback()` / `stopPlayback()` | Auto-play controls |

### Constructor Dependencies

```js
new ReplayController({ board, game, sound, timer, dom, callbacks })
```

- `board` — Board instance for rendering and arrow overlays
- `game` — Game instance for chess.js position loading
- `dom` — Object of DOM element references
- `callbacks` — Hooks back to app.js for analysis, shared review, routing

### Analysis Integration

Analysis functions remain in `app.js`. The controller communicates via callbacks:
- `callbacks.onAnalysisUpdate()` — triggers analysis detail, eval bar, engine arrows
- `callbacks.resetAnalysis()` — cleans up analysis state on exit
- `callbacks.onRunAnalysis(gameRecord)` — triggers auto-analysis on enter

### Bonus Fix: Router `silentUpdate`

Fixed a latent bug where `router.silentUpdate()` triggered route handlers because it set `window.location.hash` directly (fires `hashchange` asynchronously). Now uses `history.replaceState` which avoids firing `hashchange` entirely.

## Screenshots

![Replay mode entered — starting position](images/replay-controller-entered.png)

Replay mode showing starting position with move list, replay controls, and result banner.

![Navigation — mid-game with analysis](images/replay-controller-navigation.png)

Navigated to 1...e5 with engine analysis arrows and move classification.

![Checkmate position](images/replay-controller-checkmate.png)

Final checkmate position (Qxf7#) with king highlighted and evaluation display.

## Integration

| Module | Interaction |
|--------|-------------|
| `app.js` | Imports and instantiates controller, wires callbacks for analysis, shared review, routing |
| `board.js` | Renders board positions, manages arrow overlays |
| `game.js` | Loads FEN positions via `chess.load()` |
| `router.js` | Updates URL when entering replay mode |
| `browser.js` | Triggers `replayController.enter()` when user selects a game |

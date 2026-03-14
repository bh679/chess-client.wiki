[[Home]] · [[Features]] · Analysis Controller

# Feature: Analysis Controller

**Status:** Implemented | **Module:** `js/analysis-controller.js`, `js/constants.js` | **Category:** Refactor

## Overview

Extracts all analysis display and coordination logic from the monolithic `app.js` into a dedicated `AnalysisController` ES6 class. Shared constants (`CLASSIFICATION_ICONS`, `ANALYSIS_CACHE_KEY`) moved to a common module to eliminate duplication between `app.js` and `replay.js`.

## User-Facing Behaviour

No user-facing changes — this is a pure refactor. All analysis features work identically:

- Move classification icons (brilliant, great, best, excellent, good, book, inaccuracy, mistake, miss, blunder)
- Accuracy bars for white and black
- Eval bar updates during replay navigation
- Engine arrows showing best move and principal variation
- Critical moment navigation
- Post-game summary integration
- Shared review analysis sharing

## Technical Details

### File: `js/analysis-controller.js`

| Method | Purpose |
|--------|---------|
| `constructor(opts)` | Accepts DOM elements: board, evalBar, moveList, progress, accuracy, detail, critical nav buttons, summary button |
| `runAnalysis(gameRecord, options)` | Runs Stockfish analysis with cache check, progress bar, shared review support |
| `setAnalysis(result)` | Sets analysis data and updates all UI panels |
| `loadCachedAnalysis(serverId)` | Loads cached analysis from localStorage |
| `addClassificationIcons()` | Renders move quality icons in the move list |
| `renderAccuracy()` | Renders accuracy bars for both sides |
| `updateAnalysisDetail(ply)` | Updates the detail panel (classification, eval, best move, PV line) |
| `updateEngineArrows(ply)` | Draws best-move arrows on the board overlay |
| `updateCriticalNav(ply)` | Enables/disables critical moment prev/next buttons |
| `goToPrevCritical(ply)` | Navigates to previous critical moment |
| `goToNextCritical(ply)` | Navigates to next critical moment |
| `updateEvalBar(ply)` | Updates eval bar for current position |
| `reset()` | Clears all analysis UI state |
| `stopEngine()` | Stops the replay analysis engine |
| `stopPostGameEngine()` | Stops the post-game analysis engine |
| `getPostGameEngine()` | Lazily creates and returns the post-game engine |
| `setNavigationCallbacks(stop, goTo)` | Wires replay navigation for critical moment jumps |

### File: `js/constants.js`

Shared constants used by both `AnalysisController` and `ReplayViewer`:

- `CLASSIFICATION_ICONS` — mapping of classification names to display text and CSS classes
- `ANALYSIS_CACHE_KEY` — localStorage key for analysis cache

### File: `js/app.js`

Removed 12 functions and 3 state variables. Replaced with a single `analysisCtrl` instance that delegates to `AnalysisController`. Wired into `ReplayController` callbacks for analysis lifecycle events.

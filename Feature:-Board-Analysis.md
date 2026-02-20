[[Home]] · [[Features]] · Board Analysis

# Feature: Board Analysis

**Status:** Implemented | **Module:** `js/analysis.js`, `js/app.js`, `js/replay.js` | **Category:** Analysis

## Overview

Board Analysis provides automated post-game evaluation using a dedicated Stockfish WASM worker. Every move is classified by centipawn loss, accuracy percentages are calculated per side, and critical moments (large evaluation swings) are highlighted for easy navigation.

## User-Facing Behaviour

- **Auto-Analyze toggle** — green slider in the replay header, defaults ON, persists to localStorage
- **Progress bar** — animates during analysis showing how many positions have been evaluated
- **Classification icons** — appear on each move in the move strip: ✓ best, ● good, ?! inaccuracy, ? mistake, ?? blunder
- **Accuracy panel** — shows White and Black accuracy percentages with colour-coded bars and move breakdowns
- **Detail panel** — updates per-move showing classification, centipawn loss, engine evaluation, best move, and principal variation line
- **Critical moment navigation** — ◀ Crit / Crit ▶ buttons jump between moves where the evaluation swung ≥200 centipawns
- **Cache** — analysis results are cached in localStorage (LRU, max 20 games) keyed by server ID; reopening a cached game loads instantly
- **Toggle OFF** — disabling analysis clears all icons, panels, and markers from the UI immediately

## Technical Details

### File: `js/analysis.js` (518 lines — new)

| Class / Function | Purpose |
|---|---|
| `AnalysisEngine` | Creates a dedicated Stockfish WASM web worker for position evaluation |
| `analyze(moves, startingFen, options)` | Evaluates every position at given depth, returns positions, accuracy, critical moments |
| `stop()` | Cancels a running analysis |
| `destroy()` | Terminates the web worker |

- **UCI protocol parsing** — extracts depth, score (cp/mate), and principal variation from `info` lines
- **Move classification** — centipawn loss thresholds: best (0), good (1–49), inaccuracy (50–99), mistake (100–299), blunder (300+)
- **Accuracy formula** — `max(0, 100 - avgCpLoss * 0.5)` per side
- **Critical moments** — positions where eval swing ≥200cp between consecutive moves
- **localStorage LRU cache** — max 20 entries keyed by `serverId`, evicts oldest on overflow

### File: `js/app.js` (main-board replay integration)

| Function | Purpose |
|---|---|
| `runMainBoardAnalysis(gameRecord)` | Checks cache, lazy-creates engine, runs depth-18 analysis with progress |
| `setMainBoardAnalysis(result)` | Stores result, adds icons, renders accuracy, shows detail |
| `addClassificationIcons()` | Prepends icon spans to `.strip-move[data-ply]` elements |
| `renderAccuracy()` | Builds accuracy-side divs with bars and breakdowns |
| `updateAnalysisDetail()` | Updates detail panel for current `replayPly` |
| `updateCriticalNav()` | Shows/hides and enables/disables crit nav buttons |
| `resetMainBoardAnalysis()` | Clears all analysis UI elements |

Wired into: `enterReplayMode()` (auto-trigger), `replayGoToMove()` (detail update), `exitReplayMode()` (cleanup).

### File: `js/replay.js` (overlay replay integration)

The overlay ReplayViewer has parallel analysis integration via `setAnalysis()`, `showAnalysisProgress()`, `_addClassificationIcons()`, `_renderAccuracySummary()`, `_updateDetailPanel()`, and `_updateCriticalNav()`.

## Configuration

| Setting | Storage | Default | Description |
|---|---|---|---|
| Auto-Analyze | `localStorage('chess-auto-analyze')` | `true` | Whether analysis runs automatically when a game is opened |
| Analysis Cache | `localStorage('chess-analysis-cache')` | empty | LRU cache of up to 20 analysis results |
| Analysis Depth | Hardcoded | 18 | Stockfish search depth per position |

## Integration

- **AnalysisEngine** — uses Stockfish WASM (`stockfish.js` / `stockfish.wasm`) via a dedicated web worker, separate from the AI game-play worker
- **Review on Main Board** — analysis triggers in `enterReplayMode()` and updates on each `replayGoToMove()` call
- **Overlay Replay Viewer** — analysis triggers in `ReplayViewer.open()` via the `_analyzeCallback` set by `GameBrowser`
- **Game Browser** — `browser.js` contains `_runAnalysis()` with cache logic for the overlay path
- **localStorage** — shared toggle key between overlay and main-board paths

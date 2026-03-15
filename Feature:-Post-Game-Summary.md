[[Home]] · [[Features]] · Post-Game Summary

# Feature: Post-Game Summary

**Status:** Implemented | **Module:** `js/post-game-summary.js`, `js/analysis.js` | **Category:** Analysis

## Overview

A chess.com-style post-game summary screen that displays per-player accuracy percentages and a breakdown of move classifications across 10 types. Accuracy is calculated using a win-probability-based formula (matching chess.com/lichess), where each move's accuracy is derived from expected points lost rather than raw centipawn loss. The summary auto-triggers after every game ends and is also available via a "Game Summary" button when reviewing past games.

## User-Facing Behaviour

- **Auto-triggers** after every game end (checkmate, stalemate, timeout, draw, insufficient material, threefold repetition, 50-move rule)
- Shows **"Analyzing game..."** loading text with a progress bar while Stockfish evaluates positions
- Displays the **game result** in the header (e.g., "Checkmate! White wins", "Draw — Stalemate")
- Shows **per-player accuracy** as large percentage values with colour-coded fill bars
- Shows a **classification breakdown grid** with 10 move types, centered icon+label pairs, and per-side counts
- Types with zero counts for both sides are hidden (except Best, Good, Inaccuracy, Mistake, Blunder which always show)
- Three action buttons: **Game Review** (enters replay mode), **New Game** (starts fresh), **Close** (dismisses modal)
- **"Game Summary" button** appears in the main-board replay controls and full-screen replay viewer after analysis completes
- Clicking the backdrop closes the modal
- After closing the summary in a multiplayer game, a **"Summary" button** appears next to the Rematch button — clicking it reopens the same modal without re-running analysis

## Move Classification Types

| Type | Icon | Colour | Criteria |
|------|------|--------|----------|
| Brilliant | !! | Cyan | Best move that involves a material sacrifice and position is not already winning |
| Great | ! | Blue | Best move with significant eval swing (≥100cp improvement) |
| Best | ✓ | Green | Top engine move (0 centipawn loss) |
| Excellent | ● | Bright green | Very small expected points loss (<0.02) |
| Good | ● | Green | Small expected points loss (<0.05) |
| Book | ≡ | Brown/gray | Opening move (ply ≤ 8) with negligible centipawn loss |
| Inaccuracy | ?! | Yellow | Moderate expected points loss (≥0.05) |
| Mistake | ? | Orange | Significant expected points loss (≥0.10) |
| Miss | × | Red-orange | Failed to capitalise when opponent blundered |
| Blunder | ?? | Red | Large expected points loss (≥0.20) |

## Technical Details

### File: `js/post-game-summary.js`

| Class/Method | Purpose |
|---|---|
| `PostGameSummary` | Modal overlay component |
| `show(gameRecord, analysisResult)` | Display with pre-computed analysis |
| `showWithAnalysis(record, engine, serverId, callbacks)` | Run analysis then display |
| `close()` | Hide the modal |
| `reopen()` | Re-show the modal without rebuilding DOM (used by multiplayer Summary button) |
| `isOpen()` | Check if modal is visible |
| `_buildDOM()` | Create DOM structure (overlay, content, header, progress, body, actions) |
| `_renderResult(gameRecord)` | Set header text from game result |
| `_renderBody(gameRecord, summary)` | Build accuracy bars and classification grid |

### File: `js/analysis.js` (extended)

| Addition | Purpose |
|---|---|
| `CACHE_VERSION = 3` | Invalidates old cached results (bumped for accuracy formula change) |
| `MATERIAL_VALUES` | Piece values for sacrifice detection |
| `_winProbability(cp)` | Sigmoid win probability: `1 / (1 + 10^(-cp/400))` |
| `_countMaterial(fen)` | Parse FEN for piece material totals |
| `_classifyMove(prevFen, currFen, posIdx, positions)` | Extended to produce 10 classification types |
| `_calculateAccuracy()` | Win-probability-based per-move accuracy with all 10 type counters |

### File: `js/app.js` (wiring)

| Addition | Purpose |
|---|---|
| `postGameSummary` instance | Global summary modal |
| `buildCurrentGameRecord()` | Converts local DB game to replay-compatible format |
| `triggerPostGameSummary()` | Creates engine, sets callbacks, triggers analysis |
| Auto-trigger after game-over | Called after checkmate/stalemate/timeout detection |
| `replaySummaryBtn` | "Game Summary" button in main-board replay controls |
| `mpSummaryBtn` | "Summary" button in multiplayer rematch controls; calls `postGameSummary.reopen()` |
| `onClose` callback | Calls `mpUI.showSummaryButton()` to reveal Summary button after modal is dismissed |

## Screenshots

![Post-game summary loading state](images/post-game-summary-loading.png)

"Analyzing game..." text visible below the progress bar while Stockfish evaluates each position.

![Post-game summary complete](images/post-game-summary-complete.png)

Complete summary showing player accuracy (65.6% vs 90.6%), classification grid with centered icon+label pairs, and action buttons.

## Configuration

| Setting | Default | Storage |
|---|---|---|
| Analysis depth | 18 | Hardcoded in `triggerPostGameSummary()` |
| Cache version | 3 | `CACHE_VERSION` in `analysis.js` |
| Always-shown types | Best, Good, Inaccuracy, Mistake, Blunder | Hardcoded in `_renderBody()` |

## Integration

| Module | Interaction |
|---|---|
| `analysis.js` | Provides the analysis engine with 10-type classification |
| `app.js` | Auto-triggers summary, wires buttons, manages lifecycle |
| `replay.js` | "Summary" button in full-screen replay viewer header |
| `database.js` | `getLocalGame()` provides game record for summary |
| `board.js` | No direct interaction — summary overlays the board |

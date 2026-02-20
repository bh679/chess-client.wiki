[[Home]] · [[Features]] · Evaluation Bar

# Feature: Evaluation Bar

**Status:** Implemented | **Module:** `js/eval-bar.js` | **Category:** Analysis

## Overview

Vertical evaluation bar that shows which side is winning and by how much, similar to the evaluation bar on chess.com. The bar fills from bottom (black advantage) to top (white advantage) with a smooth sigmoid mapping for readable visuals. Works in both live play (quick depth-12 evaluation after each move) and game review (full-depth analysis).

## User-Facing Behaviour

- A vertical bar appears to the left of the chess board when the "Eval Bar" toggle is enabled in the settings panel.
- During live play, the bar updates automatically after each move with a quick depth-12 evaluation from Stockfish.
- During game review (replay), the bar reflects the full-depth analysis score at each position.
- The bar displays a numeric centipawn or mate score label (e.g., "+1.2" or "M3").
- The fill percentage uses a sigmoid curve so that small advantages produce visible changes while extreme evaluations are clamped between 5% and 95%.
- The toggle defaults to off and its state is persisted across sessions via localStorage.

## Technical Details

### File: `js/eval-bar.js`

| Class / Function | Purpose |
|---|---|
| `EvalBar` | Main class managing the evaluation bar DOM element, fill updates, and score display |
| `EvalBar.update(cp)` | Accepts a centipawn score and updates the bar fill and label using sigmoid mapping |
| Sigmoid formula | `2 / (1 + e^(-cp / 400)) - 1`, mapped to a 5-95% fill range |

### File: `js/analysis.js`

| Function | Purpose |
|---|---|
| `quickEval()` | Runs a fast depth-12 Stockfish evaluation on the current position for live play |

### File: `js/app.js`

| Function | Purpose |
|---|---|
| `liveEval()` | Called after each move during live play; triggers `quickEval()` and passes the result to the EvalBar |

### File: `js/replay.js`

Integration with the replay viewer so the evaluation bar updates as the user steps through moves during game review.

### Other Files

- `css/style.css` — styling for the evaluation bar (width, gradient, transitions, responsive layout)
- `index.html` — DOM container for the evaluation bar and the settings toggle

### Stockfish Worker Architecture

The feature uses 3 independent Stockfish WASM workers to avoid blocking:

| Worker | Purpose |
|---|---|
| Game AI worker | Computes the AI opponent's moves during live play |
| Live eval worker | Runs `quickEval()` after each move for the evaluation bar during live play |
| Replay analysis worker | Runs full-depth analysis for the evaluation bar during game review |

## Screenshots

![Evaluation bar enabled during a game](images/eval-bar-enabled.png)

The evaluation bar is visible to the left of the board after enabling the "Eval Bar" toggle in settings. The bar shows the current position evaluation with a numeric score label.

## Configuration

| Setting | Default | Storage | Description |
|---|---|---|---|
| Eval Bar toggle | Off | `localStorage` key `chess-eval-bar` | Show or hide the evaluation bar |

## Integration

- **Settings Panel** (`[[Feature: Settings Panel]]`) — the "Eval Bar" toggle is added to the settings panel, persisted in localStorage.
- **AI Opponents** (`[[Feature: AI Opponents]]`) — shares the Stockfish WASM engine but uses a separate worker instance for evaluation.
- **Board Analysis** (`[[Feature: Board Analysis]]`) — during game review, the eval bar consumes scores from the same analysis pipeline.
- **Replay Viewer** (`[[Feature: Replay Viewer]]`) — the bar updates as the user steps through replay moves.

---

*Introduced in v0.10.0000 — PR [#52](https://github.com/bh679/chess-client/pull/52)*

**Status:** Idea
**Priority:** Medium

## Overview
Add an evaluation bar (like chess.com's) showing which side is winning. The bar fills toward white or black based on the Stockfish evaluation score.

## Behavior
- **During live games:** Off by default (to avoid distraction). Can be toggled on in settings.
- **During game review:** On by default. Shows the evaluation at each position as user steps through moves.

## Implementation Ideas
- Use the existing Stockfish WASM engine to evaluate the current position
- Display as a vertical or horizontal bar alongside the board
- Color gradient: white side vs black side, with the split point indicating advantage
- Show centipawn score or "mate in N" text alongside the bar

## Files Likely Affected
- `js/app.js` — toggle logic, evaluation trigger
- `js/ai.js` — expose evaluation method (not just best move)
- `css/style.css` — bar styling
- New `js/eval-bar.js` module
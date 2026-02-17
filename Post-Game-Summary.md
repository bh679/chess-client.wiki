**Status:** Idea | **Priority:** Medium

Show a post-game summary screen that classifies every move as brilliant, great, best, book, good, inaccuracy, mistake, or blunder.

## Features
- **Move classification** — analyze each move with Stockfish and classify based on centipawn loss:
  - !! Brilliant — a surprising strong move the engine did not initially prefer
  - ! Great — a strong move with minimal centipawn loss
  - Best — the top engine choice
  - Book — a known opening move from the opening book
  - Good — a reasonable move with small centipawn loss
  - ?! Inaccuracy — a move that loses ~50-100 centipawns
  - ? Mistake — a move that loses ~100-300 centipawns
  - ?? Blunder — a move that loses 300+ centipawns or misses a forced win
- **Summary stats** — count of each classification type per player
- **Accuracy score** — overall accuracy percentage for each player
- **Game phases** — breakdown by opening, middlegame, endgame
- Color-coded move list with classification icons

## Implementation Notes
- Run Stockfish analysis on each position at sufficient depth (depth 18-20)
- Compare player move eval vs best move eval to calculate centipawn loss
- "Brilliant" detection: move must be non-obvious (not top engine choice at low depth) but strong
- "Book" detection: check against an opening book database or known ECO lines
- Cache analysis results so re-viewing does not re-analyze

## Dependencies
- Stockfish WASM evaluation (already available via `ai.js`)
- Works well with [[Evaluation Bar]] and [[Analysis and Review]]
- Builds on the existing replay viewer in `browser.js`

## Files Likely Affected
- New `js/post-game-summary.js` module
- `js/browser.js` — integrate summary into replay viewer
- `js/ai.js` — batch position analysis API
- `css/style.css` — move classification colors, summary panel layout
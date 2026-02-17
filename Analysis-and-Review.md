**Status:** Idea
**Priority:** Medium

## Overview
Build post-game analysis features that help players understand their games and improve.

## Features
- **Move accuracy indicators** — classify each move (best, good, inaccuracy, mistake, blunder)
- **Best move suggestions** — show what the engine would have played
- **Blunder/mistake highlighting** — visual markers on the move list
- **Position evaluation** — centipawn score at each position
- **Critical moments** — identify turning points where the advantage shifted

## Dependencies
- Requires Stockfish WASM evaluation (already available via `ai.js`)
- Works well with [[Evaluation Bar]] for visual display
- Builds on the existing replay viewer in `browser.js`

## Files Likely Affected
- New `js/analysis.js` module
- `js/browser.js` — integrate analysis into replay viewer
- `css/style.css` — move classification colors, analysis panel
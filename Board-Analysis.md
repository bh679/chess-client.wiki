**Status:** Idea | **Priority:** Medium

Core analysis engine that evaluates chess positions and classifies moves using Stockfish WASM.

## Workflow
1. After a game ends (or during review), the player triggers analysis
2. Stockfish evaluates each position in the game
3. Each move is classified: best, good, inaccuracy, mistake, blunder
4. Centipawn evaluations are stored for every position
5. Critical moments (where advantage shifted significantly) are identified

## Features
- **Position evaluation** — centipawn score at each position via Stockfish WASM
- **Move classification** — classify each move (best, good, inaccuracy, mistake, blunder)
- **Best move suggestions** — show what the engine would have played
- **Critical moments** — identify turning points where the advantage shifted

## Repos Affected
- `bh679/Chess` — new analysis module, integration with existing Stockfish WASM in `ai.js`

## Implementation Approach
- Create a new `js/analysis.js` module that:
  - Takes a list of moves (PGN or move array)
  - Runs Stockfish evaluation on each position
  - Classifies moves based on centipawn loss thresholds
  - Returns structured analysis data (evaluations, classifications, best moves)
- This is a **data layer** — it produces analysis results but does not handle UI
- The UI for displaying analysis is handled by [[Analysis Review]]

## Dependencies
- Stockfish WASM (already available via `ai.js`) | **Status:** Done | **Page exists:** No (built-in)

## Files Likely Affected

### Chess (client)
- New `js/analysis.js` — core analysis engine module
- `js/ai.js` — may need to expose Stockfish evaluation API for batch analysis

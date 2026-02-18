[[Home]] · [[Roadmap]] · Evaluation Bar

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Add an evaluation bar (like chess.com's) showing which side is winning. The bar fills toward white or black based on the Stockfish evaluation score.

## Workflow
1. **During live games:** off by default (to avoid distraction). Can be toggled on in settings.
2. **During game review:** on by default. Shows the evaluation at each position as user steps through moves.
3. The bar updates in real-time as the position changes (after each move or during analysis).
4. Shows centipawn score or "Mate in N" text alongside the bar.

## Repos Affected
- `bh679/Chess` — evaluation bar component, live evaluation integration, replay integration

## Implementation Approach

### 1. Create `js/eval-bar.js` module
New ES module exposing an `EvalBar` class:

- **Constructor(`containerEl`)** — creates the bar DOM structure inside the given container
- **`update(evalScore)`** — updates the bar position and score text
  - `evalScore` is in centipawns (positive = white advantage, negative = black)
  - Special handling for mate scores: "M3" / "-M5"
  - Bar fill: map eval to a percentage (e.g., +300cp → 75% white, -300cp → 25% white)
  - Use a sigmoid-like mapping so extreme evaluations don't pin the bar at 100%/0%
- **`show()` / `hide()`** — toggle visibility
- **`setOrientation(color)`** — flip the bar direction for black's perspective

### 2. Bar rendering
- Vertical bar alongside the board (left side or right side)
- White section on bottom, black section on top
- Split point moves up/down based on evaluation
- Score text in the center or at the split point
- Colors: white (#fff or light) and dark (#333 or black side)
- Height matches the board height

### 3. Live game evaluation
During live play (when toggle is on):
- After each move, send the current FEN to Stockfish for quick evaluation
- Use a low depth (depth 12) for fast response
- Requires a separate eval request — could reuse the AI worker during opponent's turn, or use a lightweight request
- The eval bar calls `ai.requestEval(fen)` — a new method that returns just the evaluation score (not a best move)

### 4. Add `requestEval` to `js/ai.js`
New method that sends:
```
position fen <fen>
go depth 12
```
And parses only the `info ... score cp <value>` line without waiting for `bestmove`. Returns just the centipawn value. Should not conflict with active move computation.

### 5. Replay/analysis integration
When viewing a game with analysis data from [[Board Analysis]]:
- The eval bar reads pre-computed evaluations from the analysis result
- No additional Stockfish computation needed
- Updates on each move step in the replay viewer

### 6. Integration with `js/app.js` and `index.html`
- Add eval bar container in the HTML next to the board
- Add "Evaluation Bar" toggle in settings (off by default for live, on for replay)
- `app.js` manages the eval bar instance, calls `update()` after each move

## Dependencies
- [[Board Analysis]] — provides pre-computed evaluations for replay mode | **Status:** Planned | **Page exists:** Yes
- Stockfish WASM (already available) for live evaluation

## Files Likely Affected

### Chess (client)
- New `js/eval-bar.js` — EvalBar class (rendering, score mapping, orientation)
- `js/ai.js` — add `requestEval(fen)` method for quick position evaluation
- `js/app.js` — eval bar instance, settings toggle, update calls after moves
- `js/replay.js` — integrate eval bar with analysis data during replay
- `index.html` — eval bar container element alongside the board
- `css/style.css` — eval bar styling, vertical layout, colors, score text

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (dedicated module, sigmoid eval mapping)
- [ ] Bar placement (vertical, alongside board)
- [ ] Live eval method (low-depth Stockfish request)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_The live evaluation during play requires careful handling to avoid interfering with the AI's move computation. The `requestEval` method should only run when Stockfish isn't computing a move (e.g., during the opponent's turn)._

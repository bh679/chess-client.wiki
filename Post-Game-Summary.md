[[Home]] · [[Roadmap]] · Post Game Summary

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Show a post-game summary screen that classifies every move as brilliant, great, best, book, good, inaccuracy, mistake, or blunder — with per-player accuracy scores and game phase breakdowns.

## Workflow
1. Game ends (checkmate, resignation, timeout, draw)
2. A "Game Summary" button/overlay appears
3. Clicking it triggers analysis via [[Board Analysis]] (with progress indicator)
4. Once complete, the summary screen appears showing:
   - Per-player accuracy percentage
   - Move classification breakdown (count of each type per player)
   - Color-coded move list with classification icons
   - Game phase breakdown (opening, middlegame, endgame)
5. User can click "Review Game" to open the detailed [[Analysis Review]]

## Repos Affected
- `bh679/Chess` — summary screen UI, extended classification logic, game phase detection

## Implementation Approach

### 1. Extended move classification
[[Board Analysis]] provides basic classifications (best, good, inaccuracy, mistake, blunder). The Post-Game Summary adds:

- **!! Brilliant** — a surprising strong move: not the engine's top choice at low depth (depth 8) but the best or near-best at high depth. Centipawn loss < 10 AND not in engine's top 3 at low depth.
- **! Great** — a strong move with ≤ 20cp loss that maintains or improves the position
- **Book** — opening moves matching known ECO lines. Detect by checking if the position is in a simple opening book (hardcoded common openings or a small JSON database of ECO lines)

### 2. Game phase detection
Split the game into phases based on material and move count:
- **Opening** — first 10 moves (20 plies) or until a pawn structure changes significantly
- **Middlegame** — from end of opening until material drops below a threshold (e.g., both sides < 20 points material)
- **Endgame** — remainder of the game

### 3. Summary screen UI (`js/post-game-summary.js`)
New ES module rendering the summary as a modal overlay:

- **Header:** "Game Summary" with both player names
- **Accuracy bars:** horizontal bar for each player showing accuracy percentage
- **Classification grid:** table with rows for each classification type, columns for white/black counts
- **Phase breakdown:** accuracy per phase (opening/middlegame/endgame) for each player
- **Move list:** scrollable color-coded move list (can reuse elements from [[Analysis Review]])
- **Actions:** "Review Game" button (opens Analysis Review), "New Game" button, "Close" button

### 4. Integration with `js/app.js`
After game ends:
- Show "Game Summary" button alongside the existing game-over status
- On click: check for cached analysis, run analysis if needed, show summary
- Auto-show option: in settings, toggle to auto-show summary after every game

### 5. Consume Board Analysis data
This feature does NOT run its own Stockfish analysis — it uses [[Board Analysis]] as the analysis engine and extends the results with brilliant/great/book classifications.

## Dependencies
- [[Board Analysis]] — core analysis engine providing evaluations and basic classifications | **Status:** Planned | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- New `js/post-game-summary.js` — summary screen UI and extended classification logic
- `js/app.js` — "Game Summary" button after game ends, auto-show toggle
- `js/analysis.js` — consumed (not modified) for analysis data
- `css/style.css` — summary screen layout, accuracy bars, classification colors
- `index.html` — summary modal container (or created dynamically)

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (extend Board Analysis data, separate summary UI)
- [ ] Extended classification rules (brilliant, great, book)
- [ ] Game phase detection method
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_The brilliant move detection is approximate — chess.com's algorithm uses deeper multi-depth analysis. This simplified version compares low-depth vs high-depth top moves. Book detection uses a hardcoded opening database rather than a full opening book file._

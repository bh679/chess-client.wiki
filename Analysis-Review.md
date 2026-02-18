[[Home]] · [[Roadmap]] · Analysis Review

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

UI for reviewing and displaying game analysis — move classifications, blunder highlighting, best move suggestions, and an evaluation graph integrated into the replay viewer.

## Workflow
1. Player opens the replay viewer for a completed game
2. An "Analyze" button triggers [[Board Analysis]] to run (with progress bar)
3. Once analysis completes, the UI enriches the replay view with analysis data
4. Each move in the move strips shows its classification (color-coded icon)
5. Blunders and mistakes are visually highlighted in the move list
6. Clicking a move shows the best alternative move and centipawn evaluation
7. Critical moments are marked with indicators for easy navigation
8. An accuracy summary panel shows per-player stats

## Repos Affected
- `bh679/Chess` — integrate analysis display into the replay viewer UI

## Implementation Approach

### 1. Extend `js/replay.js`
The existing `ReplayViewer` class renders the board, move strips, and playback controls. Add analysis integration:

- **`setAnalysis(analysisResult)`** — accepts the output from `AnalysisEngine.analyze()` and enriches the UI
- **Move classification icons** — for each move in the move strips, add a colored dot/icon:
  - Best: green ✓
  - Good: light green
  - Inaccuracy: yellow ?!
  - Mistake: orange ?
  - Blunder: red ??
- **Move detail panel** — when a move is selected, show a side panel with:
  - Classification and centipawn loss
  - Best move the engine found (shown as text and optionally as an arrow on the board)
  - Principal variation (engine's predicted line)
  - Centipawn evaluation at this position
- **Critical moment markers** — highlight critical moves in the move strips with a special indicator (e.g., red border). Add "Next critical moment" / "Previous critical moment" navigation buttons.

### 2. Create analysis trigger in `js/browser.js`
When opening a game in the replay viewer:
- Check if cached analysis exists in localStorage (`chess-analysis-<serverId>`)
- If cached: load and pass to `ReplayViewer.setAnalysis()`
- If not cached: show an "Analyze" button in the replay viewer
- On click: instantiate `AnalysisEngine`, call `analyze()`, show progress bar
- On completion: cache result, pass to `setAnalysis()`

### 3. Accuracy summary panel
After analysis, show a summary overlay or panel:
- Per-player accuracy percentage
- Move classification breakdown (count of each type)
- Material advantage graph (optional, using canvas or SVG)

### 4. CSS styling
- Move classification colors (green, yellow, orange, red gradient)
- Analysis panel layout (side panel or bottom panel in replay viewer)
- Progress bar for analysis in progress
- Critical moment indicators

## Dependencies
- [[Board Analysis]] — provides the analysis data (evaluations, classifications) | **Status:** Planned | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- `js/replay.js` — add `setAnalysis()`, move classification display, detail panel, critical moment navigation
- `js/browser.js` — analysis trigger button, cache check, progress UI
- `js/analysis.js` — consumed (not modified) for running analysis
- `css/style.css` — classification colors, analysis panel, progress bar styling

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (extend ReplayViewer, analysis trigger in browser)
- [ ] Move classification visual design (colored dots/icons)
- [ ] Analysis detail panel (side panel with best move, eval, PV)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_This feature is purely UI/display — it depends entirely on [[Board Analysis]] for the underlying data. The [[Evaluation Bar]] feature could also plug into this same analysis data to show a live eval bar during replay._

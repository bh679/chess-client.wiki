[[Home]] · [[Features]] · Average Move Time

# Feature: Average Move Time

**Status:** Implemented | **Module:** `js/post-game-summary.js` | **Category:** Analysis

## Overview

Displays the average time between moves for each player in the post-game summary modal. Uses existing move timestamp data to compute per-side averages, shown between the accuracy bars and the move classification grid.

## User-Facing Behaviour

- After a game ends, the post-game summary shows an "Avg Move Time" row
- White's average is displayed on the left, Black's on the right
- Times under 60 seconds show as decimal seconds (e.g., "8.0s")
- Times 60 seconds or more show as minutes:seconds (e.g., "1:23")
- If no timestamp data is available (e.g., imported games), the row is hidden

## Technical Details

### File: `js/post-game-summary.js`

| Method | Purpose |
|--------|---------|
| `_computeAvgMoveTime(gameRecord)` | Iterates through moves, computing time from consecutive timestamps. Returns `{ white, black }` averages in seconds. |
| `_formatMoveTime(seconds)` | Formats seconds as "Xs" or "M:SS" depending on magnitude. |
| `_renderBody()` (updated) | Renders the timing row between accuracy bars and classification grid. |

The computation follows the same timestamp-difference pattern used in `app.js:reconstructClocks()` — each move's time is `(move.timestamp - prevTimestamp) / 1000`, starting from `gameRecord.startTime`.

### File: `css/style.css`

Added `.pgs-timing` styles using CSS grid (`grid-template-columns: 1fr auto 1fr`) to match the existing layout pattern.

## Screenshots

![Post-game summary with average move time](images/avg-move-time-summary.png)

The "Avg Move Time" row appears between the accuracy percentages and the move classification breakdown.

## Bug Fixes (v1.49.0000)

Three bugs fixed in PR #110:

1. **Avg time missing during analysis** — `_renderProgressiveBody` didn't include the timing row. Fixed by adding it between the accuracy row and classification grid (same position as `_renderBody`), so it shows immediately when the summary opens.

2. **"Analyzing game..." text persisted after analysis** — Missing `.pgs-progress-text.hidden { display: none }` CSS rule. The progress bar had its own rule but the text element didn't, so `classList.add('hidden')` had no visual effect. Bug introduced by PR #97 (Progressive Game Summary).

3. **Multiplayer games never showed avg time** — `buildMultiplayerGameRecord` built moves without `timestamp` and omitted `startTime`. Fixed by tracking `multiplayerGameStartTime` and `multiplayerMoveTimes[]` during live games, populated via `startMultiplayerGame()`, `board.onMove`, and `mp.onOpponentMove`.

## Configuration

No configuration required. The feature activates automatically when move timestamp data is present.

## Integration

- **post-game-summary.js** — renders the timing row in both `_renderBody()` and `_renderProgressiveBody()`
- **gameRecord.moves** — reads `timestamp` field from each move (set by `app.js` via `Date.now()` for local games, `multiplayerMoveTimes[]` for online games)
- **gameRecord.startTime** — used as the baseline for the first move's time calculation (`g.createdAt` for local, `multiplayerGameStartTime` for online)

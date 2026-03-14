[[Home]] · [[Features]] · Game Summary Move Time Stats

# Feature: Game Summary Move Time Stats

**Status:** Implemented | **Module:** `js/post-game-summary.js`, `css/style.css` | **Category:** Analysis

## Overview

The timing row in the post-game summary is tappable. Each tap cycles through five per-player move-time statistics, giving a richer picture of pacing without adding visual clutter.

## User-Facing Behaviour

- The timing row defaults to **Avg Move Time** when the summary opens
- Tapping or clicking the row cycles through five stats in order:
  1. Avg Move Time
  2. Median Move Time
  3. Longest Move
  4. Shortest Move
  5. Total Moves
- After **Total Moves**, the next tap wraps back to **Avg Move Time**
- White's value is shown on the left, black's on the right
- **Total Moves** displays a plain integer (e.g. `18`); all others display in seconds (`12.5s`) or `m:ss` for moves over a minute
- A pointer cursor and a brief opacity dip on tap signal that the row is interactive

## Technical Details

### File: `js/post-game-summary.js`

| Item | Purpose |
|------|---------|
| `MOVE_STAT_DEFS` | Constant array of 5 stat definitions — key, label, format (`time` or `count`) |
| `_computeMoveTimeStats(gameRecord)` | Builds per-player time arrays from move timestamps; returns `{ white, black }` each with `{ avg, median, max, min, count }` |
| `_buildTimingRow(gameRecord)` | Creates the tappable DOM row, stores element refs, calls `_applyTimingStat()`, attaches click handler |
| `_cycleTimingStat()` | Advances `_timingStatIndex` modulo 5 then calls `_applyTimingStat()` |
| `_applyTimingStat()` | Reads current stat def and updates the three DOM elements (white value, label, black value) |
| `_formatStatValue(value, format)` | Routes to `_formatMoveTime` for time stats, returns plain integer string for count |

### File: `css/style.css`

`.pgs-timing-tappable` adds `cursor: pointer`, `user-select: none`, `touch-action: manipulation` (removes the 300ms mobile tap delay), and `:active { opacity: 0.6 }`.

## Screenshots

![Avg Move Time — default view](images/move-time-stats-avg.png)

Default stat on summary open: Avg Move Time per player.

![Longest Move](images/move-time-stats-longest.png)

After two taps: Longest Move.

![Total Moves](images/move-time-stats-total.png)

After four taps: Total Moves, shown as a plain integer.

## Integration

- Reads `gameRecord.moves[].timestamp` and `gameRecord.startTime` — no engine or server dependency
- Works in both the immediate `show()` path and the progressive `showWithAnalysis()` path
- Timing row is omitted if no timestamp data is present

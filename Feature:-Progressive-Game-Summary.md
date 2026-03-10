[[Home]] · [[Features]] · Progressive Game Summary

# Feature: Progressive Game Summary

**Status:** Implemented | **Module:** `js/post-game-summary.js`, `js/analysis.js`, `css/style.css` | **Category:** Analysis

## Overview

Numbers in the post-game summary screen populate live as each move is analyzed by Stockfish, rather than appearing all at once when analysis finishes. Classification counts (Brilliant, Best, Blunder, etc.) and accuracy percentages tick up individually, with a grey-and-flash animation that highlights each change.

## User-Facing Behaviour

- The post-game summary modal opens immediately when the game ends, showing the full classification grid with `0` counts (greyed out at 30% opacity)
- As each move is evaluated, the relevant count increments and flashes to full brightness, then fades back to grey over ~0.7 seconds
- Accuracy percentages for both players update continuously and stabilise on the final value
- The progress bar advances in sync with the number updates
- After analysis completes, zero-count rows for rare types (Brilliant, Great, etc.) are hidden

## Technical Details

### File: `js/analysis.js`

Move classification was moved inline into the evaluation loop. Previously, all positions were evaluated first, then classified in a second pass. Now each move is classified as soon as the next position's eval is available, enabling a running summary to be emitted on every `onProgress` callback.

| Change | Detail |
|--------|--------|
| Inline classification | `positions[i]` classified after `positions[i+1]` is evaluated |
| Running summary | `runningSummary` tracks counts + running accuracy per side |
| `onProgress` payload | Extended with `summary` field (snapshot of running summary) |

### File: `js/post-game-summary.js`

| Method | Purpose |
|--------|---------|
| `_renderProgressiveBody(gameRecord)` | Renders skeleton with all 10 rows showing `0`; stores DOM refs; applies `pgs-count-loading` (grey) |
| `_updateSummary(summary)` | Called on each `onProgress` tick; delegates per-element updates to `_flashUpdate` |
| `_flashUpdate(el, newText)` | Updates text; restarts CSS animation if value changed |

### File: `css/style.css`

```css
@keyframes pgs-count-flash {
  0%   { opacity: 1; }
  100% { opacity: 0.3; }
}
.pgs-count-loading { opacity: 0.3; }
.pgs-count-flash   { animation: pgs-count-flash 0.7s ease-out forwards; }
```

[[Home]] · [[Features]] · Time Controls

# Feature: Time Controls

**Status:** Implemented | **Module:** `js/timer.js`, `js/app.js` | **Category:** Time Controls

## Overview

Configurable game clocks for timed play. Supports preset time controls, custom configurations, asymmetric player times, and increment per move.

## User-Facing Behaviour

- Timer displayed in player bars alongside captured pieces
- Active player's timer highlighted green
- Timer counts down during the active player's turn
- Low time warning: timer turns red below 30 seconds
- Clock format: `m:ss` (or `h:mm:ss` for longer games)
- Time increment added after each move
- Game ends on timeout with appropriate result

### Preset Time Controls

| Name | Time | Increment |
|------|------|-----------|
| No Timer | — | — |
| Bullet 1+0 | 1 min | 0s |
| Blitz 3+2 | 3 min | 2s |
| Rapid 5+0 | 5 min | 0s |
| Rapid 10+0 | 10 min | 0s |
| Classical 30+0 | 30 min | 0s |
| Custom | User-defined | User-defined |

### Custom Time Control

A modal dialog allows configuring:
- Minutes and seconds per player
- Increment seconds
- Asymmetric time (different allocations per side)

### Pre-Game Timer Selection

Before the first move, clicking a player's timer opens a dropdown with preset options. Selecting a preset or "Custom..." applies the time control.

## Technical Details

### File: `js/timer.js`

**Class:** `Timer`

| Method | Purpose |
|--------|---------|
| `constructor(whiteEl, blackEl)` | Binds to timer display elements |
| `setTimeControl(config)` | Configure time (minutes, seconds, increment per side) |
| `start(side)` | Start the clock for a side |
| `stop()` | Pause the active clock |
| `switchSide()` | Stop current side's clock, add increment, start other side |
| `getTime(side)` | Get remaining time in milliseconds |
| `isExpired(side)` | Check if a side has run out of time |
| `reset()` | Reset both clocks to initial time |
| `render()` | Update display elements with current times |

### Tick Interval

The timer uses a 100ms `setInterval` for countdown precision. Each tick:
1. Subtracts elapsed time from the active side
2. Checks for timeout
3. Updates the display

### Timeout Handling

When a clock reaches zero:
1. Timer fires a `timeout` callback
2. `app.js` handles the game-over: the side that ran out loses
3. Result stored as `'0-1'` or `'1-0'` with reason `'timeout'`

### Time Format

```javascript
formatTime(ms) {
  const totalSeconds = Math.ceil(ms / 1000);
  const hours = Math.floor(totalSeconds / 3600);
  const minutes = Math.floor((totalSeconds % 3600) / 60);
  const seconds = totalSeconds % 60;
  // Returns "m:ss" or "h:mm:ss"
}
```

### Animations Auto-Disable

When a time control is active, piece movement animations are automatically disabled to reduce overhead and keep gameplay responsive.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Time control preset | No Timer | Runtime state |
| Custom time | — | Runtime state |

## Integration

- **`js/app.js`** — configures timer on new game, switches sides after moves, handles timeout
- **`js/ai.js`** — reads remaining time to adjust search depth
- **`js/database.js`** — stores time control format in game metadata
- **`js/replay.js`** — reconstructs clock state from move timestamps during playback

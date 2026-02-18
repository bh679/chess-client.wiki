[[Home]] · [[Features]] · Replay Viewer

# Feature: Replay Viewer

**Status:** Implemented | **Module:** `js/replay.js` | **Category:** Game History

## Overview

A fullscreen game playback overlay that reconstructs and displays completed games move by move. Includes playback controls, clock reconstruction, and keyboard navigation.

## User-Facing Behaviour

### Board Display
- Separate board rendered in the replay overlay (does not modify the main game board)
- Shows the position at each move step
- Piece images use the currently selected art style

### Move Navigation
- Horizontal move strips for white and black moves
- Active move highlighted in green
- Move strips auto-scroll to keep the active move visible
- Click any move in the strip to jump to that position

### Playback Controls

| Button | Action |
|--------|--------|
| ⏮ | Jump to starting position |
| ◀ | Step back one move |
| ▶ / ⏸ | Play/pause auto-advance |
| ▶ | Step forward one move |
| ⏭ | Jump to final position |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| ← Left Arrow | Previous move |
| → Right Arrow | Next move |
| Space | Play/pause |
| Home | Go to start |
| End | Go to end |
| Escape | Close viewer |

### Clock Reconstruction
- If the game had a time control, timers are reconstructed from move timestamps
- Active player's timer highlighted green during playback
- Clock values calculated by subtracting elapsed time per move from initial time
- Increment added after each move

### Game Metadata
- Header shows game date, mode (Standard/Chess960), and time control
- Result displayed at the bottom (e.g., "White wins by checkmate")

## Technical Details

### File: `js/replay.js`

**Class:** `ReplayViewer`

| Method | Purpose |
|--------|---------|
| `constructor()` | Creates replay overlay DOM structure |
| `open(gameData)` | Load game data and show the viewer |
| `close()` | Hide the viewer, stop playback |
| `_goToMove(index)` | Render position at a specific move index |
| `_stepForward()` | Advance one move |
| `_stepBack()` | Go back one move |
| `_togglePlay()` | Start/stop auto-advance |
| `_renderBoard(fen)` | Render a board position from FEN |
| `_buildMoveStrips()` | Create horizontal move lists |
| `_reconstructClocks(moves, timeControl)` | Calculate clock state at each move |
| `_setupKeyboardControls()` | Bind keyboard event listeners |
| `_setupScrollButtons(strip)` | Add scroll buttons to move strips |

### Position Reconstruction

The viewer does not replay moves through the chess engine. Instead, each move stores its resulting FEN position, so the viewer simply renders the FEN at each step.

### Auto-Play Timing

During auto-play, the delay between moves is calculated from actual move timestamps:
- Minimum delay: 200ms
- Maximum delay: 5000ms
- Actual delay: clamped between min and max

### Clock Reconstruction Algorithm

```
For each move:
  elapsed = move.timestamp - previousMove.timestamp
  activePlayer.time -= elapsed
  activePlayer.time += increment
```

## Integration

- **`js/browser.js`** — opens replay viewer with selected game data
- **`js/app.js`** — mounts replay viewer, provides close callback
- **Server API** — `GET /api/games/:id` provides full game data with moves
- **`css/style.css`** — replay overlay, board, controls, and move strip styling

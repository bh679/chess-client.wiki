[[Home]] · [[Features]] · Review on Main Board

# Feature: Review on Main Board

**Status:** Implemented | **Module:** `js/app.js`, `js/browser.js` | **Category:** Game History

## Overview

Allows users to replay saved games directly on the full-size main board instead of only in the smaller modal overlay (Replay Viewer). Clicking a game in the Game Browser now enters review mode on the main board by default, with full move navigation, auto-playback, and clock reconstruction.

## User-Facing Behaviour

- **Click a game in Game History** to review it on the main board (default behaviour)
- **Blue border and glow** appears on the board during replay mode
- **Status bar** shows "Replay Mode" with the current move
- **Move list** appears below the board as a horizontal scrollable strip
- **Playback controls**: Start, Previous, Play/Pause, Next, End buttons
- **Keyboard shortcuts**: Arrow keys (prev/next), Space (play/pause), Home/End (start/end)
- **Auto-playback** uses timestamp-based delays (200-5000ms, clamped)
- **Clock reconstruction** shows historical time remaining in the player bars
- **Confirmation popup** ("Abandon Game?") appears only when abandoning a live in-progress game
- **No confirmation** when switching between game reviews or when the current game is over
- **New Game** exits replay mode, removes the border, and starts a fresh game

## Technical Details

### File: `js/app.js`

| Function | Purpose |
|----------|---------|
| `enterReplayMode(gameRecord)` | Async entry point: confirms if live game, stops AI/timer, precomputes move data, disables board, shows controls |
| `exitReplayMode(startNew)` | Stops playback, resets state, re-enables board, hides controls |
| `replayGoToMove(ply)` | Loads FEN position, sets last-move highlight, updates timers and status |
| `replayNext/Prev/GoToStart/GoToEnd` | Navigation functions |
| `startReplayPlayback/stopReplayPlayback` | Auto-advance with timestamp-based delays |
| `reconstructClocks(gameRecord)` | Builds clock snapshots from move timestamps and time control |
| `buildReplayMoveList(gameRecord)` | Renders clickable SAN moves into the move list strip |
| `showConfirmation(message, title)` | Reusable async confirmation modal, returns `Promise<boolean>` |

### File: `js/board.js`

| Method | Purpose |
|--------|---------|
| `setInteractive(enabled)` | Enables/disables board click and drag input |

### File: `js/browser.js`

Game row click handler prefers `onReviewOnBoard` callback when available, falling back to the modal Replay Viewer.

## Configuration

| Setting | Default | Notes |
|---------|---------|-------|
| Auto-play delay | 200-5000ms | Clamped from move timestamps |
| Board border colour | `#64b5f6` | Blue with `rgba(100, 181, 246, 0.4)` glow |
| Confirmation trigger | `!isReplayMode && moveCount > 0 && !game.isGameOver()` | Only for live games |

## Integration

- **[[Feature: Game Browser]]** — provides the `onReviewOnBoard` callback for game selection
- **[[Feature: Replay Viewer]]** — preserved as fallback; shares no code but uses similar navigation patterns
- **[[Feature: AI Opponents]]** — AI is stopped when entering replay mode
- **[[Feature: Time Controls]]** — timer is stopped during replay; clocks are reconstructed from move data
- **[[Feature: Chess Board]]** — `setInteractive(false)` disables input during replay

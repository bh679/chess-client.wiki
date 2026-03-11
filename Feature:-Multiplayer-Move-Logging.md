[[Home]] · [[Features]] · Multiplayer Move Logging

# Feature: Multiplayer Move Logging

**Status:** Implemented | **Module:** `js/app.js`, `js/database.js` | **Category:** Persistence

## Overview

Multiplayer games now persist all moves to the local database (localStorage), enabling post-game replay, game browser history, and server sync for online games. Previously, multiplayer games disabled database persistence entirely, causing moves to be lost after page reload.

## User-Facing Behaviour

- All multiplayer moves (own and opponent) are saved to localStorage in real-time
- Post-game summary shows the complete move list with analysis
- Multiplayer games appear in the Game Browser (My Games tab) with full replay support
- Game results (checkmate, resignation, etc.) are persisted
- Reconnection replays are recorded so no moves are lost on disconnect/reconnect
- Chess960 multiplayer games use the correct starting FEN for replay

## Technical Details

### File: `js/app.js`

| Location | Change |
|----------|--------|
| `startMultiplayerGame()` | Creates a local DB game entry via `db.createGame()` (was set to `null`) |
| `board.onMove()` multiplayer branch | Calls `db.addMove()` for the player's own moves |
| `mp.onOpponentMove` (main path) | Calls `db.addMove()` for opponent moves |
| `mp.onOpponentMove` (live review branch) | Calls `db.addMove()` for opponent moves during live review |
| `mp.onGameEnd` | Calls `db.endGame()` to persist game result |
| `mp.onReconnect` replay loop | Calls `db.addMove()` for each replayed move |
| `buildMultiplayerGameRecord()` | Uses `verboseHistory[0].before` for starting FEN instead of hardcoded standard FEN |

### File: `js/database.js`

No changes — uses existing `createGame()`, `addMove()`, and `endGame()` methods. Moves are stored in localStorage under the `chess-local-games` key and synced to the server in the background every 10 seconds.

## Configuration

No new configuration. Uses existing localStorage persistence and background sync infrastructure.

## Integration

- **`js/database.js`** — local-first persistence layer (unchanged, reused)
- **`js/browser.js`** — Game Browser now shows multiplayer games with full move history
- **`js/replay.js`** — Replay viewer can play back all multiplayer moves
- **`js/analysis.js`** — Post-game summary receives complete move data for accuracy calculation

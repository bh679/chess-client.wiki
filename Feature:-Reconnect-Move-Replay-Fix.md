[[Home]] · [[Features]] · Reconnect Move Replay Fix

# Feature: Reconnect Move Replay Fix

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Live Multiplayer

## Overview

Fixed a bug where players reconnecting to an active game received "Error: Invalid move: d4" and could not resume play. The `onReconnect` handler now initialises the board from the starting FEN before replaying moves, and also populates the live move strip so move history is visible after reconnect.

## User-Facing Behaviour

- Reconnecting to an in-progress game correctly restores the board to the current position
- The move strip shows the moves played before the disconnect
- Game is immediately playable after reconnect — no error dialogs or stuck board

## Technical Details

### File: `js/app.js`

| Change | Description |
|--------|-------------|
| Use `payload.startingFen` in `startMultiplayerGame` | Initialises the chess instance from the starting position instead of the current FEN |
| `appendLiveMove` calls in replay loop | Populates the move strip UI for each replayed move |
| `liveReviewMoves.push` in replay loop | Restores the in-game review history so past-move navigation works |
| `activateLiveMoveBar()` after replay | Shows the move bar if there are moves to display |

**Root cause:** `startMultiplayerGame(payload.fen, ...)` loaded the current board state, then the loop called `game.makeMoveSan(san)` for each historical move — applying moves on top of the already-advanced board → chess.js threw `Error: Invalid move`.

**Fix:** Pass `payload.startingFen` (null for standard chess, custom FEN for Chess960) so the board starts at the initial position. Moves are then replayed correctly.

## Integration

- Server (`chess-api/rooms.js`) stores and sends `startingFen` in the reconnect WebSocket payload
- For standard games: `startingFen` is `null` — `new Chess(undefined)` uses the default starting position
- For Chess960: `startingFen` is the randomized back-rank FEN set when the room was created

## Related

- [[Feature: Multiplayer Reconnection]]
- [[Feature: Live Move Review]]

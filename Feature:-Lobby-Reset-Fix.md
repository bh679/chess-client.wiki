[[Home]] · [[Features]] · Lobby Reset Fix

# Feature: Lobby Reset Fix

**Status:** Implemented | **Module:** `js/app.js`, `js/multiplayer.js` | **Category:** Multiplayer / Reconnection

## Overview

Prevents a bug where a player's board could reset to the starting position mid-game after a WebSocket reconnect. The `onLobbyJoined` handler now checks if a game is actively in progress before allowing the board to reset.

## User-Facing Behaviour

- During a multiplayer game, if the WebSocket drops and reconnects, the board and timer are preserved
- The game no longer silently resets to the lobby state mid-game
- Normal lobby flow (creating/joining rooms) is unaffected

## Technical Details

### File: `js/app.js`

Guard at the top of `mp.onLobbyJoined`:

| Condition | Action |
|-----------|--------|
| `mp.isActive() && moveCount > 0 && !game.isGameOver()` | Reject `lobby_joined`, log diagnostic, preserve board state |
| Otherwise | Normal lobby join flow (unchanged) |

### File: `js/multiplayer.js`

Diagnostic `console.warn` when `lobby_joined` arrives while `this.active === true`, logging the payload room ID and current room ID for debugging.

### File: `rooms.js` (chess-api)

Server-side `console.log` in `attemptLobbyReconnect` with session, room, side, status, and move count to help trace future occurrences.

## Root Cause

When a player disconnects and the auto-reconnect triggers `joinRoom`, the server may route to `attemptLobbyReconnect` instead of `attemptReconnect` under certain edge conditions (room cleaned up, grace period expired, or rematch state). The client's `onLobbyJoined` handler unconditionally called `game.newGame()`, resetting the board to the starting position and clearing all move history.

## Integration

- **Multiplayer Reconnection** — this fix complements the existing reconnection system by adding a defensive guard against unexpected lobby state transitions
- **Diagnostics** — logs `lobby_joined_rejected` events for telemetry analysis

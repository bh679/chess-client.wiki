[[Home]] · [[Features]] · WS Reconnect Game Fix

# Feature: WS Reconnect Game Fix

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Real-time Communication

## Overview

Fixes a bug where a WebSocket disconnect during a live multiplayer game caused the client to permanently abandon the game, even though the server room was still active. The fix adds a client-side fallback: when `auth_ok { inRoom: false }` arrives during an active game, the client attempts to manually re-join the room before giving up.

This complements the server-side fix in chess-api v1.18 (see [[Feature: Multiplayer Reconnection]] for server details).

## Bug

Diagnosed from Game 630 diagnostics (iPhone Safari):

- iPhone Safari WS disconnected at +94.3s
- Reconnected at +95.4s (1.1s gap — 1s exponential backoff delay)
- Server returned `auth_ok { inRoom: false }`
- Client treated this as "game ended" → set `mp.active = false`
- Game became unplayable despite the room being active on the server
- Video (WebRTC P2P) continued working throughout — it's fully independent

## Fix

**File:** `js/app.js` — `mp.onConnected` handler

When `inRoom: false` arrives and a game is active with a known `roomId`:

1. Show "Re-joining game..." in the connection indicator
2. Call `mp.joinRoom(mp.roomId, null)` to attempt manual re-join
3. If the server responds with `reconnect`, `onReconnect` fires and restores the game
4. If that also fails, `onError` fires with "Not in a room" → treated as game-over

Only falls back to "Game ended — connection to room was lost" if there's no `roomId` to try.

## Integration

- **`multiplayer.js`** — `mp.joinRoom()` sends a `join_room` message over the reconnected WS
- **`chess-api`** — `rooms.joinRoom()` detects the existing session and calls `attemptReconnect()`, which sends full game state in a `reconnect` message
- **`app.js` `mp.onReconnect`** — existing handler restores `multiplayerActive`, board state, and clocks

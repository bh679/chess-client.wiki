[[Home]] · [[Features]] · Multiplayer Reconnection

# Feature: Multiplayer Reconnection

**Status:** Implemented | **Module:** `js/multiplayer.js`, `js/multiplayer-ui.js`, `js/app.js` | **Category:** Game Modes

## Overview

Robust connection recovery for multiplayer games. When a WebSocket connection drops, the client automatically reconnects with exponential backoff, rejoins the active room, and resumes the game. Visual status indicators keep players informed throughout the process.

## User-Facing Behaviour

- **Auto-reconnect** — if the connection drops during a game, the client retries up to 10 times with increasing delays (1s, 2s, 4s... up to 30s max), giving roughly 5 minutes to recover
- **Connection status indicator** — shows current state in real-time:
  - Green "Connected" when the connection is healthy
  - Yellow pulsing "Reconnecting... (N/10)" during retry attempts
  - Red "Connection lost" when all retries are exhausted
  - Yellow "Opponent disconnected" when the other player drops
- **Heartbeat monitoring** — a ping is sent every 15 seconds; if no response arrives within 5 seconds, the connection is assumed dead and reconnection begins
- **Seamless game resumption** — after reconnecting, moves continue to work normally with no user action required
- **"Not in a room" recovery** — if the server reports the player is not in a room (e.g. after server restart), the connection is cleanly closed and the game ends gracefully instead of showing a confusing error

## Technical Details

### File: `js/multiplayer.js`

| Method | Purpose |
|--------|---------|
| `_startHeartbeat()` | Sends `ping` every 15s, sets 5s pong timeout |
| `_stopHeartbeat()` | Clears heartbeat interval and timeout |
| `_attemptReconnect()` | Exponential backoff reconnection (10 attempts, 30s max) |
| `_roomConnected` | Tracks whether the server confirmed room membership |

The `auth_ok` handler now reads `payload.inRoom` to determine whether the server successfully rejoined the room. The `error` handler intercepts "Not in a room" messages and triggers a clean disconnect instead of showing an alert.

### File: `js/multiplayer-ui.js`

`setConnectionStatus(status, detail)` accepts an optional `detail` parameter for custom messages (e.g. retry count). Supports five states: `connected`, `reconnecting`, `disconnected`, `opponent-disconnected`, `connection-lost`.

### File: `js/app.js`

Wires the `onReconnecting` and `onConnectionLost` callbacks to the UI. The `onConnected` handler checks `payload.inRoom` and either shows "Connected" (room rejoined) or "Connection lost" (room no longer available).

### File: `css/style.css`

Adds a CSS pulse animation for the `reconnecting` state and a danger color for `connection-lost`.

## Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Max reconnect attempts | 10 | ~5 minutes total reconnect window |
| Max backoff delay | 30 seconds | Exponential: 1s, 2s, 4s, 8s, 16s, 30s... |
| Heartbeat interval | 15 seconds | Application-level ping |
| Pong timeout | 5 seconds | Time to wait for pong before assuming disconnect |
| Server disconnect grace | 60 seconds | Server-side timer before game abandonment |

## Integration

- **chess-api `ws.js`** — `auth_ok` now includes `{ inRoom, roomId }` fields so the client knows whether room rejoin succeeded. Added application-level `ping`/`pong` handler.
- **chess-api `rooms.js`** — existing `attemptReconnect()` handles server-side room rejoin and `sessionRooms` mapping restoration.

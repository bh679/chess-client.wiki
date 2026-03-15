[[Home]] · [[Features]] · Connection Status in Lobby

# Feature: Connection Status in Lobby

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `index.html` | **Category:** Multiplayer

## Overview

The connection status indicator ("Connected", "Reconnecting...", "Opponent disconnected", etc.) now appears inside the lobby panel below the board, not only during active games. Players can see their connection state while waiting for an opponent or configuring game settings in the lobby.

## User-Facing Behaviour

- The connection status label appears in the lobby panel below the "Waiting for opponent to join..." text and above the game settings row
- Shows "Connected" in green when the WebSocket connection is healthy
- Shows "Reconnecting..." in yellow when attempting to reconnect
- Shows "Opponent disconnected" in yellow when the other player's connection drops
- Shows "Connection lost" when the session cannot be recovered
- Status updates in real-time and mirrors the same indicator shown during active games

## Technical Details

### File: `js/multiplayer-ui.js`

| Method | Change |
|---|---|
| `_initElements()` | Added `this.lobbyConnectionStatus = document.getElementById('lobby-connection-status')` |
| `setConnectionStatus(status, detail)` | Mirrors `className` and `textContent` to `this.lobbyConnectionStatus` alongside the existing in-game element |

### File: `index.html`

Added `<div id="lobby-connection-status" class="mp-connection-status connected">Connected</div>` inside `#lobby-panel`, between the waiting section and the settings row. Uses the existing `mp-connection-status` CSS class — no new styles required.

## Screenshots

![Lobby panel showing Connected status while waiting for opponent](images/connection-status-lobby-waiting.png)

Connection status ("Connected") visible in lobby panel below "Waiting for opponent to join..."

![Lobby panel showing Reconnecting status](images/connection-status-lobby-reconnecting.png)

Status updates live — here showing "Reconnecting..." during a connection interruption.

## Configuration

No settings or storage. The element is always present in the lobby panel DOM and mirrors the in-game status element automatically.

## Integration

- **`multiplayer-ui.js`** — `setConnectionStatus()` drives both the in-game `#mp-connection-status` and the new `#lobby-connection-status` elements
- **`app.js`** — calls `mpUI.setConnectionStatus()` on all connection lifecycle events (connected, reconnecting, opponent disconnected, connection lost)

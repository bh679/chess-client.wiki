[[Home]] · [[Features]] · Game Error Reports

# Feature: Game Error Reports

**Status:** Implemented | **Module:** `js/diagnostics.js`, `js/video-chat.js`, `js/app.js` | **Category:** Observability

## Overview

Client-side diagnostic event collector that captures WebRTC states, JS errors, game lifecycle events, and device info during gameplay. Events are batched and sent to the server for later querying by game ID, room code, or session. Designed to debug production issues — especially video call failures between mobile devices — without requiring physical device access or Safari Web Inspector.

## User-Facing Behaviour

- Completely invisible — no UI changes, no user interaction required
- Events are collected silently in the background during gameplay
- Data is sent automatically every 15 seconds, on each move, and on page close
- Device info (browser, OS, screen size) is captured automatically

## Technical Details

### File: `js/diagnostics.js`

| Class | Purpose |
|-------|---------|
| `Diagnostics` | Event buffer, batch sender, device detection |

Key methods:
- `record(category, eventType, data)` — buffer an event
- `flush()` — send buffered events to server via POST
- `start()` — begin 15s flush timer + register `beforeunload` handler
- `setContext(gameId, roomCode)` — associate events with current game
- Convenience: `iceStateChange`, `connectionStateChange`, `iceCandidateLocal`, `sdpExchange`, `remoteTrackReceived`, `jsError`, `webrtcError`

### File: `js/video-chat.js`

Instrumented at 7 WebRTC event points:
- ICE server config (count, hasTurn)
- ICE candidate gathered (type: host/srflx/relay, protocol)
- ICE connection state changes
- Connection state changes
- SDP offer/answer exchange
- Remote track received
- Various error conditions

### File: `js/app.js`

Lifecycle wiring:
- `onGameStart` / `onGameEnd` / `onReconnect` / `onRematchStart` — set/clear game context
- Global `window.onerror` and `unhandledrejection` handlers
- `flush()` on every move for timely data delivery
- `flush()` on game end

## Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Flush interval | 15 seconds | Timer-based batch send |
| Max buffer | 200 events | Early flush if exceeded |
| Max batch | 50 events | Per POST request |
| Page close | sendBeacon | Survives mobile Safari tab close |

## Integration

- **Server** (`chess-api/routes/diagnostics.js`) — receives events via POST, queryable via GET
- **VideoChat** — accepts `Diagnostics` instance, instruments all WebRTC events
- **MultiplayerClient** — provides session ID and game context (dbGameId, roomCode)

## Developer Usage

After a game, query diagnostics from the server:

```bash
# All WebRTC events for a game
curl "https://brennan.games/api/chess/diagnostics/game/42?category=webrtc" | jq

# All events for a room
curl "https://brennan.games/api/chess/diagnostics/room/AB12CD" | jq

# Errors for a session
curl "https://brennan.games/api/chess/diagnostics/session/<uuid>?category=error" | jq
```

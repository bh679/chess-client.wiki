[[Home]] · [[Features]] · Connection and Video Logging

# Feature: Connection and Video Logging

**Status:** Implemented | **Module:** `js/app.js`, `js/multiplayer.js`, `js/video-chat.js` | **Category:** Observability

## Overview

Adds 12 missing diagnostic events to make WebSocket disconnection and video connection failures debuggable from production logs. Prompted by game 793, where a board reset and video disconnect produced zero diagnostic events — iOS Safari had killed the tab and `sendBeacon` failed to deliver the buffered events. The underlying connection lifecycle events were never instrumented.

## User-Facing Behaviour

- No change to visible behaviour — all additions are diagnostic-only
- Critical failure events (`ws_connection_lost`, `ws_heartbeat_timeout`, `ws_room_lost`, `video_disconnected`, `video_call_failed`, `camera_denied`) trigger an immediate `diagnostics.flush()` to maximise delivery before the connection dies

## Technical Details

### New Diagnostic Events

| Category | Event Type | Trigger |
|----------|-----------|---------|
| network | `ws_reconnecting` | Each WebSocket reconnect attempt; includes `{ attempt, maxAttempts }` |
| network | `ws_connection_lost` | Max reconnect attempts (10) exhausted |
| network | `ws_heartbeat_timeout` | Pong not received within 5 s of ping |
| network | `ws_room_lost` | Server returns "Not in a room" during active game |
| lifecycle | `video_start_received` | Server `video_start` message received; includes `{ initiator, camMode }` |
| lifecycle | `video_call_started` | `startCall()` completed successfully; includes `{ initiator }` |
| lifecycle | `video_call_failed` | `startCall()` threw an error; includes `{ error }` |
| lifecycle | `camera_acquired` | `getUserMedia` succeeded |
| lifecycle | `camera_denied` | `getUserMedia` failed (permission denied, no device, in use); includes `{ error }` |
| webrtc | `video_disconnected` | ICE restart exhausted — video gave up |
| webrtc | `video_reconnecting` | ICE restart attempt; includes `{ attempt, max }` |
| webrtc | `video_reconnected` | ICE restart succeeded |

### File: `js/multiplayer.js`

Two new callbacks added:

| Callback | Where fired | Purpose |
|----------|-------------|---------|
| `onHeartbeatTimeout` | `_startHeartbeat()`, before `ws.close()` | Signals stale connection before forced close |
| `onRoomLost` | `_handleMessage('error')` when `"Not in a room"` | Signals server-side room loss before reconnect |

### File: `js/video-chat.js`

`requestCamera()` catch block refactored: all four error paths (`NotAllowedError`, `NotFoundError`, `NotReadableError`, generic) now call `this.onCameraError(msg)` before throwing.

### File: `js/app.js`

New callbacks registered on `mp` and `videoChat`:

- `mp.onReconnecting` — records `ws_reconnecting`
- `mp.onConnectionLost` — records `ws_connection_lost` + flushes
- `mp.onHeartbeatTimeout` — records `ws_heartbeat_timeout` + flushes
- `mp.onRoomLost` — records `ws_room_lost` + flushes
- `mp.onVideoStart` — records `video_start_received`, `video_call_started`, `video_call_failed`
- `videoChat.onCameraError` — records `camera_denied` + flushes
- `videoChat.onLocalStream` — records `camera_acquired`
- `videoChat.onDisconnected` — records `video_disconnected` + flushes
- `videoChat.onReconnecting` — records `video_reconnecting`
- `videoChat.onReconnected` — records `video_reconnected`

## Integration

Extends the existing [[Feature: Game Error Reports]] diagnostics system (`js/diagnostics.js`). All new events follow the same `diagnostics.record(category, eventType, data)` pattern and are batched/flushed alongside existing events. No changes to the API or server-side schema.

[[Home]] · [[Features]] · Video Reconnection

# Feature: Video Reconnection

**Status:** Implemented | **Module:** `js/video-chat.js`, `js/app.js` | **Category:** Multiplayer / Video

## Overview

Automatically recovers WebRTC video when the peer connection drops mid-game. Before this fix, any network interruption permanently lost the video feed with only a toast error. Now, the client attempts ICE restart with exponential backoff, and monitors remote video tracks for iOS camera interruptions.

## User-Facing Behaviour

- Video silently recovers within ~2–10s after a transient network hiccup (e.g. mobile network switch, iOS backgrounding)
- "Reconnecting video... (N/5)" toast appears during recovery attempts
- After recovery, the video feed is automatically re-delivered to the active camera mode (board mosaic, King Cam, or Split Cam)
- If all 5 attempts fail, the existing "Video disconnected" error is shown

## Technical Details

### File: `js/video-chat.js`

| Constant | Value | Purpose |
|---|---|---|
| `MAX_RECONNECT_ATTEMPTS` | 5 | Maximum ICE restart attempts before giving up |
| `RECONNECT_BASE_DELAY_MS` | 2000 | Base delay for exponential backoff (2s, 4s, 8s, 16s, 30s) |
| `ICE_DISCONNECT_GRACE_MS` | 4000 | Wait time before restarting on `'disconnected'` (allows self-recovery) |

**`oniceconnectionstatechange` handler:**
- `'disconnected'` → schedules `_attemptIceRestart()` after 4s grace period
- `'failed'` → calls `_attemptIceRestart()` immediately
- `'connected'`/`'completed'` → clears timer, resets counter, calls `onReconnected`

**`_attemptIceRestart()`:**
- Initiator (white) calls `createOffer({ iceRestart: true })`, sets local description, sends new offer
- Non-initiator (black) waits for the restarted offer to arrive (avoids SDP glare)
- Both schedule a follow-up retry at exponential delay
- After `MAX_RECONNECT_ATTEMPTS`, calls `onDisconnected` (existing behaviour)

**Remote track monitoring (in `ontrack` handler):**
- `track.onmute` → calls `onRemoteVideoMuted` callback (iOS backgrounding)
- `track.onunmute` → calls `onRemoteVideoUnmuted` callback; re-delivers stream to displays
- `track.onended` → triggers `_attemptIceRestart()`

### File: `js/app.js`

| Callback | Action |
|---|---|
| `onReconnecting(attempt, max)` | Shows "Reconnecting video... (N/5)" error toast |
| `onReconnected()` | Re-delivers remote stream to videoBoard, kingCam, splitCam |
| `onRemoteVideoMuted()` | Records diagnostic event |
| `onRemoteVideoUnmuted()` | Re-delivers remote stream to all active displays |

## Configuration

No user-facing settings. Constants in `video-chat.js` can be adjusted:
- `MAX_RECONNECT_ATTEMPTS` — increase for more patience on flaky connections
- `ICE_DISCONNECT_GRACE_MS` — increase if `'disconnected'` transitions tend to self-recover

## Integration

- **VideoChat → MultiplayerClient**: ICE restart offer is sent via `sendRtcOffer()` — the signaling server already relays it without modification
- **VideoChat → app.js**: 4 new callbacks wired in app.js
- **app.js → VideoBoard / KingCam / SplitCam**: `onReconnected` and `onRemoteVideoUnmuted` both call `updateRemoteStream()` on all active display modes
- No server-side changes required

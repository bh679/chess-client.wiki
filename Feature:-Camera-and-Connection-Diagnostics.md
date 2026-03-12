[[Home]] · [[Features]] · Camera and Connection Diagnostics

# Feature: Camera and Connection Diagnostics

**Status:** Implemented | **Module:** `js/diagnostics.js`, `js/app.js`, `js/king-cam.js` | **Category:** Diagnostics

## Overview

Adds 6 new diagnostic events covering camera mode switches, stream assignments to video displays, video errors, opponent reconnection, and local camera track end. Also fixes two silent bugs: a missing `KingCam.updateLocalStream()` method and king-cam not resetting on rematch when colours swap.

Prompted by game #800 where a king-cam disconnect and apparent camera swap could not be diagnosed from the existing log.

## New Diagnostic Events

| Event | Category | When it fires |
|-------|----------|---------------|
| `cam_mode_changed` | `video` | Every time `applyCamMode()` switches between king-cam, board-face, split-cam, split-cam-h, or none |
| `local_stream_updated` | `video` | When the local camera stream is (re)assigned to a display (board-face, split-cam, split-cam-h, king-cam) after camera is acquired |
| `remote_stream_updated` | `video` | When the remote stream is (re)assigned to a display on connect, ICE reconnect, or track unmute |
| `video_error` | `webrtc` | When a WebRTC error message is shown to the user (was previously silently swallowed) |
| `opponent_reconnected` | `lifecycle` | When the opponent reconnects after a WebSocket drop |
| `local_track_ended` | `webrtc` | When the local camera hardware track ends (device unplugged or permission revoked) |

## Bugs Fixed

- **`KingCam.updateLocalStream()` missing** — `app.js` called this method on every camera reconnect but it did not exist on `KingCam`, causing the local stream to never refresh in king pieces after a reconnect.
- **King-cam not reset on rematch** — `onRematchStart` reset all other camera displays (videoBoard, splitCam, splitCamH) but not kingCam. Since colours swap on rematch, streams stayed mapped to the original colours, causing each player to see their camera on the wrong king.

## Technical Details

### File: `js/diagnostics.js`

Three new convenience methods added after `webrtcError()`:

| Method | Event recorded |
|--------|---------------|
| `camModeChanged(mode)` | `video / cam_mode_changed` |
| `localStreamUpdated(display, color)` | `video / local_stream_updated` |
| `remoteStreamUpdated(display, color)` | `video / remote_stream_updated` |

### File: `js/king-cam.js`

Added `updateLocalStream(stream, color)` — assigns `this._streams[color] = stream`, matching the existing `updateRemoteStream()` signature.

### File: `js/app.js`

- `videoChat.onLocalStream` — monitors each video track for `onended`, logs `local_stream_updated` after each display update
- `videoChat.onRemoteStream`, `onReconnected`, `onRemoteVideoUnmuted` — logs `remote_stream_updated` after each display update
- `videoChat.onError` — logs `video_error` with message
- `mp.onOpponentReconnected` — logs `opponent_reconnected`
- `applyCamMode(mode)` — logs `cam_mode_changed` at entry
- `mp.onRematchStart` — added `else if (kingCam.isActive())` branch to disable and re-enable king-cam with the new player colour

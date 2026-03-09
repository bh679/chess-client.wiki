[[Home]] · [[Features]] · Video Call Mode

# Feature: Video Call Mode

**Status:** Implemented | **Module:** `js/video-chat.js`, `js/video-ui.js` | **Category:** Game Modes

## Overview

Live peer-to-peer video calling during chess matches using vanilla WebRTC. Players can enable video when creating rooms or matchmaking, and the video feed appears as a picture-in-picture overlay without affecting the chess board layout.

## User-Facing Behaviour

- "Enable Video Call" checkbox in both Play Online and Play with Friend dialogs
- Camera preview modal before joining a video-enabled game — user sees themselves and confirms with "Join with Video"
- Video overlay in top-right corner: remote video (200x150px) above local self-view (100x75px)
- Control bar with mic mute/unmute, camera on/off, and end call buttons
- Video-only matchmaking: video-enabled players only match with other video-enabled players
- Responsive layout: overlay repositions to bottom-right on mobile (<768px)
- Video cleans up automatically when the game ends

## Technical Details

### File: `js/video-chat.js`

WebRTC peer connection manager. Wraps `RTCPeerConnection` with media stream handling.

| Method | Purpose |
|--------|---------|
| `requestCamera()` | `getUserMedia` with error handling per error type |
| `startCall(isInitiator)` | Creates peer connection, adds tracks, creates offer if initiator |
| `handleOffer(sdp)` | Sets remote description, creates and sends answer |
| `handleAnswer(sdp)` | Completes the WebRTC handshake |
| `handleIceCandidate(candidate)` | Adds ICE candidate for NAT traversal |
| `toggleAudio()` / `toggleVideo()` | Enable/disable media tracks |
| `stop()` | Cleanup all streams and connection |
| `hasIceServers()` | Whether ICE servers have been fetched from server |
| `static isSupported()` | Feature detection for WebRTC |

### File: `js/video-ui.js`

DOM management for the video overlay, controls, and camera preview modal.

| Method | Purpose |
|--------|---------|
| `show()` / `hide()` | Toggle video container visibility |
| `setLocalStream()` / `setRemoteStream()` | Assign streams to video elements |
| `showCameraPreview()` / `hideCameraPreview()` | Preview modal lifecycle |
| `updateMicState()` / `updateVideoState()` | Toggle button visual states |
| `showError(msg)` | Error toast with 4s auto-dismiss |

### Signaling Protocol

WebRTC signaling is relayed through the existing WebSocket connection (no new server). Messages: `video_ready`, `video_start`, `rtc_offer`, `rtc_answer`, `rtc_ice`.

## Screenshots

![Enable Video Call in Play Online dialog](images/video-call-mode-online.png)

The "Enable Video Call" checkbox appears below Time Control in the Play Online dialog.

![Enable Video Call in Play with Friend dialog](images/video-call-mode-friend.png)

The same checkbox in the Play with Friend dialog, available when creating a room.

## Changelog

### v1.33 — Connection Reliability Fix

Fixed intermittent failure where players could see their own camera but not their opponent's video feed.

**Root cause:** Race condition in `startCall()` — when the non-initiator's `fetchIceServers()` HTTP request was in flight, the opponent's `rtc_offer` could arrive via WebSocket. `handleOffer()` would create a working peer connection, but then `startCall()` would overwrite it with a new empty one.

**Fixes applied:**
- `startCall()` now checks if `handleOffer()` already created a peer connection with `remoteDescription` set, and returns early
- ICE candidates arriving before any peer connection exists are now queued instead of silently dropped
- ICE servers are pre-fetched at camera preview confirm time, eliminating the async gap
- Diagnostic logging added (`[VideoChat]` prefix) for ICE state, connection state, and remote track events

## Configuration

| Setting | Default | Notes |
|---------|---------|-------|
| STUN servers | Google public STUN | `stun:stun.l.google.com:19302`, `stun:stun1.l.google.com:19302` |
| Video resolution | 640x480 | Ideal, browser may adjust |
| Error toast duration | 4000ms | Auto-dismiss |

## Integration

- **multiplayer.js** — signaling callbacks and send methods for WebRTC messages
- **new-game-menu.js** — reads checkbox state, passes `videoEnabled` to callbacks
- **app.js** — orchestrates the full video lifecycle (camera, preview, signaling, cleanup)
- **chess-api rooms.js** — stores `videoEnabled` on rooms, relays signaling, triggers `video_start` when both players ready
- **chess-api matchmaking.js** — filters matchmaking queue by video preference

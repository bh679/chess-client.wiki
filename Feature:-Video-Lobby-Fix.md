[[Home]] · [[Features]] · Video Lobby Fix

# Feature: Video Lobby Fix

**Status:** Implemented | **Module:** `js/video-chat.js`, `rooms.js` | **Category:** Bug Fix

## Overview

Fixes video and audio connection failures in the multiplayer lobby caused by duplicate WebRTC signaling. The server now prevents duplicate `video_start` broadcasts, and the client guards against redundant call setup and stale SDP answers.

## Problem

The last 3 lobby attempts (rooms D72BXP, Z8GVUM, G8QKH8) all failed to establish stable video/audio connections. Diagnostics revealed:

- Duplicate `video_start` signals from the server when `video_ready` was sent multiple times
- SDP state machine error: "Cannot set remote answer in state stable"
- ICE connection failures requiring restart attempts that exhausted all retries

## User-Facing Behaviour

- Video connects on first attempt in the lobby (no reconnection loops)
- No "Cannot set remote answer" errors in the browser console
- Games can start reliably after video is established
- ICE restart still works when legitimately needed (e.g. network hiccup)

## Technical Details

### File: `chess-api/rooms.js`

| Change | Purpose |
|--------|---------|
| `if (player.videoReady) return;` in `handleVideoReady()` | Prevents duplicate `video_start` broadcasts when client sends `video_ready` more than once |

### File: `chess-client/js/video-chat.js`

| Change | Purpose |
|--------|---------|
| `signalingState !== 'closed'` guard in `startCall()` | Prevents tearing down an active PeerConnection during negotiation |
| `signalingState !== 'have-local-offer'` guard in `handleAnswer()` | Rejects stale SDP answers that arrive for the wrong PeerConnection state |

[[Home]] · [[Features]] · Hide Video Popup on Board

# Feature: Hide Video Popup on Board

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Game Modes

## Overview

When the video board mode is active (camera feeds displayed through chess board squares), the floating video popup overlay is hidden to avoid visual redundancy. The popup only appears as a fallback when board mode is unavailable.

## User-Facing Behaviour

- During a video call with video board mode active, the floating picture-in-picture popup (top-right corner) no longer appears
- Camera feeds are still visible through the chess board squares (light/dark mosaic)
- If video board mode cannot activate (e.g., player color not assigned), the popup shows as a fallback
- Camera preview modal before the call is unaffected
- Error toasts still display if video disconnects

## Technical Details

### File: `js/app.js`

In the `mp.onVideoStart` handler, `videoUI.show()` was moved into an `else` branch:

| Condition | Behaviour |
|-----------|-----------|
| `mp.color` is set | `videoBoard.enable()` runs, popup stays hidden |
| `mp.color` is not set | `videoUI.show()` runs as fallback |

In a normal multiplayer game, `mp.color` is always set, so the video board takes priority.

## Integration

| Module | Interaction |
|--------|-------------|
| `video-board.js` | Takes priority over the popup when active |
| `video-ui.js` | Still receives streams (hidden elements), error toasts still work |
| `video-chat.js` | Unchanged — WebRTC logic is unaffected |

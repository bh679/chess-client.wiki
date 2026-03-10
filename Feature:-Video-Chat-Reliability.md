[[Home]] · [[Features]] · Video Chat Reliability

# Feature: Video Chat Reliability

**Status:** Implemented | **Module:** `js/video-board.js`, `js/app.js` | **Category:** Game Modes

## Overview

Fixes two video chat bugs: local video not displaying on Chrome (due to `display:none` preventing frame decoding), and remote video being silently lost on the joiner side (due to a race condition in the async WebRTC setup).

## User-Facing Behaviour

- Local video now displays correctly on Chrome (previously showed blank board squares)
- Remote video now reliably appears for the game joiner (previously sometimes missing)
- If face tracking (MediaPipe) fails to load, the raw camera feed is shown instead of a blank board
- Explicit `play()` calls ensure video playback starts on iOS Safari

## Technical Details

### Bug 1: Chrome `display:none` Video Decoding

The hidden tracking video element used `style.display = 'none'`. Chrome does not decode video frames for hidden elements, causing:
- MediaPipe face detection to receive zero-size framebuffers (256 WebGL errors)
- CroppedStream canvas to produce blank output

**Fix:** Replaced with off-screen positioning (`position:fixed; left:-9999px`) so Chrome still renders frames while keeping the element invisible.

### Bug 2: Remote Stream Race Condition

When the non-initiator (joiner) receives a WebRTC offer during the async `fetchIceServers()` call, the connection can establish and `onRemoteStream` can fire before `videoBoard.enable()` runs. The board isn't active yet, so `updateRemoteStream()` silently discards the stream.

**Fix:** After `videoBoard.enable()`, check if `videoChat._remoteStream` already arrived during the async setup and apply it immediately.

### Additional Fixes

- **Face tracking fallback:** `_startFaceTracking()` is now async with try/catch. If MediaPipe fails, falls back to raw camera stream on the board.
- **Explicit play():** `_setStream()` calls `videoEl.play().catch(() => {})` when setting a stream, defensive measure for iOS Safari autoplay edge cases.

## Related Features

- [[Feature: Video Call Mode]]
- [[Feature: Video Board Squares]]
- [[Feature: Face Tracking Video Centering]]
- [[Feature: WebRTC ICE Fix]]
- [[Feature: Cropped Video Stream]]

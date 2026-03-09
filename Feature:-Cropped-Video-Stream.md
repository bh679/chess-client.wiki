[[Home]] · [[Features]] · Cropped Video Stream

# Feature: Cropped Video Stream

**Status:** Implemented | **Module:** `js/cropped-stream.js`, `js/video-board.js`, `js/video-chat.js` | **Category:** Multiplayer / Video

## Overview

Instead of sending the raw camera stream over WebRTC, this feature transmits a face-tracked 480×480 canvas stream. Face tracking runs only on the local player's feed — the remote peer receives the pre-cropped result and displays it directly. Both players see identical rendering regardless of their board size.

## User-Facing Behaviour

- The opponent's video appears face-centered and consistently framed, identical to what the local player sees
- No change in how the video board mode is activated — it works transparently in the background
- Reduced bandwidth: a fixed 480×480 stream is sent instead of the raw camera resolution (~640×480 or higher)
- CPU savings: face tracking model runs only once (local feed), not twice

## Technical Details

### File: `js/cropped-stream.js`

New class `CroppedStream` — the core of this feature.

| Method | Purpose |
|--------|---------|
| `constructor(videoEl, tracker)` | Takes a source `<video>` element and a `FaceTracker` instance |
| `start()` | Creates offscreen 480×480 `<canvas>`, starts `captureStream(30)`, returns the `MediaStream` |
| `stop()` | Cancels the render loop, stops all stream tracks |
| `getStream()` | Returns the active canvas `MediaStream` |
| `_drawFrame(v)` | Reads the latest `FaceTracker` transform, computes a square crop centered on the face, draws to canvas |

**Crop math:**
- Face centre X/Y: derived from `FaceTracker.translateX/Y` (which include the board offset for facing-each-other positioning)
- Crop side: `Math.min(videoWidth / scale, videoHeight / scale)` — square crop avoids aspect-ratio distortion
- Source region is clamped to video bounds before `drawImage()`

### File: `js/video-board.js`

| Change | Detail |
|--------|--------|
| Hidden `_trackingVideo` | Off-screen `<video>` element (appended to `<body>`, `display:none`) sources the raw camera stream. FaceTracker and CroppedStream read from this, not the display video — prevents feedback loop |
| Local display video | After `CroppedStream.start()`, the local board slot's `srcObject` is set to the canvas stream. Both players now display the same 480×480 output |
| No CSS transforms | Previously CSS `scale(S) translate(TX%)` was applied to the local video each frame. This is removed — the canvas handles all cropping/positioning |
| `updateLocalStream()` | Updates `_trackingVideo.srcObject` on camera toggle so the crop source stays in sync |

### File: `js/video-chat.js`

Added `replaceVideoTrack(newTrack)`:
- Uses `RTCRtpSender.replaceTrack()` — replaces the video track on the peer connection without SDP renegotiation
- Called from `app.js` via `videoBoard.onCroppedStreamReady` callback

### File: `js/app.js`

```javascript
videoBoard.onCroppedStreamReady = (canvasStream) => {
  videoChat.replaceVideoTrack(canvasStream.getVideoTracks()[0]);
};
```

Wires the canvas stream into WebRTC as soon as the local tracker is ready.

## Configuration

No user-facing settings. The crop size (480×480) and capture rate (30fps) are constants in `cropped-stream.js`.

## Integration

| Module | Interaction |
|--------|------------|
| `FaceTracker` | Provides smoothed transform (scale, translateX%, translateY%) used to compute the crop centre |
| `VideoBoard` | Creates `CroppedStream`, manages hidden tracking video, fires `onCroppedStreamReady` |
| `VideoChat` | Receives the canvas stream via `replaceVideoTrack()` and sends it to the remote peer |
| `app.js` | Wires `onCroppedStreamReady → replaceVideoTrack()` |

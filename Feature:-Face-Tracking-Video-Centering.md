[[Home]] · [[Features]] · Face Tracking Video Centering

# Feature: Face Tracking Video Centering

**Status:** Implemented | **Module:** `js/face-tracker.js`, `js/video-board.js` | **Category:** Video

## Overview

Real-time face detection and centering for the board face video mode. Uses MediaPipe Face Detection to automatically detect each player's face and apply CSS transforms that center it vertically and offset it horizontally — white player's face shifts left, black player's face shifts right — creating a "facing each other across the board" effect.

## User-Facing Behaviour

- When video board mode is active, each player's face is automatically detected and centered
- White player's face appears offset to the left side of the board (19%)
- Black player's face appears offset to the right side (19%)
- Both faces are normalized to the same size regardless of camera distance
- Face tracking is smooth with no visible jitter
- When no face is detected (looking away, covering camera), the video smoothly returns to the offset rest position
- The checkerboard mask pattern stays fixed on the board grid — only the video content moves
- MediaPipe loads lazily from CDN only when video board activates (zero impact on normal page load)

## Technical Details

### File: `js/face-tracker.js`

| Class/Method | Purpose |
|---|---|
| `FaceTracker` | Main class — manages face detection for one video element |
| `constructor(videoEl, options)` | Accepts video element and `offsetX` option for horizontal positioning |
| `start()` | Loads MediaPipe lazily from CDN, starts detection loop |
| `stop()` | Stops detection, releases shared detector when no trackers active |
| `getTransform()` | Returns smoothed `{ translateX, translateY, scale }` values |
| `_detect(timestamp)` | Runs MediaPipe `detectForVideo()` at ~10 FPS (throttled) |
| `_updateTarget(detection)` | Computes target transform from face bounding box + offset |
| `_interpolate()` | Exponential moving average smoothing every animation frame |

**Shared detector pattern:** A single `FaceDetector` instance is shared across all `FaceTracker` instances (light and dark feeds) and released when the last tracker stops.

### File: `js/video-board.js`

The DOM structure was refactored to separate CSS masks from video elements:

```
<div class="video-board-light-mask">    ← checkerboard mask (fixed)
  <video class="video-board-light-feed"> ← CSS transforms applied here
</div>
```

This allows the video content to pan and zoom for face centering while the checkerboard pattern remains fixed on the board grid.

### File: `css/style.css`

Mask CSS moved from `.video-board-light-feed`/`.video-board-dark-feed` to new `.video-board-light-mask`/`.video-board-dark-mask` wrapper divs. Added `overflow: hidden` and `transform-origin: center center`.

## Screenshots

![Face tracking with horizontal offset](images/face-tracking-active.png)

Video board with face tracking active — blue (white player) feed offset left on light squares, red (black player) feed offset right on dark squares.

![Face tracking centered (no offset)](images/face-tracking-centered.png)

Video board before horizontal offset was applied — both feeds centered.

## Configuration

| Setting | Default | Description |
|---|---|---|
| `offsetX` (light/white) | -19 | Horizontal offset percentage (negative = left) |
| `offsetX` (dark/black) | 19 | Horizontal offset percentage (positive = right) |
| `TARGET_FACE_FRACTION` | 0.4 | Target face size as fraction of frame |
| `DETECTION_INTERVAL_MS` | 100 | Face detection runs every 100ms (~10 FPS) |
| `SMOOTHING_FACTOR` | 0.08 | EMA factor for position (translate) smoothing |
| `SCALE_SMOOTHING_FACTOR` | 0.04 | EMA factor for scale (zoom) smoothing — more aggressive to prevent bouncy zoom |
| `MIN_SCALE` / `MAX_SCALE` | 1.0 / 3.0 | Zoom range limits |

## Integration

| Module | Interaction |
|---|---|
| `video-board.js` | Creates and manages `FaceTracker` instances for light and dark video feeds |
| `video-chat.js` | Provides the WebRTC `MediaStream` objects that feed into the video board |
| `app.js` | Orchestrates enabling/disabling video board mode |
| MediaPipe CDN | Face detection model loaded lazily from `cdn.jsdelivr.net` |

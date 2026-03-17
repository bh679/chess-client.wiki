[[Home]] · [[Features]] · Remove Video Overlay

# Feature: Remove Video Overlay

**Status:** Implemented | **Module:** `js/video-ui.js`, `js/app.js` | **Category:** Video

## Overview

Removed the floating video chat overlay (`#vc-container`) and camera preview modal (`#vc-preview-modal`). Video is now displayed exclusively through board camera modes (board-face, king-cam, split-cam, split-cam-h). Video call controls (mic toggle, camera toggle, end-call) have been moved to a new "Video Call" section in the settings panel, visible only during active video calls.

## User-Facing Behaviour

- No floating PiP-style video popup appears during video calls
- No camera preview modal shown before joining — video starts automatically after camera acquisition
- During an active video call, a "Video Call" section appears in the settings panel with mic, camera, and end-call buttons
- The Video Call section disappears when the call ends
- Voice volume slider in settings continues to control remote audio

## Technical Details

### File: `js/video-ui.js`

| Method | Purpose |
|--------|---------|
| `showControls()` | Shows the Video Call section in settings |
| `hideControls()` | Hides the section and clears remote audio |
| `setRemoteStream(stream)` | Attaches remote stream to hidden `<audio>` element |
| `setRemoteVolume(pct)` | Sets remote audio volume (0-100), persists to localStorage |
| `updateMicState(enabled)` | Toggles mic button styling |
| `updateVideoState(enabled)` | Toggles camera button styling |
| `showError(msg)` | Displays error toast (4 sec duration) |

### File: `js/app.js`

- Camera acquisition now auto-sends `videoReady` and pre-fetches ICE servers (previously gated by preview modal confirmation)
- `stopAllVideo()` calls `videoUI.hideControls()` instead of the removed `videoUI.hide()`
- `videoUI.showControls()` called when video call starts in `mp.onVideoStart`

### Remote Audio

A hidden `<audio id="vc-remote-audio">` element handles remote voice playback. Board camera mode video elements are all muted (display-only), so this dedicated audio element is necessary for voice chat.

## Configuration

| Setting | Storage | Default |
|---------|---------|---------|
| Voice volume | `localStorage('voiceVolume')` | 100 |

## Integration

- **Settings panel** — Video Call section added between art style picker and footer
- **VideoChat** (`js/video-chat.js`) — unchanged; WebRTC peer connection manager
- **Camera modes** — unchanged; board-face, king-cam, split-cam, split-cam-h all work as before
- **SettingsController** — unchanged; still calls `setRemoteVolume()` via `setVoiceUi()`

## Removed Components

- `#vc-container` — floating overlay with remote/local video feeds and controls
- `#vc-preview-modal` + `#vc-preview-backdrop` — camera preview confirmation dialog
- `VideoUI.show()`, `hide()`, `setLocalStream()`, `showCameraPreview()`, `hideCameraPreview()`
- `videoUI.onPreviewConfirm`, `videoUI.onPreviewCancel` callbacks
- ~140 lines of overlay/preview CSS including mobile overrides

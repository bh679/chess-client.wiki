[[Home]] · [[Features]] · Tile Cam

# Feature: Tile Cam

**Status:** Implemented | **Module:** `js/tile-cam.js` | **Category:** Video / Multiplayer

## Overview

Tile Cam is a camera mode for multiplayer video games where each of the 64 board tiles shows its own complete, self-contained camera feed. Light squares (32) display the white player's full camera feed; dark squares (32) display the black player's. Unlike Board Face (which uses CSS masks to show one large video spread across the checkerboard), each tile here independently frames the complete stream — like 32 small monitors per colour.

## User-Facing Behaviour

- In a multiplayer video game, click the cam mode button until **"Tile - Cam"** appears
- Each white square on the board shows a miniature version of the white player's camera feed
- Each dark square shows a miniature version of the black player's camera feed
- Camera feeds are independently cropped per tile (object-fit: cover)
- Face tracking and turn tints apply just as in other video modes
- Pieces, legal move indicators, and board highlights all render correctly on top of the feeds
- Board flip is supported — square colour alignment is preserved after flip

## Technical Details

### File: `js/tile-cam.js`

| Element | Purpose |
|---------|---------|
| `TileCam` class | Same interface as `VideoBoard` — enable, disable, reset, updateRemoteStream, updateLocalStream, setTintEnabled, updateTurnTint, isActive, onCroppedStreamReady |
| `_buildLayer()` | Creates `.tile-cam-layer` (8×8 CSS grid), 64 `<video>` elements in cells. Light cells: `(row+col)%2===0`; Dark cells: the rest |
| `_lightVideos[]` / `_darkVideos[]` | Arrays of 32 video elements each; all 32 share the same `srcObject` |
| `_setAllStreams(type, stream)` | Assigns the same MediaStream to all videos of the given type |
| Face tracking | Same hidden off-screen tracking video → FaceTracker → CroppedStream pipeline as VideoBoard |

### File: `js/app.js`

TileCam is wired into the same integration points as VideoBoard:
- `stopAllVideo()` — `tileCam.disable()`
- `onMove` / `onOpponentMove` — `tileCam.updateTurnTint()`
- `onGameStart` — `tileCam.setTintEnabled(true)` and reconcile logic
- `onVideoStart` — `tileCam.enable()` when `activeCamMode === 'tile-cam'`
- `onCroppedStreamReady` — sends canvas stream over WebRTC
- `onRematchStart` — `tileCam.reset()` with new player colour

### Files: `js/board.js`, `js/new-game-menu.js`, `css/style.css`

- **board.js** — Preserves `.tile-cam-layer` during board re-renders (same pattern as `.video-board-layer`)
- **new-game-menu.js** — `'tile-cam'` added to the MODES cycle after `'board-face'`; label `'Tile - Cam'`
- **style.css** — `.tile-cam-layer` uses `display: grid; grid-template-columns: repeat(8, 1fr)` to create the 8×8 grid; `.tile-cam-video` uses `object-fit: cover` to fill each cell; tint overlays use checkerboard CSS masks clipped to matching square colour

## Screenshots

![Tile Cam mode showing per-tile camera feeds on chess board](images/tile-cam-demo.png)

Visual layout demo: each tile shows an independent camera cell. Light squares (labeled "👤W") display white player's feed; dark squares (labeled "👤B") display black player's feed. Pieces render correctly on top.

## Configuration

| Setting | Value |
|---------|-------|
| Mode ID | `tile-cam` |
| Menu label | `Tile - Cam` |
| Position in cycle | After `board-face` (2nd of 6) |
| Default | No — default remains `board-face` |

## Integration

- **FaceTracker** (`js/face-tracker.js`) — face tracking on local stream only
- **CroppedStream** (`js/cropped-stream.js`) — 480×480 canvas stream sent over WebRTC
- **VideoChat** (`js/video-chat.js`) — canvas stream replaces raw track via `replaceVideoTrack()`
- **Board** (`js/board.js`) — layer preserved during grid rebuilds
- **UIController** (`js/ui-controller.js`) — passed in for cam mode sync

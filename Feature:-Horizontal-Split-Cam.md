[[Home]] · [[Features]] · Horizontal Split Cam

# Feature: Horizontal Split Cam

**Status:** Implemented | **Module:** `js/split-cam-h.js`, `js/app.js`, `css/style.css` | **Category:** Video / Camera

## Overview

Adds a "Top / Bottom" camera mode to the cam mode cycle. The top half of the board shows the black player's live video feed; the bottom half shows the white player's. This complements the existing "Side / Side" mode (formerly "Split Cam"), which splits the board left/right. The rename of "Split Cam" → "Side / Side" was also part of this change.

## User-Facing Behaviour

- Cam mode cycle: **Board Face → King Cam → Side / Side → Top / Bottom → No-Cam**
- "Side / Side" — left half = white player, right half = black player (unchanged behaviour, renamed)
- "Top / Bottom" — top half = black player, bottom half = white player
- Board square tints (light/dark semi-transparent overlays) are applied in both split modes
- Turn tinting highlights whose turn it is in both modes
- Mode is synced between both lobby players in real time

## Technical Details

### File: `js/split-cam-h.js`

New `SplitCamH` class mirroring `SplitCam` with vertical (top/bottom) orientation.

| Method | Purpose |
|--------|---------|
| `enable(local, remote, color)` | Attach top/bottom video feeds to the board overlay |
| `disable()` | Remove overlay and detach feeds |
| `updateLocalStream(stream, color)` | Route local camera to the correct half |
| `updateRemoteStream(stream, color)` | Route remote camera to the correct half |
| `setTintEnabled(bool)` | Toggle semi-transparent board square overlay |
| `updateTurnTint(color, activeColor)` | Highlight active player's half |
| `isActive()` | Returns true when this mode is active |

- `_topVideo` = black player's feed; `_bottomVideo` = white player's feed
- Board element gets class `split-cam-h-active` when enabled

### File: `css/style.css`

Added `.split-cam-h-layer`, `.split-cam-h-top-mask`, `.split-cam-h-bottom-mask`, `.split-cam-h-top-feed`, `.split-cam-h-bottom-feed` for the horizontal split layout. Board square semi-transparency applied via `.board.split-cam-h-active .square.light/dark`.

### File: `js/app.js`

`splitCamH` instantiated and wired alongside `splitCam` at all ~20 integration points: `applyCamMode`, `onVideoStart`, `onLocalStream`, `onRemoteStream`, `onReconnected`, `video_end`/`video_stop` handlers, and game rejoin reconciliation.

### File: `js/multiplayer-ui.js` + `js/new-game-menu.js`

`'split-cam-h': 'Top / Bottom'` and `'split-cam': 'Side / Side'` added/updated in all CAM_MODES/LABELS objects (4 locations in multiplayer-ui.js, 1 in new-game-menu.js).

### Server: `chess-api/rooms.js`

`'split-cam-h'` added to both cam mode whitelists: `createRoom` (line 82) and `proposeSetting` (line 205).

## Configuration

| Setting | Values | Default |
|---------|--------|---------|
| `camMode` | `board-face`, `king-cam`, `split-cam`, `split-cam-h`, `none` | `board-face` |

Stored per room on the server; synced to both players during lobby.

## Integration

- **`SplitCam`** (`js/split-cam.js`) — parallel class for Side / Side mode; `SplitCamH` follows the same API
- **`VideoChat`** (`js/video-chat.js`) — provides `_localStream` and `_remoteStream`; raw video track restored via `replaceVideoTrack` when entering split modes
- **`multiplayer-ui.js`** — cam button cycle and `syncCamMode` keep the lobby button in sync
- **`chess-api/rooms.js`** — server-side validation and broadcast of `camMode` setting changes

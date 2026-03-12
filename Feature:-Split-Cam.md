[[Home]] · [[Features]] · Split Cam

# Feature: Split Cam

**Status:** Implemented | **Module:** `js/split-cam.js` | **Category:** Multiplayer / Video

## Overview

Split Cam is a camera mode for multiplayer games where the chess board is divided into two vertical halves: white player's live camera feed on the left, black player's live camera feed on the right. The board's checker pattern (both light and dark squares at 0.55 opacity) overlays both camera feeds, keeping the board readable while showing the video beneath.

## User-Facing Behaviour

- In the new game modal or lobby panel, cycle through cam modes to reach **Split Cam** (Board - Face → King - Cam → Split Cam → No-Cam → …)
- When a game with Split Cam starts, each player's camera appears as a full-bleed background behind their half of the board
- Board pieces, squares, and overlays (last move, legal move dots, arrows) render above the video layer at full opacity
- During the pre-game lobby, the video is visible but the color tints are suppressed
- When the game starts, color tints fade back in to show whose turn it is
- Changing the cam mode in the lobby syncs instantly to both players; both are marked not-ready

## Technical Details

### File: `js/split-cam.js`

| Class / Method | Purpose |
|---|---|
| `SplitCam(boardEl)` | Constructor — takes the `.board` element |
| `enable(localStream, remoteStream, playerColor)` | Builds the DOM layer; assigns local stream to player's half, remote to opponent's |
| `disable()` | Removes the layer and `split-cam-active` class |
| `updateRemoteStream(stream, localColor)` | Called when WebRTC remote stream arrives after `enable()` |
| `updateLocalStream(stream, playerColor)` | Called when local camera changes |
| `setTintEnabled(bool)` | Suppresses tints during lobby; restores them when game starts |
| `updateTurnTint(turn, playerColor)` | Adjusts left/right tint opacity based on whose turn it is |
| `isActive()` | Returns `true` when the layer is in the DOM |

### CSS (`css/style.css`)

- `.split-cam-layer` — absolute-positioned layer inside `.board`, inserted before all squares
- `.split-cam-left-mask` / `.split-cam-right-mask` — `overflow:hidden` clips each feed to exactly 50% width
- `.split-cam-left-feed` / `.split-cam-right-feed` — `object-fit:cover` video fills the half
- `.split-cam-left-tint` / `.split-cam-right-tint` — hidden (`display: none`); checker pattern provides the color overlay
- `.board.split-cam-active .square.light` — `rgba(240, 217, 181, 0.55)` — board-light color at 55% opacity over camera
- `.board.split-cam-active .square.dark` — `rgba(181, 136, 99, 0.55)` — board-dark color at 55% opacity over camera
- `.board.split-cam-active .square` — `z-index:1` so pieces sit above the video layer
- `.board.lobby-active .split-cam-left-tint, .board.lobby-active .split-cam-right-tint` — no-op (tint divs hidden)

### Integration (`js/app.js`)

- `splitCam` is instantiated alongside `videoBoard` and `kingCam`
- `applyCamMode('split-cam')` — disables videoBoard/kingCam, calls `board.render()` to clear king-cam pieces, enables splitCam
- `onGameStart` reconciliation block — if `video_start` fired before cam mode was changed in lobby, detects the mismatch and switches to the correct mode
- `onVideoStart` — if `activeCamMode === 'split-cam'`, calls `splitCam.enable()`
- `onLocalStream` — if `splitCam.isActive()`, calls `updateLocalStream()`; if `kingCam.isActive()`, calls `kingCam.updateLocalStream()`
- `onRemoteStream` — if `splitCam.isActive()`, routes remote stream to `updateRemoteStream()`
- `onEndCall` / `onVideoEnded` — calls `splitCam.disable()`
- `updateTurnTint` sites — all call `splitCam.updateTurnTint()` alongside videoBoard

### Server (`chess-api`)

`split-cam` is included in:
- `createRoom` effectiveCamMode whitelist (`rooms.js`)
- `handleSettingChange` validCamModes list (`rooms.js`)
- `effectiveCamMode` whitelist in `matchmaking.js`

## Configuration

No user-configurable settings. The mode is selected via the cam mode cycle button (lobby or new game modal).

## Integration

| Module | Interaction |
|---|---|
| `js/app.js` | Orchestrates stream routing, game lifecycle hooks, and `applyCamMode` |
| `js/video-chat.js` | Provides `_localStream` and `_remoteStream` |
| `js/multiplayer-ui.js` | Lobby cam button cycles to Split Cam; `syncCamMode()` updates button when remote player changes it |
| `chess-api/rooms.js` | Validates and persists `camMode: 'split-cam'` |
| `css/style.css` | Provides all visual layout for the split board layer |

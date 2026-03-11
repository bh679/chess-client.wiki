[[Home]] · [[Features]] · King Cam Mode

# Feature: King Cam Mode

**Status:** Implemented | **Module:** `js/king-cam.js`, `js/app.js`, `js/board.js` | **Category:** Game Modes

## Overview

King Cam mode is a multiplayer camera option where each player's live webcam feed appears inside their king piece on the board, surrounded by a crown portrait frame SVG. A single cycling button in the room creation UI controls the camera mode for both players.

## User-Facing Behaviour

- A cycling button ("Board Face" by default) appears on the same row as Chess960 in the Online and Play with Friend setup screens
- Clicking cycles through: **Board Face** → **King Cam** → **No Cam** → **Board Face**
- Board Face and King Cam are highlighted (active); No Cam is dimmed
- In King Cam mode: each player's king piece displays their live webcam face inside a crown portrait frame
- The face appears in a circular window cut into the crown SVG (`fill-rule="evenodd"` donut technique)
- If a player has no camera stream, their king renders as the static crown frame SVG
- No native browser play/pause button appears on the video element
- The cycling button is hidden in solo (vs bot) games

## Technical Details

### File: `js/king-cam.js`

New class managing per-color camera streams and king DOM element creation.

| Method | Purpose |
|---|---|
| `enable(localStream, playerColor, remoteStream)` | Activates king cam, assigns streams per color |
| `disable()` | Clears streams and deactivates |
| `isActive()` | Returns boolean |
| `updateRemoteStream(stream, color)` | Updates opponent's stream after WebRTC connects |
| `createKingElement(color)` | Returns `<div>` with `<video>` + `<img>` overlay, or plain `<img>` if no stream |

Exposed as `window.kingCam` for access from `board.js` without circular imports.

### File: `js/board.js`

`render()` checks `window.kingCam?.isActive()` and calls `createKingElement(piece.color)` for king pieces when active.

### File: `js/app.js`

- `activeCamMode` module-level variable set from `game_start` payload (`camMode` field, falls back to `videoEnabled` boolean for backward compat)
- Branches on `activeCamMode` after video call starts: `'board-face'` → VideoBoard, `'king-cam'` → KingCam
- `onRemoteStream`: feeds remote stream to KingCam and re-renders board
- `onEndCall` / `onVideoEnded`: disables KingCam and re-renders board

### File: `img/pieces-kingcam/wK.svg` + `bK.svg`

Crown portrait frame SVGs (45×45 viewBox). Key geometry:
- Outer crown path: 5 points at y=8–20, body widens to x=6–39
- Inner transparent hole: `fill-rule="evenodd"` with arc at r=12, center (22.5, 27)
- White: fill `#f5e6c8` (ivory), stroke `#c9a84c` (gold)
- Black: fill `#3a3530` (charcoal), stroke `#b8945a` (bronze)

### File: `css/style.css`

```css
.king-cam-piece   /* position: relative; width/height: 90% */
.king-cam-video   /* 53.3% × 53.3% at left: 23.3%, top: 33.3% — maps to r=12 circle */
.king-cam-frame   /* absolute inset 0, z-index 2, pointer-events none */
.king-cam-video::-webkit-media-controls  /* display: none — suppresses play button */
```

### chess-api changes

- `ws.js`: extracts `camMode` from WS payload (`videoEnabled` fallback for old clients)
- `rooms.js`: stores `camMode` on room; broadcasts in `game_start` and reconnect payloads
- `matchmaking.js`: accepts `camMode`; joiner's preference wins when both want video

## Configuration

| Setting | Default | Options |
|---|---|---|
| `camMode` | `'board-face'` | `'board-face'`, `'king-cam'`, `'none'` |

`videoEnabled` (boolean) is still broadcast for backward compatibility with older clients that don't read `camMode`.

## Integration

- **VideoChat** — KingCam reuses the MediaStream from `videoChat.requestCamera()` (does not call getUserMedia itself)
- **VideoBoard** — mutually exclusive; `activeCamMode` branches between the two modes
- **Board render** — `board.js` render() delegates king element creation to KingCam when active
- **Multiplayer WS** — `camMode` sent in `create_room` / `quick_match`; received in `game_start`

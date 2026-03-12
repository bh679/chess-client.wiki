[[Home]] · [[Features]] · Lobby Redesign

# Feature: Lobby Redesign

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `js/app.js`, `js/board.js`, `js/video-board.js`, `css/style.css` | **Category:** Multiplayer UI

## Overview

Replaces the blocking modal lobby popup with an inline panel displayed below the chess board. The board remains visible during the pre-game lobby, showing the starting position with pieces faded to 30% opacity. Camera feeds appear on board squares immediately once both players are ready for video. The room code is displayed in the header bar so players can share it without closing a modal.

## User-Facing Behaviour

- Inline lobby panel appears below the board when joining a Friends room (not a popup modal)
- Room code shown in the header bar during the lobby phase
- Starting position rendered with pieces faded to 30% opacity; board is non-interactable
- Ready button with dynamic labels: "You are ready" / "Opponent is ready" as each player presses ready
- Time control, variant, and color settings shown inline below the board
- For video-enabled rooms: camera feeds appear on board squares during the lobby preview (no color tints until game starts)
- When both players press ready, the board un-fades, tints activate for turn indication, and the game begins

## Technical Details

### Inline Lobby Panel

`MultiplayerUI` was refactored to use `#lobby-panel` (an inline element in `index.html`) instead of a modal. The panel is shown/hidden via `showLobby()` / `hideLobbyPanel()`. Ready state updates set `lobby-ready-name` text dynamically.

### Board Rendering During Lobby

`multiplayerActive = true` is set early to prevent `startNewGame()` from running. However this also blocked `game.newGame()` + `board.render()`. Both are now called directly inside `onLobbyJoined` to render the starting position for the lobby preview.

### CSS: Piece Fade and Interaction Lock

`.board.lobby-active` class suppresses piece interaction and fades pieces:

```css
.board.lobby-active .piece {
  opacity: 0.3;
}
.board.lobby-active .square {
  pointer-events: none;
}
```

Tints are also suppressed during lobby via `!important`:

```css
.board.lobby-active .video-board-light-tint,
.board.lobby-active .video-board-dark-tint {
  opacity: 0 !important;
}
```

### Video During Lobby

`activeCamMode` is now set in `onLobbyJoined` (previously only in `onGameStart`). `mp.sendVideoReady()` is called after the camera is acquired. The server fires `video_start` when both players are ready, which triggers `onVideoStart` → single `videoBoard.enable()` call. The tints are suppressed by CSS until `onGameStart` removes `lobby-active` and calls `videoBoard.setTintEnabled(true)`.

### Video Layer Preservation on Board Flip

`board._buildGrid()` clears `container.innerHTML` which destroyed the video layer when the board flipped for the black player at game start. The fix saves `.video-board-layer` before clearing and re-inserts it as the first child afterward — the same pattern already used for the arrow overlay SVG.

## Files Changed

| File | Change |
|------|--------|
| `index.html` | Added `#lobby-panel` and `#header-room-code` elements |
| `css/style.css` | Inline lobby panel styles; piece fade; flex order; tint suppression |
| `js/multiplayer-ui.js` | Refactored to use inline panel; dynamic ready labels |
| `js/app.js` | `onLobbyJoined`: board render, camera/video signaling; `onGameStart`: tint re-enable |
| `js/board.js` | `_buildGrid()`: save + re-insert `.video-board-layer` before innerHTML clear |
| `js/video-board.js` | Added `setTintEnabled()` method |

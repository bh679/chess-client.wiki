[[Home]] · [[Features]] · Video Board Squares

# Feature: Video Board Squares

**Status:** Implemented | **Module:** `js/video-board.js` | **Category:** Game Modes

## Overview

During multiplayer video call games, camera feeds are displayed as a mosaic across the chess board. White player's camera appears across all light squares, black player's camera across all dark squares. Each square shows a portion of one large continuous feed, creating a visually striking effect.

## User-Facing Behaviour

- When a video call starts in a multiplayer game, the board squares become windows into the players' camera feeds
- White player's camera fills all 32 light squares as a single clipped image
- Black player's camera fills all 32 dark squares as a single clipped image
- Chess pieces remain clearly visible on top of the video
- Click, drag, and all board interactions work normally
- Selection highlights, legal move dots, and check indicators show as semi-transparent overlays on the video
- When the video call ends, the board returns to normal colours

## Technical Details

### File: `js/video-board.js`

| Class | Method | Purpose |
|-------|--------|---------|
| `VideoBoard` | `constructor(boardEl)` | Caches board element reference |
| | `enable(localStream, remoteStream, playerColor)` | Builds the video layer, assigns streams by colour |
| | `updateRemoteStream(stream, playerColor)` | Updates remote feed (arrives after connection) |
| | `updateLocalStream(stream, playerColor)` | Updates local feed (e.g., camera toggle) |
| | `disable()` | Removes video layer, restores normal board |
| | `isActive()` | Returns current activation state |

### CSS Technique

Two `<video>` elements are positioned absolutely inside the `.board` container, each covering the full board area. CSS `repeating-conic-gradient` masks clip each video into a checkerboard pattern:

- **Light squares mask:** `repeating-conic-gradient(#000 0% 25%, transparent 0% 50%) 0 0 / 25% 25%`
- **Dark squares mask:** inverted version of the above

When active, the `.video-board-active` class makes square backgrounds transparent so the masked video shows through.

### Stacking Order

1. Board background (bottom)
2. `.video-board-layer` — two masked `<video>` elements (z-index: 0)
3. `.square` elements — transparent backgrounds (z-index: 1)
4. Piece images — inside squares
5. `.arrow-overlay` — SVG arrows (z-index: 50, top)

## Screenshots

![Video board active with test colours](images/video-board-squares-active.png)

Video board active: green represents white player's camera on light squares, blue represents black player's camera on dark squares. All 32 pieces visible on top.

![Interaction test](images/video-board-squares-interaction.png)

Pawn on e2 selected with semi-transparent highlight. Legal move dots visible on e3 and e4 over the video feed.

## Configuration

No user-facing configuration. Video board mode activates automatically when a video call is active during a multiplayer game.

## Integration

| Module | Interaction |
|--------|-------------|
| `video-chat.js` | Provides `onLocalStream` and `onRemoteStream` callbacks that feed into VideoBoard |
| `video-ui.js` | Floating PiP overlay continues to work alongside board video |
| `board.js` | No changes — VideoBoard operates on the same DOM container |
| `app.js` | Wires VideoBoard to video chat lifecycle events |

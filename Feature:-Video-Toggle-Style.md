[[Home]] · [[Features]] · Video Toggle Style

# Feature: Video Toggle Style

**Status:** Implemented | **Module:** `new-game-menu.js`, `app.js`, `multiplayer.js` | **Category:** UI, Multiplayer

## Overview

Replaces the video checkbox in the new game menu with styled toggle buttons for Chess960 and Board-Face (video call). Also implements full Chess960 support for online and friend multiplayer games, passing the chess960 flag through the entire client-server chain so both players see the same randomized starting position.

## User-Facing Behaviour

- **Toggle buttons** appear in both Online and Friend game modes, side-by-side below Time Control
- **Chess960** button: blue border + lighter blue fill when active, greyed out when inactive. Active by default (synced from settings).
- **Board-Face** button: same blue styling when active, greyed out when inactive. Enables video calling.
- Clicking a button toggles its active state
- In multiplayer Chess960 games, both players see the **same randomized back-rank** piece arrangement
- Without Chess960, games start with the standard position

## Technical Details

### File: `new-game-menu.js`

| Element | Purpose |
|---------|---------|
| `#ng-online-960-btn` / `#ng-friend-960-btn` | Chess960 toggle buttons |
| `#ng-online-video-btn` / `#ng-friend-video-btn` | Board-Face toggle buttons |
| `_onOnline(tc, name, videoEnabled, chess960)` | Callback with chess960 param |
| `_onFriend(action, tc, name, code, videoEnabled, chess960)` | Callback with chess960 param |

### File: `multiplayer.js`

`quickMatch()` and `createRoom()` send `chess960` in the WebSocket payload.

### File: `app.js`

`startMultiplayerGame()` uses the server-provided FEN directly (does not regenerate on client) to ensure both players see the same board.

### File: `css/style.css`

`.ng-toggle-row` — flex container for buttons. `.ng-toggle-btn` and `.ng-video-btn` — shared blue active styling with `rgba(100, 181, 246, 0.25)` fill and `var(--info)` border.

## Screenshots

![Online mode with toggle buttons](images/video-toggle-style-online.png)

Online mode showing Chess960 (active, blue) and Board-Face (inactive, greyed) toggle buttons.

![Friend mode with toggle buttons](images/video-toggle-style-friend.png)

Friend mode with the same toggle button layout.

## Configuration

| Setting | Default | Location |
|---------|---------|----------|
| Chess960 | On (synced from settings checkbox) | `#setting-960` checkbox |

## Integration

- **chess-api** — receives `chess960` via WebSocket, generates 960 FEN server-side, sends to both players
- **game.js** — client-side `newGame()` uses server FEN for multiplayer, generates 960 FEN locally for bot games
- **Settings panel** — Chess960 checkbox syncs with the new game menu toggle button state

[[Home]] · [[Features]] · Public Lobby List

# Feature: Public Lobby List

**Status:** Implemented | **Module:** `js/ui-controller.js`, `js/new-game-menu.js` | **Category:** Multiplayer

## Overview

Surfaces available public multiplayer lobbies directly below the chess board whenever the player is not already in a multiplayer game. Players can browse open games and join with one click, without navigating through the New Game wizard.

## User-Facing Behaviour

- An "Open Games" panel appears below the board when one or more players have created a public lobby and are waiting for an opponent
- Each row shows the host's name, time control, variant, and camera mode (e.g. `Alice — 5+0 · King·Cam`); camera mode is omitted when the default (Board-Face) is selected
- The panel auto-polls every 5 seconds — no manual refresh needed; name changes from the host appear within 5 seconds
- The panel is completely hidden when there are no available public lobbies
- The panel hides automatically when the local player is in a multiplayer game or pre-game lobby
- Clicking **Join** enters the pre-game lobby immediately; polling stops

## Technical Details

### File: `js/app.js`

| Symbol | Purpose |
|--------|---------|
| `publicLobbiesPanel` | DOM ref to `#public-lobbies-panel` |
| `publicLobbiesList` | DOM ref to `#public-lobbies-list` |
| `startPublicLobbyPolling()` | Connects WS if needed, fires immediate fetch, starts 5s interval |
| `stopPublicLobbyPolling()` | Clears interval, hides panel |
| `fetchPublicLobbies()` | Calls `mp.requestPublicRooms()` via WebSocket |
| `renderPublicLobbies(rooms)` | Renders lobby rows; hides panel when empty or in-game |
| `mp.onPublicRoomsList` | Extended to call `renderPublicLobbies` in addition to the wizard handler |

Polling starts at page load and restarts after game end or connection loss. It stops when a multiplayer game or pre-game lobby becomes active.

### File: `css/style.css`

`#public-lobbies-panel` has `order: 5` so it renders after the board and player bars in the flexbox layout, matching `#lobby-panel`. The `.hidden` utility class (`display: none`) suppresses it when empty.

### File: `index.html`

Added `#public-lobbies-panel` with a header (`OPEN GAMES`) and a `#public-lobbies-list` container, positioned after `#lobby-panel`.

## Screenshots

![Open Games panel showing one public lobby below the chess board](images/public-lobby-list-panel.png)

"Open Games" panel below the board showing an available lobby ("Opponent — 5+0") with a Join button.

![Pre-game lobby after clicking Join](images/public-lobby-list-lobby.png)

After clicking Join, the player enters the pre-game lobby with Ready buttons; the Open Games panel is hidden.

## Configuration

No user-configurable settings. Poll interval is hardcoded to 5 seconds.

## Integration

- Uses `mp.requestPublicRooms()` (`multiplayer.js`) to send `list_public_rooms` over WebSocket
- Uses `mp.onPublicRoomsList` callback for the server's `public_rooms_list` response
- Reads `multiplayerActive` flag and `#lobby-panel` visibility to determine when to suppress the panel
- Calls `mp.joinRoom(roomId, null)` when Join is clicked

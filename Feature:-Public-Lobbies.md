[[Home]] · [[Features]] · Public Lobbies

# Feature: Public Lobbies

**Status:** Implemented | **Module:** `multiplayer-ui.js`, `new-game-menu.js` | **Category:** Game Modes

## Overview

Hosts can make their waiting lobby publicly discoverable by toggling a globe button. Other players browsing the Play with Friend menu see a list of public rooms and can join with one click, without needing a room code.

## User-Facing Behaviour

- A small globe icon button appears next to the Copy Link button in the waiting lobby
- Clicking the globe turns it blue, indicating the lobby is now public
- Clicking again toggles it back to private
- When opening Play with Friend, public rooms appear below the room code input under an "or join a public game" divider
- Each public room shows the host name and time control (e.g. "Opponent — 5+0")
- Clicking a public room joins the lobby directly (same as entering the code manually)
- A host's own rooms are excluded from the public list

## Technical Details

### File: `js/multiplayer-ui.js`

Caches the `lobby-public-toggle` button. Click handler toggles `_isPublic` state and sends `set_public` via WebSocket. Server confirmation (`public_set`) updates the button's visual state (active class + title text). State resets to private when a new room is created.

### File: `js/new-game-menu.js`

When the friend step opens, requests the public rooms list via `requestPublicRooms()`. The `setPublicRooms(rooms)` method renders each room as a styled button showing host name and time control. Clicking a room triggers `_onFriend('join', roomCode)`.

### File: `js/multiplayer.js`

Two new methods: `setPublic(isPublic)` sends `set_public` message; `requestPublicRooms()` sends `list_public_rooms`. Two new callbacks: `onPublicSet` and `onPublicRoomsList`.

### File: `js/app.js`

Wires the public rooms flow: when the friend step opens, connects to WebSocket if needed and requests rooms. When rooms arrive, passes them to `newGameMenu.setPublicRooms()`.

## Screenshots

![Waiting lobby with globe button](images/public-lobbies-waiting.png)

Globe icon button appears next to the Copy Link button in the waiting lobby.

![Public toggle activated](images/public-lobbies-toggled.png)

Globe button turns blue when activated, indicating the lobby is public.

![Public rooms in friend menu](images/public-lobbies-discovery.png)

Public rooms appear in the Play with Friend menu under "or join a public game".

![Joined public room](images/public-lobbies-joined.png)

Successfully joined a public lobby — both players see the pre-game settings.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Public visibility | Off (private) | Server-side room state (`isPublic` field) |

## Integration

- **multiplayer.js** — WebSocket transport for `set_public` and `list_public_rooms` messages
- **rooms.js** (server) — `setPublicRoom()` and `listPublicRooms()` manage room visibility
- **ws.js** (server) — routes the two new message types
- **new-game-menu.js** — renders the public room list in the friend step
- **style.css** — `.lobby-public-btn` and `.ng-public-room` styles

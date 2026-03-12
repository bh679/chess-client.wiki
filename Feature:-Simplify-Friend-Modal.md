[[Home]] · [[Features]] · Simplify Friend Modal

# Feature: Simplify Friend Modal

**Status:** Implemented | **Module:** `js/new-game-menu.js`, `js/multiplayer-ui.js`, `index.html` | **Category:** Multiplayer / UI

## Overview

The "Play with Friend" step in the New Game wizard was stripped down to just two actions: Create Room and Join Room. All pre-game settings (name, time control, Chess960, camera mode) were moved to the lobby where both players are present. A camera mode toggle (Board Face / King Cam / No Cam) was added to the inline lobby panel.

## User-Facing Behaviour

- **Play with Friend modal** shows only a green "Create Room" button and a "ROOM CODE / Join" row — no other fields
- **Lobby panel** gains a **Cam** setting alongside TC, Variant, and Colors — cycles Board Face → King Cam → No Cam on click
- Cam mode resets to Board Face on each new lobby session
- The chosen cam mode applies when the game starts

## Technical Details

### File: `index.html`

- `#ng-step-friend`: removed name input, TC select, Chess960 toggle, cam toggle — only `#ng-create-room` and `#ng-join-row` remain
- `#lobby-panel`: new `#lobby-cam-btn` element added to the settings row

### File: `js/new-game-menu.js`

- Removed: `friendNameInput`, `friendTcSelect`, `friendCamBtn`, `friend960Btn` element refs
- Removed: `hasPendingFriendCustomTime()`, `resumeFriendWithCustomTc()`, `resetFriendCustomTime()` methods
- `onFriend` callback simplified to `(action, code?) => void`

### File: `js/multiplayer-ui.js`

| Addition | Purpose |
|----------|---------|
| `inlineCamBtn` | Element ref for `#lobby-cam-btn` |
| `onCamChange(cb)` | Register callback for cam mode changes |
| `getCamMode()` | Read current cam mode from lobby button |
| Cam cycle binding | Board Face → King Cam → No Cam → Board Face |
| `showLobby` reset | Resets cam button to Board Face on each new lobby |

### File: `js/app.js`

- `onFriend` callback now `async (action, code)` — `createRoom` called with defaults (`5+0`, `null`, `board-face`, `false`); lobby handles negotiation
- `mpUI.onCamChange((mode) => { activeCamMode = mode; })` wires lobby cam button to `activeCamMode`
- Removed `hasPendingFriendCustomTime` call sites from custom time OK/cancel handlers

## Screenshots

![Play with Friend modal simplified](images/simplify-friend-modal-modal.png)

Simplified modal: only Create Room and join row.

![Lobby with Cam button](images/simplify-friend-modal-lobby.png)

Lobby panel with new Cam setting (Board Face) alongside TC, Variant, and Colors.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Cam mode | Board Face | In-memory (resets each lobby) |

## Integration

- `MultiplayerClient.createRoom()` — called with default `camMode='board-face'`, so `videoEnabled=true` and camera is pre-warmed at lobby join
- `activeCamMode` in `app.js` — updated via `mpUI.onCamChange` callback; read at game start to determine camera behaviour

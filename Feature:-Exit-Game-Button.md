[[Home]] · [[Features]] · Exit Game Button

# Feature: Exit Game Button

**Status:** Implemented | **Module:** `js/app.js`, `css/style.css`, `index.html` | **Category:** Multiplayer & Social

## Overview

When the user is in an online game, lobby, or waiting room, the "New Game" button is replaced by a red "Exit Game" button. Clicking it shows a confirmation dialog and then exits cleanly to a fresh local game — the same outcome as the "Exit Current Game" option inside the New Game menu.

## User-Facing Behaviour

- In normal (non-multiplayer) state, the **"New Game"** button (blue) appears in the header as usual
- As soon as the user enters a waiting room, lobby, or active online game, the button swaps to **"Exit Game"** (red/danger style) in the same position
- Clicking "Exit Game" shows a confirmation: *"Exit the current online game?"*
- Cancelling the dialog does nothing — the game continues
- Confirming exits the session: disconnects from the server, stops timers, hides multiplayer UI, and starts a fresh local game
- When the game ends normally (opponent wins, draw, connection lost), the button automatically reverts to "New Game"

## Technical Details

### File: `js/app.js`

| Addition | Purpose |
|----------|---------|
| `const exitGameBtn` | DOM reference to the new button |
| `setMultiplayerMode(active)` | Toggles `.hidden` on both buttons; called at every `multiplayerActive` assignment |
| `exitGameBtn.addEventListener('click', ...)` | Shows confirmation then calls `hardReset()` |
| Simplified `newGameBtn` handler | Multiplayer branch removed — now handles local games only |

`setMultiplayerMode(true/false)` is called at all 12 `multiplayerActive` assignment sites: `onRoomCreated`, `onLobbyJoined`, `checkRoomCodeInUrl`, `onFriend` join action, page init with `?room=` URL, `onGameEnd`, post-game `onNewGame`, reconnect failure, `onConnectionLost`, `onError`, and URL join failure.

`hardReset()` (added in PR #177) handles all cleanup: resign/cancel pending room, disconnect, stop video, stop timers, hide multiplayer UI, then call `startNewGame()`.

### File: `css/style.css`

- `#exit-game` — red/danger styling mirroring `#new-game`'s shape and dimensions
- `#new-game.hidden` and `#exit-game.hidden` — `display: none` rules (no global `.hidden` rule exists)

### File: `index.html`

- `<button id="exit-game" class="hidden">Exit Game</button>` added immediately after `#new-game`

## Screenshots

![Default state — New Game button visible](images/exit-game-button-default.png)

Normal state: "New Game" (blue) in the header.

![Multiplayer active — Exit Game button visible](images/exit-game-button-active.png)

Online game active: "Exit Game" (red) replaces "New Game" in the same position.

## Configuration

No settings or storage. The button state is driven entirely by `gameCtrl.multiplayerActive`.

## Integration

- **`hardReset()`** (`js/app.js`) — called on confirm; handles all disconnect and cleanup logic
- **`mp` (multiplayer)** — `resign()` / `cancelPendingRoom()` / `disconnect()` called inside `hardReset()`
- **`mpUI`** — `hideGameControls()`, `hideLobbyPanel()`, `close()` called inside `resetState()`
- **`uiCtrl.showConfirmation()`** — provides the confirmation dialog UI

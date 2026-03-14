[[Home]] · [[Features]] · Resign on New Game

# Feature: Resign on New Game

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Multiplayer

## Overview

Clicking **New Game** during an active multiplayer game now prompts the player to resign rather than silently doing nothing. This gives players a clear, intentional way to leave a game and start fresh.

## User-Facing Behaviour

- Clicking **New Game** while in an active multiplayer game (or waiting room) opens a "Resign Game?" confirmation dialog
- The dialog reads: *"Resign the current game and start a new one?"* with OK and Cancel buttons
- **Cancel** — closes the dialog, game continues normally
- **OK** — resigns the current game, disconnects from the server, and opens the New Game menu
- If no moves have been made (waiting room / lobby), the room is cancelled rather than resigned
- The New Game menu opens normally — the player can start a local game, vs bot, or a new online game

## Technical Details

### File: `js/app.js`

| Change | Details |
|--------|---------|
| `newGameBtn` click handler | Replaced `if (multiplayerActive) return;` with a confirmation dialog flow |
| `stopPublicLobbyPolling()` | Called before disconnect to prevent the poll timer from auto-reconnecting the WebSocket (which caused the server to re-sync the old room state) |
| `mp.resign()` / `mp.cancelPendingRoom()` | Sends resign if moves have been made; cancels the room if still in the waiting room |
| `mp.disconnect()` | Closes the WebSocket after the resign/cancel message is sent |
| `startNewGame()` | Added `startPublicLobbyPolling()` at the end to resume lobby polling after a new game begins |

## Screenshots

![Resign Game confirmation dialog](images/resign-on-new-game-dialog.png)

The "Resign Game?" dialog appears over the board when clicking New Game during a multiplayer game.

## Integration

- **`multiplayer.js`** — uses `mp.resign()` for active games and `mp.cancelPendingRoom()` for waiting rooms
- **`multiplayer-ui.js`** — `mpUI.hideGameControls()` hides the in-game multiplayer controls (resign, draw offer) during the transition
- **`timer.js`** — `timer.stop()` stops the clock immediately on confirm
- **`new-game-menu.js`** — `newGameMenu.open()` opens the new game wizard after the resignation

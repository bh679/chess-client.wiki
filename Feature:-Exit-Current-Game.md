[[Home]] · [[Features]] · Exit Current Game

# Feature: Exit Current Game

**Status:** Implemented | **Module:** `js/new-game-menu.js`, `js/app.js` | **Category:** Game Management

## Overview

Adds a red "Exit Current Game" button to the bottom of the new game menu's opponent selection step. The button only appears after the player confirms resignation or abandonment of an active game, lobby, or waiting room, giving them the option to reset the board to a clean state without immediately starting a new game.

## User-Facing Behaviour

- When no game is in progress, opening the New Game menu shows only the standard 4 options (Online, Join A Game, Vs Bot, Shared Device)
- When in an active game, lobby, or waiting room and the player clicks New Game → confirms the dialog, the new game menu appears with a red "Exit Current Game" button at the bottom
- The exit button has the same width and spacing as the other option buttons
- Clicking "Exit Current Game" closes the menu and resets the board to a fresh starting position (equivalent to the page loading fresh)
- If the player picks any other mode (Vs Bot, Online, etc.) instead, the exit button is hidden for the next time the menu is opened without an active game

## Technical Details

### File: `js/new-game-menu.js`

| Method | Purpose |
|--------|---------|
| `showExitButton()` | Removes `hidden` class from `#ng-exit-game`, called before `open()` when in active game |
| `onExit(cb)` | Registers a callback invoked when the exit button is clicked |
| `close()` | Re-hides the exit button so it doesn't persist to future opens |

### File: `js/app.js`

- `newGameMenu.showExitButton()` is called before `newGameMenu.open()` in both active-game paths (multiplayer and local game in progress)
- `newGameMenu.onExit(...)` — when `multiplayerActive` is true, stops lobby polling, cancels/resigns the room, disconnects WebSocket, and resets multiplayer state before calling `startNewGame()`
- `mp.onConnected` guard — if the server auto-reconnects us to a room but `multiplayerActive` is false (user intentionally exited), sends `cancel_room` to clean up the orphaned room on the server

## Screenshots

![New game menu — no active game](images/exit-current-game-default.png)

Standard new game menu showing 4 options. No exit button visible.

![New game menu — after confirming resignation](images/exit-current-game-active.png)

After confirming resignation/abandonment, a red "Exit Current Game" button appears at the bottom of the list.

## Configuration

No configuration or settings. The button appearance is driven purely by the `showExitButton()` call in `app.js`.

## Integration

- **`app.js`** — detects active game state and calls `showExitButton()` before opening the menu; handles full multiplayer cleanup (cancel/resign, disconnect, reset state) when exiting
- **`new-game-menu.js`** — manages button visibility via `showExitButton()` and `close()`
- **`startNewGame()`** — called on exit to reset board and game state to initial fresh state
- **`multiplayer.js`** — `cancelPendingRoom()` sends `cancel_room` to server; `disconnect()` closes WebSocket cleanly
- **`rooms.js` (chess-api)** — `cancelRoom()` handles both `waiting` and `lobby` status rooms, notifying the opponent before cleanup

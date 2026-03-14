[[Home]] · [[Features]] · Player Name Cache

# Feature: Player Name Cache

**Status:** Implemented | **Module:** `js/ui-controller.js`, `js/multiplayer-ui.js`, `js/new-game-menu.js` | **Category:** UX / Persistence

## Overview

The player's name is cached in `localStorage` so it pre-fills automatically in future sessions. Once a name is set — whether via inline board editing, the multiplayer modal, or the new game online tab — it will appear as the default in all three locations on the next visit.

## User-Facing Behaviour

- After setting a name, reload the page and the name appears on the board automatically
- Multiplayer modal name field pre-fills with the cached name
- New Game → Online tab name field pre-fills with the cached name
- Clearing the name back to "Human" removes the cached value (returns to the default)
- Names set via any entry point are shared — set it once, see it everywhere

## Technical Details

### Storage

| Key | Value | Cleared when |
|-----|-------|--------------|
| `chess-player-name` | Player's chosen name (string) | Name is reset to "Human" |

### File: `js/ui-controller.js`

`customWhiteName` and `customBlackName` are initialised from `localStorage` (both set to the same saved name since the player's side isn't known at init time). In `commitName()`, the name is saved to localStorage when a human player renames themselves, or removed if the name is cleared back to "Human".

### File: `js/multiplayer-ui.js`

`_bindElements()` reads the saved name and pre-fills `#mp-player-name`. Each of the Quick Match, Create Room, and Join Room handlers saves the name to localStorage before submitting.

### File: `js/new-game-menu.js`

`_bindElements()` reads the saved name and pre-fills `#ng-online-name`. The Find Opponent handler saves the name before initiating matchmaking.

## Screenshots

![Player name pre-filled from cache on board](images/player-name-cache-board.png)

Board showing the cached player name "Brennan" loaded automatically after a page reload, without any manual input.

## Configuration

No settings toggle — caching is always active. The name persists until the user clears it.

## Integration

- **`UIController`** — owns the board-level name display and inline editing
- **`MultiplayerUI`** — multiplayer modal name field
- **`NewGameMenu`** — new game menu online tab name field

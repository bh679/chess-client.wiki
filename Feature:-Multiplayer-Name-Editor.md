[[Home]] · [[Features]] · Multiplayer Name Editor

# Feature: Multiplayer Name Editor

**Status:** Implemented | **Module:** `js/app.js`, `js/multiplayer.js` | **Category:** Multiplayer

## Overview

In multiplayer mode, clicking your own name opens a text editor to change your display name (instead of the AI engine dropdown used in local mode). Name changes are broadcast to your opponent in real-time via WebSocket. Clicking the opponent's name or either player's icon does nothing during a live multiplayer game.

## User-Facing Behaviour

- **Own name ("You"):** Click to open a text input. Type a new name and press Enter to confirm. The new name appears on your opponent's screen immediately.
- **Opponent's name:** Not clickable in multiplayer. Cursor shows as default arrow (no pointer hand).
- **Player icons (globe/robot):** Not clickable in multiplayer. Prevents accidentally toggling Human/AI mode during a live game.
- **Local mode:** Unchanged. AI engine dropdown and name editing work exactly as before. Icon toggling still works.

## Technical Details

### File: `js/app.js`

| Function / Handler | Purpose |
|---|---|
| `playerNameWhite.click` / `playerNameBlack.click` | Check `multiplayerActive` and `mp.color` to route: own side → `startNameEdit()`, opponent side → no-op |
| `startEngineSwitch()` | Guard added: returns early if `multiplayerActive` |
| `startNameEdit()` commitName | In multiplayer, calls `mp.changeName(newName)` to broadcast |
| `startMultiplayerGame()` | Toggles `multiplayer-opponent` CSS class on the opponent's name element |
| `mp.onNameChange` callback | Updates opponent's name label when a `name_change` message arrives |
| `playerIconWhite.click` / `playerIconBlack.click` | Guard added: returns early if `multiplayerActive` |

### File: `js/multiplayer.js`

| Method | Purpose |
|---|---|
| `changeName(name)` | Sends `name_change` message to server |
| `onNameChange` callback | Invoked when opponent changes their name |
| `_handleMessage` `name_change` case | Routes incoming name change to callback |

### File: `css/style.css`

| Class | Purpose |
|---|---|
| `.multiplayer-opponent` | Sets `cursor: default` on opponent name |
| `.multiplayer-opponent:hover` | Keeps color as `#ccc` (no hover highlight) |

## Screenshots

![Player 1 view after name change](images/mp-name-editor-p1.png)

Player 1 (black) renamed themselves to "RenamedPlayer". Opponent "TestPlayer2" shown at top.

![Player 2 view showing broadcast name](images/mp-name-editor-p2.png)

Player 2 (white) sees "RenamedPlayer" at top — the name broadcast worked in real-time.

## Integration

- **WebSocket server (`ws.js`):** Relays `name_change` messages between opponents via `relaySignaling()`
- **Multiplayer module (`multiplayer.js`):** Sends and receives name change events
- **CSS:** `.multiplayer-opponent` class applied/removed when entering/leaving multiplayer games

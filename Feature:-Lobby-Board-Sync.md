[[Home]] · [[Features]] · Lobby Board Sync

# Feature: Lobby Board Sync

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Multiplayer / Lobby

## Overview

Before starting a multiplayer game, changes made in the pre-game lobby now reflect on the chess board and timer displays in real time. Previously the lobby panel UI updated but the board remained in its default state (White's perspective, standard position, blank timers).

## User-Facing Behaviour

- **Board orientation on join** — the board is immediately oriented to the player's assigned color when they join a lobby (black player sees rank 8 at the bottom)
- **Color swap** — clicking the swap button flips both players' boards to their new color assignment
- **Chess960 toggle** — turning Chess960 on resets the board to a randomized starting position; turning it off resets to the standard position
- **Time control change** — the corner timer displays show the initial clock time (e.g. "5:00") as soon as a TC is selected, without starting the countdown

## Technical Details

### File: `js/app.js`

| Addition | Purpose |
|---|---|
| `configureLobbyTimer(timeControl)` helper | Parses TC string (`"5+0"`, `"10/5+3"`, or `null`) and calls `timer.configure()` to display initial clock values without starting the timer |
| `mp.onLobbyJoined` update | Calls `board.setFlipped()`, toggles `board-flipped` class, and calls `configureLobbyTimer()` after initializing the board |
| `mp.onSettingChanged` update | Syncs `mp.color`, flips the board, configures the timer, and resets the board position (for chess960 changes) |

`timer.configure()` (in `timer.js`) internally calls `stop()` and then `_render()` — it displays the time without starting the interval, making it safe to call during the lobby.

## Integration

- `timer.js` — `Timer.configure()` used to display clock without starting
- `game.js` — `game.newGame(chess960)` called to reset board position on variant change
- `board.js` — `board.setFlipped()` and `board.render()` used to orient the board
- `multiplayer.js` — `mp.color` kept in sync with server on each `setting_changed` event

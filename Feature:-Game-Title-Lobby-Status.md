[[Home]] · [[Features]] · Game Title/Status in Waiting Room & Lobby

# Feature: Game Title/Status in Waiting Room & Lobby

**Status:** Implemented | **Module:** `js/multiplayer-ui.js` | **Category:** Multiplayer & Social

## Overview

The header status bar (`#status`) and browser tab title now update to reflect the current multiplayer pre-game state. Before this feature, the status bar showed stale game text (e.g. "White to move") while waiting for an opponent or negotiating settings in the lobby.

## User-Facing Behaviour

- **Waiting room** (host created a room, waiting for opponent): header shows `Hosting · 5+0` (or `Hosting · Chess960 · 10+0` etc.)
- **Lobby** (both players present): header shows `vs Name · 5+0` on both sides
- Status updates live as host or either player changes settings (time control, variant)
- Browser tab title follows the state: `Waiting... | Chess` → `vs Name | Chess`
- When the game starts, title resets to `Chess` and status returns to normal game text (`White to move` etc.)

## Technical Details

### File: `js/multiplayer-ui.js`

| Addition | Purpose |
|---|---|
| `_updateStatusBar()` | Reads `_currentView`, `_waitingSettings`, and `_lobbyState` to set `statusEl.textContent`, `statusEl.className`, and `document.title` |
| Call in `showWaiting()` | Sets status immediately when entering waiting room |
| Call in `showLobby()` | Updates status when opponent joins |
| Call in `showSettingChanged()` | Keeps status in sync as settings change (both waiting and lobby branches) |
| Reset in `hideLobbyPanel()` | Clears `document.title` to `'Chess'` and resets status class when game starts |

Status text formats:
- Waiting: `` `Hosting${variant} · ${tc}` ``
- Lobby: `` `vs ${oppName}${variant} · ${tc}` ``

## Screenshots

![Waiting room status bar showing "Hosting · 5+0"](images/game-title-lobby-status-waiting.png)

Header shows `Hosting · 5+0` while the host waits for an opponent to join (room code CLFWVN visible in lobby panel).

![Lobby status bar showing "vs Opponent · Chess960 · 10+0"](images/game-title-lobby-status-lobby.png)

After opponent joins, both players see `vs Opponent · Chess960 · 10+0` in the header. The settings (Chess960, 10+0) reflect what the host configured while waiting.

## Configuration

No configuration. Behaviour is automatic during the multiplayer pre-game flow.

## Integration

- Reads from `_waitingSettings` (waiting state) and `_lobbyState` (lobby state) — both managed within `MultiplayerUI`
- Updates `document.title` directly (reset to `'Chess'` on game start)
- `statusEl` is shared with `UIController` and `ReplayController` — `MultiplayerUI` only writes to it during pre-game states and clears the class on exit; game-state updates from `UIController` overwrite naturally when the game starts

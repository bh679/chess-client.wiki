[[Home]] · [[Features]] · Pre-Game Settings Lobby

# Feature: Pre-Game Settings Lobby

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `js/multiplayer.js`, `js/app.js` | **Category:** Multiplayer

## Overview

Adds a lobby phase to Friends (room code) multiplayer. After one player creates a room and the other joins, both players enter a shared lobby where they can configure the game settings together before starting. The game only begins when both players click Ready.

## User-Facing Behaviour

- **Lobby phase**: after joining a room, players see a lobby screen instead of jumping straight into the game
- **Shared settings**: time control, Chess960, and board color are shown to both players; either player can change them at any time
- **Immediate sync**: any setting change applies instantly to both players with no approval step; the Ready checkboxes reset when any setting changes
- **Odds (asymmetric) TC**: the TC dropdown includes a "Custom..." option that opens the existing custom time modal, allowing different time limits for White and Black (e.g. `10/5+3`)
- **Ready to start**: each player independently checks the Ready checkbox; the game starts automatically when both are ready; the opponent's ready state is visible
- **Video at lobby entry**: camera and microphone connect when the lobby opens, so players can see and talk to each other while negotiating settings (not just when the game starts)
- **X close button**: the multiplayer modal header shows an X button in the top-right corner during the lobby; clicking it leaves the room and returns to the menu

## Technical Details

### Room lifecycle (`chess-api/rooms.js`)

| Phase | Trigger | Next |
|-------|---------|------|
| `waiting` | Creator joins | — |
| `lobby` | Opponent joins | → |
| `playing` | Both ready | → |
| `finished` | Game over | — |

### Key methods

| Method | Location | Purpose |
|--------|----------|---------|
| `handleSettingChange` | `rooms.js` | Applies setting immediately, resets ready state, broadcasts `setting_changed` to both players |
| `handlePlayerReady` | `rooms.js` | Records ready state, broadcasts `ready_state`, calls `startGameFromLobby` if both ready |
| `startGameFromLobby` | `rooms.js` | Builds game clocks (supports odds TC) and emits `game_start` |
| `showSettingChanged(payload)` | `multiplayer-ui.js` | Updates local lobby state, resets ready indicators, re-renders |
| `applyCustomTc(wMin, bMin, inc)` | `multiplayer-ui.js` | Formats TC string (`W+inc` or `W/B+inc`), inserts custom option, calls `proposeSetting` |
| `hasPendingLobbyCustomTc()` | `multiplayer-ui.js` | Guards the custom time modal OK/Cancel handlers in `app.js` |

### Socket messages

| Message | Direction | Purpose |
|---------|-----------|---------|
| `setting_change` | client → server | Propose a new setting value |
| `setting_changed` | server → both | Broadcast confirmed setting change |
| `player_ready` | client → server | Indicate the player is ready |
| `ready_state` | server → both | Broadcast updated ready state for both players |

## Configuration

Settings available in the lobby:

| Setting | Options | Default |
|---------|---------|---------|
| Time control | Preset list + Custom... | `5+0` |
| Chess960 | Toggle | Off |
| Board color (creator) | Swap / Keep | White |

## Integration

- **`js/multiplayer.js`** — `proposeSetting(field, value)` and `setReady(isReady)` send socket messages; `onSettingChanged` callback wired to UI
- **`js/app.js`** — `onLobbyJoined` starts video if not already active; `customTimeOk`/`customTimeCancel` check `hasPendingLobbyCustomTc()` before handling other flows
- **`js/video-chat.js`** — `hasLocalStream()` lets `app.js` skip a second camera request when video is already running from the lobby
- **`chess-api/ws.js`** — routes `setting_change` and `player_ready` messages to `rooms.js` handlers

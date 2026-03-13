[[Home]] · [[Features]] · Waiting Room Color Pick

# Feature: Waiting Room Color Pick

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `js/app.js` | **Category:** Multiplayer

## Overview

When a player creates a Friend game and waits for an opponent to join, they can now choose which color they want to play. Clicking the color button cycles through three options, and the board flips live to preview the perspective.

## User-Facing Behaviour

- A color button appears in the waiting room settings row alongside TC, Variant, and Cam Mode
- Default is **Random Color** (coin flip when opponent joins, same as before)
- Clicking cycles: `Random Color` → `I am White` → `I am Black` → `Random Color`
- The board flips immediately to preview the selected perspective:
  - `I am White` — white pieces at bottom (no flip)
  - `I am Black` — board flips, black pieces at bottom
  - `Random Color` — resets to white-at-bottom
- When the opponent joins and the lobby opens, the host is assigned the color they chose
- The full lobby (opponent present) continues to show the correct color label and allows swapping

## Technical Details

### File: `js/multiplayer-ui.js`

| Method / Property | Purpose |
|---|---|
| `_waitingSettings.colorPreference` | Stores `'random'` / `'white'` / `'black'` while waiting |
| `onColorPreferenceChange(cb)` | Registers callback for live board-flip preview |
| `_renderLobbyPanelWaiting()` | Updates swap button label to match current preference |
| Swap button click (waiting mode) | Cycles preference, fires callback, sends `colorPreference` to server |
| `showSettingChanged()` | Syncs `colorPreference` from server echo |

### File: `js/app.js`

| Change | Purpose |
|---|---|
| `mpUI.onColorPreferenceChange(...)` | Flips board and toggles `.board-flipped` class on `.app` |
| Skip flip for `field === 'colorPreference'` in `onSettingChanged` | Prevents server echo (which always reports `color: 'w'` in waiting state) from overriding the preview flip |

### Server: `chess-api/rooms.js`

| Change | Purpose |
|---|---|
| `room.colorPreference = 'random'` | Default stored with room |
| `'colorPreference'` added to `validFields` | Allows the setting to be changed in waiting state |
| `joinRoom()` color assignment | Uses preference: `'white'` → creator white, `'black'` → creator black, `'random'` → 50/50 |

## Screenshots

![Waiting room with I am White selected](images/waiting-color-pick-white.png)

Host has selected "I am White" — board shows white pieces at bottom.

![Waiting room with I am Black selected](images/waiting-color-pick-black.png)

Host has selected "I am Black" — board flips to show black pieces at bottom.

## Configuration

| Setting | Default | Options |
|---|---|---|
| `colorPreference` | `'random'` | `'white'`, `'black'`, `'random'` |

## Integration

- **`multiplayer-ui.js`** — UI state and server communication
- **`app.js`** — board flip coordination via `onColorPreferenceChange` callback
- **`chess-api/rooms.js`** — stores preference and uses it during `joinRoom()`

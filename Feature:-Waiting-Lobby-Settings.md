[[Home]] · [[Features]] · Waiting Lobby Settings

# Feature: Waiting Lobby Settings

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `chess-api/rooms.js` | **Category:** Multiplayer

## Overview

When a host creates a Friend game, the **inline lobby panel** opens immediately below the board instead of a separate modal. The host can adjust **Time Control** and **Variant (Chess960)** while waiting for an opponent to join. Settings are saved to the server in real time and carry through when the opponent joins.

## User Flow

1. Host clicks **New Game → Friend → Create Room**
2. Lobby panel appears below the board showing:
   - Share URL + **Copy Link** button
   - "Waiting for opponent to join..." text
   - **Cancel** button
   - **TC** and **Variant** controls (interactive)
3. Host can change TC and Variant while waiting — changes are sent to the server immediately
4. Opponent joins via the share URL
5. Panel transitions to full lobby: Colors setting and Ready buttons appear; TC/Variant retain the host's selections
6. Both players click Ready → game starts

## Implementation

### Server (`chess-api/rooms.js`)

`handleSettingChange` now accepts `timeControl` and `chess960` changes when `room.status === 'waiting'`:
- Color swap excluded during waiting (requires two players)
- `setting_changed` is sent back to the host only (no opponent yet)
- Room state carries updated settings into `lobby_joined` payload automatically

### Client (`js/multiplayer-ui.js`)

- **`showWaiting(roomId)`** — opens lobby panel in waiting mode; shows `#lobby-waiting-section`; hides ready row and Colors; closes modal
- **`showLobby(payload)`** — transitions from waiting to full lobby; hides waiting section; reveals ready row and Colors
- **`_renderLobbyPanelWaiting()`** — renders TC and Variant from `_waitingSettings`
- **`showSettingChanged(payload)`** — if in waiting mode, updates `_waitingSettings` and re-renders; otherwise updates full lobby state
- TC and Variant event handlers check `_currentView === 'waiting'` and call `mp.proposeSetting()` in both modes

### HTML (`index.html`)

`#lobby-waiting-section` added inside `#lobby-panel`:
- `#lobby-waiting-url` — share URL display
- `#lobby-waiting-copy` — Copy Link button
- `#lobby-waiting-cancel` — Cancel button
- `#lobby-ready-row` id added to ready row (for hiding during waiting)
- `#lobby-color-item` id added to Colors setting item (for hiding during waiting)

### CSS (`css/style.css`)

- `.lobby-waiting-section` styles
- `.lobby-ready-row.hidden { display: none }` and `.lobby-setting-item.hidden { display: none }` rules (no global `.hidden` rule in this project)

## Related

- [[Feature: Lobby Redesign]] — introduced the inline lobby panel
- [[Feature: Simplify Friend Modal]] — simplified the Friend game creation flow

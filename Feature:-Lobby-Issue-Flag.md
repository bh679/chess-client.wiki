[[Home]] · [[Features]] · Lobby Issue Flag

# Feature: Lobby Issue Flag

**Status:** Implemented | **Module:** `js/issue-reporter.js` | **Category:** Observability

## Overview

Extends the ⚑ issue report button to the pre-game phases: the waiting room (when the host is waiting for an opponent to join) and the lobby panel (once both players are connected and configuring settings). Users can report issues that occur before a game starts, not just during play.

## User-Facing Behaviour

- **Waiting room:** A small ⚑ flag appears below the Cancel button while waiting for an opponent
- **Lobby panel:** A small ⚑ flag appears in the ready row, between the Ready button and the Opponent indicator
- Both buttons open the same 2-step feedback modal as the in-game flag (category checkboxes → free-text description)
- After submitting, the button shows a green ✓ checkmark
- When the game starts, the lobby/waiting flags disappear and the in-game flag appears in the multiplayer controls bar

## Technical Details

### File: `js/issue-reporter.js`

| Method | Purpose |
|---|---|
| `showLobbyButton()` / `hideLobbyButton()` | Show/hide the lobby panel flag button |
| `showWaitingButton()` / `hideWaitingButton()` | Show/hide the waiting room flag button |
| `_bindLobbyButton()` / `_bindWaitingButton()` | Attach click handlers on construction |
| `_updateLobbyButtonState()` / `_updateWaitingButtonState()` | Sync button appearance with shared `_reportId` / `_errorDetected` state |

All buttons share the same `IssueReporter` state and sync when any one is clicked (all show ✓ after a report is filed).

### File: `js/app.js`

| Event | Action |
|---|---|
| `mp.onRoomCreated` | `setGameContext(null, sessionId, false)`, `showWaitingButton()` |
| `mp.onLobbyJoined` | `hideWaitingButton()`, `setGameContext(null, sessionId, false)`, `showLobbyButton()` |
| `mp.onGameStart` | `hideLobbyButton()`, `hideWaitingButton()`, `setGameContext(gameId, sessionId, videoEnabled)`, `showButton()` |

### File: `index.html`

- Added `<button id="lobby-flag-btn">` in `.lobby-ready-row` (lobby panel)
- Added `<button id="waiting-flag-btn">` in `#mp-waiting` (waiting room modal)

Both use the existing `ir-flag-btn` CSS class (no new styles needed).

## Screenshots

![Lobby panel with flag button](images/lobby-issue-flag-lobby.png)

Flag button (⚑) visible in the lobby ready row between Ready and Opponent.

![Waiting room with flag button](images/lobby-issue-flag-waiting.png)

Flag button (⚑) visible below the Cancel button in the waiting room modal.

## Integration

- **`js/issue-reporter.js`** — shared `IssueReporter` instance handles all button states
- **`js/app.js`** — lifecycle wiring at `onRoomCreated`, `onLobbyJoined`, `onGameStart`
- **`chess-api` routes/issues.js** — POST accepts `gameId: null` for pre-game reports

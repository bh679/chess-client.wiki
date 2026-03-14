[[Home]] · [[Features]] · Extract UIController

# Feature: Extract UIController

**Status:** Implemented | **Module:** `chess-client/js/ui-controller.js` | **Category:** Refactor

## Overview

Extracted all UI-related functions and state from `app.js` into a dedicated `UIController` ES6 class module. This is Wave 1, Task 2B of the ongoing `app.js` decomposition — following the extraction of `GameController` (Task 2A).

## User-Facing Behaviour

No user-visible behaviour changes. This is a pure refactor.

## Technical Details

### File: `js/ui-controller.js`

New 528-line module containing all UI orchestration logic previously inline in `app.js`.

| Method | Purpose |
|---|---|
| `renderCaptured()` | Renders captured pieces and material advantage for both sides |
| `updateStatus(msg, isGameInfo)` | Sets the status bar text; tracks `showingGameInfo` state |
| `startNameEdit(nameEl, side)` | Inline text editor for player name; broadcasts to opponent in multiplayer |
| `startEngineSwitch(nameEl, side)` | Dropdown engine selector for AI sides |
| `closeAllPopups()` | Dismisses all open dropdowns and modals |
| `showTimerDropdown(timerEl)` | Opens the time control picker anchored to a timer element |
| `showEloPopup(eloEl, side)` | Opens the ELO slider popup anchored to an ELO badge |
| `showConfirmation(message, title)` | Promise-based modal confirmation dialog |
| `checkDevMode()` | Reads `localStorage` for dev flag; shows/hides `#dev-indicator` |
| `renderPublicLobbies(rooms)` | Renders the public open-games list |
| `startPublicLobbyPolling()` | Begins 15s polling for public lobbies |
| `stopPublicLobbyPolling()` | Stops polling and clears interval |
| `applyCamMode(mode)` | Switches active camera display between Board-Face, King-Cam, Split-Cam, and No-Cam |

**Instance state migrated from `app.js`:**

| Property | Type | Purpose |
|---|---|---|
| `showingGameInfo` | `boolean` | Tracks whether status bar shows game info (suppresses move annotations) |
| `customWhiteName` | `string\|null` | Player-set name for white side |
| `customBlackName` | `string\|null` | Player-set name for black side |
| `_publicLobbyPollTimer` | `number\|null` | `setInterval` handle for lobby polling |

**Constants moved from `app.js`:**
- `PIECE_ORDER`, `PIECE_VALUES`, `PIECE_DISPLAY`, `DEV_MODE_KEY`

**Constructor dependencies (injected via object destructuring):**
- `game`, `board`, `db`, `mp`, `gameCtrl`, `settingsCtrl`, `replayController`, `liveMoveBar`
- `diagnostics`, `videoChat`, `videoBoard`, `splitCam`, `splitCamH`, `kingCam`
- `getVideoActive` — getter function for `videoActive` boolean (owned by app.js video handlers)
- `callbacks` — `{ startNewGame }`
- `dom` — all DOM element references used by UI methods

**`app.js` changes:**
- Reduced from 2,690 → 2,246 lines
- All 14 function declarations removed; replaced with `uiCtrl.method()` calls
- `let uiCtrl;` declared before callback registration so closures resolve by reference at invocation time

## Screenshots

![Chess board default state](images/ui-controller-default.png)

Page load — board renders correctly, status bar shows current game, player name visible at bottom.

![Player name inline editor](images/ui-controller-name-edit.png)

Clicking the player name at the bottom triggers the `startNameEdit` inline text editor.

## Integration

`UIController` is instantiated in `app.js` after `GameController` and `SettingsController`. It receives all its dependencies via constructor injection and is accessed via the `uiCtrl` variable throughout `app.js`.

Related extractions in the same wave:
- [[Feature: Extract Replay Controller]] — ReplayController (~500 lines)
- [[Feature: Extract LiveMoveBar]] — LiveMoveBar (~320 lines)
- [[Feature: Settings Controller]] — SettingsController (~450 lines)
- [[Feature: Analysis Controller]] — AnalysisController

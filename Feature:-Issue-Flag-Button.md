[[Home]] · [[Features]] · Issue Flag Button

# Feature: Issue Flag Button

**Status:** Implemented | **Module:** `js/issue-reporter.js` | **Category:** Observability

## Overview

A soft-red flag icon appears next to the "Connected" status in multiplayer games. Players can click it to report issues mid-game or after the game ends, submitting category-tagged reports with an optional description. Reports are stored server-side and appear in the diagnostics dashboard.

## User-Facing Behaviour

- A small flag icon (⚑) appears next to "Connected" status during multiplayer games
- The button automatically expands to a prominent "Submit Issue" button when connection or JS errors are auto-detected
- Clicking the flag instantly creates an issue report on the server, then opens a 2-step feedback modal:
  - **Step 1:** Category checkboxes — Connection issue, Gameplay issue, Something missing, Other (plus Audio/video for camera games)
  - **Step 2:** Free-text description field
- Both steps have Skip buttons; submitting without categories or a description is allowed
- After submitting, the button shows a green checkmark (✓) to confirm
- Users can submit multiple reports per game — the button resets after each submission
- The flag button also appears in the post-game summary action bar

## Technical Details

### File: `js/issue-reporter.js`

| Class/Method | Purpose |
|---|---|
| `IssueReporter` | Main class managing the flag button and modal |
| `setGameContext(gameId, roomCode, sessionId, isVideoGame)` | Called when a multiplayer game starts to set context |
| `showButton()` / `hideButton()` | Show/hide the flag button |
| `triggerAutoDetect()` | Expands button to "Submit Issue" when an error is detected |
| `reset()` | Resets button state for a new game |
| `_flagGame(triggerBtn)` | POSTs to `/api/chess/issues`, opens modal |
| `_openModal(reportId)` | Opens the 2-step feedback modal |
| `_submitModal(reportId)` | PATCHes the issue report with categories and description |

### File: `js/app.js`

- Imports and instantiates `IssueReporter`
- Wires `triggerAutoDetect()` to: `onConnectionLost`, `onError`, video chat errors, global `window.onerror` / `unhandledrejection`
- Calls `setGameContext()` on multiplayer game start
- Calls `showButton()` / `hideButton()` based on game state
- Calls `addActionButton()` on `PostGameSummary` to show the flag button post-game

### File: `js/post-game-summary.js`

- Added `addActionButton(el)` method: inserts an element at the front of the post-game action bar

### Files: `index.html`, `css/style.css`

- `index.html`: adds `<button id="ir-flag-btn">` in `#mp-game-controls`
- `css/style.css`: ~215 lines of `ir-` prefixed styles covering button states (collapsed, expanded, flagged, confirmed) and modal layout

## Configuration

| Setting | Default | Notes |
|---|---|---|
| `ISSUE_API` | `/api/chess/issues` | Hardcoded in `issue-reporter.js` |
| sessionId fallback | `localStorage.getItem('chess-mp-session-id')` | Used if `setGameContext` not called |

## Integration

- **`js/app.js`** — instantiates and wires the reporter to game lifecycle and error handlers
- **`chess-api` routes/issues.js** — POST/PATCH/GET endpoints that store reports
- **`chess-api` routes/diagnostics-html.js** — issue reports rendered in the diagnostics dashboard
- **`chess-api` routes/diagnostics.js** — `issueReports` array included in JSON responses for `/diagnostics/game/:id` and `/diagnostics/recent`

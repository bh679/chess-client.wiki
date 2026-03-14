[[Home]] · [[Features]] · Lobby Performance

# Feature: Lobby Performance

**Status:** Implemented | **Module:** `js/ui-controller.js`, `js/database.js`, `js/multiplayer-ui.js` | **Category:** Performance

## Overview

Optimizes the lobby experience by eliminating unnecessary polling, reducing DOM thrashing, and pausing background work during idle periods. Before this change, the lobby had multiple timers firing simultaneously (dev mode check every 500ms, lobby poll with full DOM rebuild every 5s, DB sync every 10s), causing noticeable sluggishness.

## User-Facing Behaviour

- Lobby feels more responsive — no more lag when idle on the main screen
- Public lobby list updates smoothly without flickering (only changed items are updated)
- Database sync pauses automatically after 60 seconds of inactivity, reducing background network traffic
- Dev mode indicator still works correctly across tabs

## Technical Details

### Diff-Based Lobby Rendering

**File:** `js/ui-controller.js`

Previously, `renderPublicLobbies()` cleared the entire list (`innerHTML = ''`) and rebuilt every room element on each 5-second poll. Now it uses a `Map` (`_renderedRooms`) keyed by `roomId` to track rendered elements:
- New rooms are batched into a `DocumentFragment` before appending
- Stale rooms are individually removed
- Changed room text is updated in-place
- Unchanged rooms are untouched

### Event-Driven Dev Mode

**File:** `js/ui-controller.js`

Replaced `setInterval(() => this.checkDevMode(), 500)` with `window.addEventListener('storage', ...)`. The handler only fires when the `chess-dev-mode` localStorage key changes (cross-tab). Initial state is still checked once in the constructor.

### CAM_LABELS Hoisting

**Files:** `js/ui-controller.js`, `js/new-game-menu.js`, `js/multiplayer-ui.js`

Moved 6+ inline `CAM_LABELS` object definitions from inside loops and functions to module-level constants. Reduces garbage collection pressure and unnecessary object allocations.

### Idle-Aware Database Sync

**File:** `js/database.js`

Added activity tracking via `mousedown`, `keydown`, `touchstart`, and `scroll` event listeners. The `_sync()` method skips execution if the user has been idle for more than 60 seconds (`IDLE_THRESHOLD`). Sync resumes automatically when activity is detected.

### Polling Lifecycle

**File:** `js/app.js`

Added `stopPublicLobbyPolling()` call to the `onRoomCreated` handler so the 5-second lobby poll timer stops when entering the waiting room (not just when joining a game).

## Timer Comparison

| Timer | Before | After |
|-------|--------|-------|
| Dev mode check | Every 500ms (setInterval) | On storage event only |
| Lobby list render | Full DOM rebuild every 5s | Diff-based update (unchanged items untouched) |
| Lobby poll in waiting room | Running (guarded by early return) | Stopped entirely |
| Database sync during idle | Every 10s regardless | Paused after 60s inactivity |

## Integration

- **ui-controller.js** — manages lobby rendering and dev mode indicator
- **multiplayer-ui.js** — uses hoisted CAM_LABELS for lobby panel display
- **new-game-menu.js** — uses hoisted CAM_LABELS for public room display
- **database.js** — background sync respects user activity state
- **app.js** — coordinates polling lifecycle across multiplayer state changes

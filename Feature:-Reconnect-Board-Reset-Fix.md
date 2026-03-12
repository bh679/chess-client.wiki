[[Home]] · [[Features]] · Reconnect Board Reset Fix

# Feature: Reconnect Board Reset Fix

**Status:** Implemented | **Module:** `chess-client/js/app.js`, `chess-api/rooms.js` | **Category:** Multiplayer / Bug Fix

## Overview

Fixes two related bugs that occurred when a player disconnected and reconnected during an active multiplayer game: stale/duplicate move strip entries and the `pre-game` CSS class persisting after replay. Also replaces the hardcoded 60-second disconnect grace period with a clock-aware value.

## User-Facing Behaviour

- After reconnecting, the board shows the correct position — not the starting position
- The live move strip shows each move exactly once (no duplicates from before the disconnect)
- Clicking a past move in the strip correctly enters live review and navigates to that position
- The opponent's "waiting for reconnect" countdown now shows the disconnected player's remaining clock time (for timed games) instead of always 60 seconds
- For untimed games, the opponent waits up to 10 minutes for a reconnect (was 60 seconds)

## Technical Details

### File: `chess-client/js/app.js`

**Bug 1 — Stale move strip entries**

`startMultiplayerGame()` (called on both fresh game start and reconnect) was missing a call to `resetLiveMoveBar()`. Old entries from a previous game state remained in the DOM; the reconnect replay then appended new entries, creating duplicates.

Fix: added `resetLiveMoveBar()` inside `startMultiplayerGame()` alongside the other reset operations (`moveCount = 0`, `board.render()`).

**Bug 2 — `pre-game` CSS class not removed**

`startMultiplayerGame()` adds the `pre-game` class, which is normally removed when `moveCount === 1` in the live move handlers. The reconnect replay bypasses those handlers, leaving `pre-game` set even after moves were replayed.

Fix: added `appEl.classList.remove('pre-game')` in `mp.onReconnect` after the replay loop completes (only when moves exist).

### File: `chess-api/rooms.js`

Replaced the hardcoded `DISCONNECT_GRACE_PERIOD = 60_000` with a `getGracePeriod(room, side)` helper:

```javascript
function getGracePeriod(room, side) {
  if (room.clocks) {
    const remaining = getCurrentClockTime(room, side);
    return Math.max(remaining, 10_000); // at least 10 seconds
  }
  return 10 * 60 * 1000; // 10 minutes for untimed games
}
```

The `{ timeout }` value sent to the opponent and the `setTimeout` duration in `handleDisconnect` both use this value via a single `const gracePeriod`. Lobby and waiting-room timeouts are unchanged.

## Integration

- Works alongside [[Feature: Multiplayer Reconnection]] (client auto-reconnect) and [[Feature: WS Reconnect Game Fix]] (server-side session recovery)
- `getCurrentClockTime(room, side)` — existing helper in `rooms.js` used to read remaining clock milliseconds

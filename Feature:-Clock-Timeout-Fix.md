[[Home]] · [[Features]] · Clock Timeout Fix

# Feature: Clock Timeout Fix

**Status:** Implemented | **Module:** `js/board.js`, `js/timer.js`, `js/game.js` | **Category:** Time Controls

## Overview

Multiple race conditions allowed moves to complete even after a player's clock reached 0:00. This fix closes all four gaps: drag-drop after timeout, in-flight animations after timeout, queued premoves after timeout, and a multiplayer window where a 0ms server clock didn't fire timeout immediately.

## User-Facing Behaviour

- When either player's clock hits 0:00, no move can complete — not even one that was already in progress
- Dragging a piece that started before the clock expired is cancelled on drop
- Animations in flight at the moment of timeout are discarded (board re-renders to correct position)
- Queued premoves are cleared immediately on timeout instead of executing
- In multiplayer, if the server sends a 0ms clock the game ends before the first tick of that player's turn
- Status bar shows "Time out!" correctly regardless of which code path detected the timeout

## Technical Details

### Bug 1: `_handleDragEnd` missing `_interactive` check (`js/board.js`)

`_handleDragStart` checked `_interactive` but `_handleDragEnd` did not. A drag started before timeout and dropped after it would still execute the move.

**Fix:** added `if (!this._interactive) { this._clearSelection(); return; }` after the premove branch in `_handleDragEnd`.

### Bug 2: `_executeMove` animation callback fired after timeout (`js/board.js`)

`_executeMove` triggers a 300ms CSS animation, then calls `game.makeMove()` in the callback. Timeout firing during those 300ms set `_timedOut = true` but the callback still ran.

**Fix:** added `if (this.game.isGameOver()) { this._clearSelection(); this.render(); return; }` at the top of the animation callback.

### Bug 3: `executePremove` had no game-over guard (`js/board.js`)

A premove is scheduled with `setTimeout(executePremove, 50)` after an opponent's move. Timeout firing in that 50ms window left the premove executing against a finished game.

**Fix:** added `if (this.game.isGameOver()) { this.clearPremove(); return false; }` at the top of `executePremove`.

### Bug 4: `timer.switchTo()` didn't fire timeout for 0ms clocks (`js/timer.js`)

In multiplayer, when the server sends `clocks.w = 0`, `timer.setTime('w', 0)` is called then `timer.switchTo('w')`. The `setInterval` tick would fire within 100ms, but in that window the board was already interactive for white's turn.

**Fix:** added an immediate timeout check at the end of `switchTo`:
```js
if (this._time[side] <= 0) {
  this._time[side] = 0;
  if (!this._serverAuthoritative) {
    this.stop();
    this._render();
    if (this._onTimeout) this._onTimeout(side === 'w' ? 'White' : 'Black');
  }
}
```

### Bonus — Bug 5: `getGameStatus()` didn't handle `_timedOut` (`js/game.js`)

The game-over branch in `board.onMove` calls `uiCtrl.updateStatus()` with no arg, which calls `game.getGameStatus()`. Without a `_timedOut` check, this returned "White to move", overwriting the "Time out!" status.

**Fix:** added `if (this._timedOut) return 'Time out';` as the first check in `getGameStatus()`.

## Integration

- `board.js` — `_handleDragEnd`, `_executeMove`, `executePremove` all now guard against post-timeout execution
- `timer.js` — `switchTo` fires timeout immediately when the newly-active side has 0ms remaining
- `game.js` — `getGameStatus()` returns `'Time out'` when `_timedOut` is set, preventing status corruption
- `app.js` — `timer.onTimeout` callback (from [[Feature: Timer Instant End Fix]]) still calls `board.setInteractive(false)` and `game.setTimedOut()`; the new guards are defence-in-depth for the race windows before that callback fires

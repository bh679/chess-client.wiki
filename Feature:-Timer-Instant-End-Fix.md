[[Home]] · [[Features]] · Timer Instant End Fix

# Feature: Timer Instant End Fix

**Status:** Implemented | **Module:** `js/app.js`, `js/timer.js` | **Category:** Time Controls

## Overview

When a player's clock reached 0:00, the board remained interactive for one extra move before the game ended. This fix disables the board immediately when the timer fires, so the game ends the instant time expires.

## User-Facing Behaviour

- When either player's clock hits 0:00, the board is locked instantly — no pieces can be selected or moved
- The post-game summary modal appears immediately on timeout
- Status bar shows "Time out! [Winner] wins" with no delay

## Technical Details

### File: `js/app.js`

The `timer.onTimeout` callback previously called `game.setTimedOut()` but did not call `board.setInteractive(false)`. The board stayed interactive until the next move triggered a `game.isGameOver()` check.

**Fix — one line added:**
```js
timer.onTimeout((loser) => {
  ...
  game.setTimedOut();
  board.setInteractive(false);  // ← added
  newGameBtn.classList.add('game-ended');
  ...
});
```

## Screenshots

![Post-game summary appears immediately on timeout](images/timer-instant-end-timeout.png)

Post-game summary modal appearing the instant black's clock hit 0:00, with the board locked behind it.

## Integration

- `timer.js` — `_onTimeout` callback fires when `_time[side] <= 0` in non-server-authoritative mode
- `board.js` — `setInteractive(false)` prevents all piece selection and movement
- Multiplayer: unaffected — server-authoritative mode suppresses local timeout events entirely

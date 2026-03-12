[[Home]] · [[Features]] · Lobby Name Fix

# Feature: Lobby Name Fix

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Bug Fix

## Overview

Fixes a bug where changing your name in the pre-game lobby would appear to change the **opponent's own name** from their perspective. The board was not flipped to the player's colour during the lobby phase, causing `player-name-white` to appear at the bottom for Black players — making any White name change look like Black's own name changed.

## User-Facing Behaviour

- When playing as Black, the board is now correctly flipped to show your pieces at the bottom in the lobby (same as during the game)
- Changing your name in the lobby updates the name at your end of the board, and the opponent sees it update at their top (your position from their view) — not at their own bottom position

## Technical Details

### File: `js/app.js`

The fix adds board-flip logic to `onLobbyJoined`, matching what `startMultiplayerGame` already does:

```javascript
// Flip board to player's color so name elements are in correct visual positions
board.setFlipped(payload.color === 'b');
appEl.classList.toggle('board-flipped', payload.color === 'b');
```

**Root cause:** `playerNameWhite` and `playerNameBlack` are fixed DOM elements. Their visual position depends on whether `board-flipped` is applied to `.app`. Without the flip, Black players saw `player-name-white` at the bottom — so any update to White's name element appeared as if their own name changed.

## Screenshots

![P1 (White) in lobby — standard orientation](images/lobby-name-fix-p1-lobby.png)

P1 (White): board in standard orientation, white pieces at bottom, lobby panel showing Colors: White.

![P2 (Black) in lobby — board correctly flipped](images/lobby-name-fix-p2-lobby-flipped.png)

P2 (Black): board correctly flipped — black pieces at bottom, white pieces at top.

![P2 after White changes name — name appears at opponent position (top)](images/lobby-name-fix-p2-after-rename.png)

After White changes name to "ChangedWhiteName": name appears at the **top** (opponent's position) on Black's screen. Black's own name "Human" at the bottom is unchanged. ✅

## Integration

- `onLobbyJoined` in `app.js` now mirrors `startMultiplayerGame`'s board-flip logic
- `startMultiplayerGame` re-applies the flip on game start — no downstream side effects
- Color swap in the lobby does not affect `mp.color`, so `onNameChange` logic is unaffected

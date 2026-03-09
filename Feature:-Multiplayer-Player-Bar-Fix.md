[[Home]] · [[Features]] · Multiplayer Player Bar Fix

# Feature: Multiplayer Player Bar Fix

**Status:** Implemented | **Module:** `js/app.js`, `css/style.css` | **Category:** Multiplayer / Player Management

## Overview

When playing online multiplayer as black, the board flips so the local player's pieces appear at the bottom. This fix ensures the player name bars follow — "You" always appears at the bottom of the screen adjacent to your pieces, and the opponent's name at the top adjacent to theirs. Also fixes board and bar positioning not resetting when starting a new local game after a multiplayer session.

## User-Facing Behaviour

- **Playing as black:** "You" label appears at the bottom of the screen (same side as your pieces), opponent name at the top
- **Playing as white:** layout unchanged — "You" at bottom, opponent at top
- **Returning to local game:** board orientation and player bar positions reset correctly when clicking New Game after a multiplayer session as black
- **Default opponent name:** when an opponent joins without entering a name, you see "Opponent" instead of "White", "Joiner", or "Player"

## Technical Details

### File: `css/style.css`

Added explicit `order` values for `.app` flex children, and overrides for the `.board-flipped` state:

```css
/* Explicit layout order (matches DOM order by default) */
.header-bar    { order: 1; }
.top-bar       { order: 2; }
.board-row     { order: 3; }
.bottom-bar    { order: 4; }
#live-move-bar { order: 5; }

/* When board is flipped (playing as black): swap player bars */
.app.board-flipped .top-bar    { order: 4; }
.app.board-flipped .bottom-bar { order: 2; }
```

### File: `js/app.js`

`startMultiplayerGame` toggles the `board-flipped` class after flipping the board:

```javascript
board.setFlipped(color === 'b');
appEl.classList.toggle('board-flipped', color === 'b');
```

`startNewGame` resets both the board orientation and the CSS class:

```javascript
board.setFlipped(false);
appEl.classList.remove('board-flipped');
```

## Screenshots

![Default local game layout](images/player-bar-default.png)

Default layout: Stockfish (black) at top, Human (white) at bottom.

![Flipped layout when playing as black](images/player-bar-flipped.png)

Flipped state: black player bar moves to the bottom (adjacent to black's pieces), white player bar moves to the top.

## Configuration

No user-facing configuration. The fix is applied automatically based on the assigned color when a multiplayer game starts.

## Integration

- **`board.setFlipped()`** — flips the board rendering (existing); this fix adds the matching CSS class toggle
- **`chess-api/rooms.js`** and **`chess-api/matchmaking.js`** — default player name changed from `'White'`/`'Joiner'`/`'Player'` to `'Opponent'`

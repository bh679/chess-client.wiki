[[Home]] · [[Features]] · Chess960

# Feature: Chess960

**Status:** Implemented | **Module:** `js/game.js`, `js/app.js` | **Category:** Game Modes

## Overview

Chess960 (Fischer Random Chess) mode randomises the back rank piece placement while preserving key constraints. Provides 960 unique starting positions for variety and to reduce opening theory reliance.

## User-Facing Behaviour

- Toggle Chess960 via the game type label (click "Standard" to switch) or the settings checkbox
- Back rank pieces are randomised for both sides (mirrored)
- All standard rules apply, including modified castling rules
- Game type label shows "Chess960" in the status row
- Each new game generates a fresh random position

## Technical Details

### Position Generation

`game.js` method `generateChess960()` produces a valid starting FEN:

1. Place bishops on opposite-coloured squares (one on a light square, one on dark)
2. Place queen on a random remaining square
3. Place two knights on random remaining squares
4. Place king and two rooks — king must be between the two rooks
5. Pawns placed on the second rank as normal
6. Black's back rank mirrors white's placement

### Validation Rules

A Chess960 position is valid when:
- Bishops occupy opposite-coloured squares
- The king is positioned between the two rooks
- All eight back-rank pieces are present (K, Q, 2R, 2B, 2N)

### Castling in Chess960

Chess960 uses the same castling destination squares as standard chess (g1/c1 for white, g8/c8 for black), but the king and rook may start on different squares. The chess.js engine handles this via FEN castling rights notation.

### Settings Toggle

```html
<input type="checkbox" id="chess960-toggle">
<label for="chess960-toggle">Chess960</label>
```

Stored in runtime state (not persisted to localStorage — resets each session).

## Integration

- **`js/game.js`** — `generateChess960()` and `newGame({chess960: true})`
- **`js/app.js`** — game type toggle, settings checkbox, pre-game label
- **`js/database.js`** — stores `gameType: 'chess960'` and the starting FEN

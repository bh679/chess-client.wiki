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

## Multiplayer Chess960

In multiplayer mode, the Chess960 position is generated **server-side** (in `rooms.js`) and sent to both clients via the `game_start` WebSocket message. This ensures both players see the same randomized layout.

- **Server generates FEN** — `rooms.js: generateChess960FEN()` uses the same algorithm as the client
- **Both players receive identical FEN** — sent via `game_start` payload with `chess960: true`
- **Client loads server FEN** — `game.newGame(chess960, fen)` accepts an optional FEN parameter; when provided (multiplayer), it loads the server's FEN directly instead of generating a new one
- **Rematch** — generates a fresh Chess960 position server-side for each rematch

### Screenshots

![Player 1 (White) - Chess960 multiplayer](images/chess960-mp-fix-p1.png)

Player 1 sees a randomized back rank from white's perspective.

![Player 2 (Black) - Chess960 multiplayer](images/chess960-mp-fix-p2.png)

Player 2 sees the same position from black's perspective (board flipped).

## Integration

- **`js/game.js`** — `_generateChess960FEN()`, `newGame(chess960, fen)` — accepts optional server FEN for multiplayer
- **`js/app.js`** — game type toggle, settings checkbox, `startMultiplayerGame()` passes chess960 flag and FEN
- **`js/database.js`** — stores `gameType: 'chess960'` and the starting FEN
- **`rooms.js`** (server) — `generateChess960FEN()`, creates Chess960 rooms, sends FEN to both players

[[Home]] · [[Features]] · Game Rules Engine

# Feature: Game Rules Engine

**Status:** Implemented | **Module:** `js/game.js`, `js/chess.js` | **Category:** Core Gameplay

## Overview

Complete chess rules implementation handling move validation, game state tracking, check/checkmate/stalemate detection, draw conditions, and FEN/PGN support. Built on a PEG-generated parser in `chess.js`, wrapped by `game.js` for application-level state management.

## User-Facing Behaviour

- All standard chess rules enforced — only legal moves are permitted
- Check announced via status bar ("Check!") and king square highlighted red
- Checkmate detected and game ended automatically
- Stalemate detected and game drawn
- Draw by insufficient material (K vs K, K+B vs K, K+N vs K)
- Draw by threefold repetition
- Draw by fifty-move rule
- Captured pieces tracked and displayed per player
- Material advantage calculated and shown as a badge

## Technical Details

### File: `js/chess.js`

Third-party rules engine (PEG-generated) providing:

| Method | Purpose |
|--------|---------|
| `Chess(fen?)` | Constructor — initialise from FEN or default position |
| `move(san)` / `move({from, to, promotion})` | Execute a move (returns null if illegal) |
| `moves({square?, verbose?})` | List legal moves, optionally from a specific square |
| `fen()` | Export current position as FEN string |
| `pgn()` | Export game as PGN string |
| `in_check()` | Is the current side in check? |
| `in_checkmate()` | Is the current side in checkmate? |
| `in_stalemate()` | Is it stalemate? |
| `in_draw()` | Is the game drawn? (insufficient material, 50-move, threefold) |
| `game_over()` | Is the game over by any means? |
| `turn()` | Current side to move (`'w'` or `'b'`) |
| `board()` | 8×8 array of piece objects |
| `load(fen)` | Load a position from FEN |
| `undo()` | Take back last move |

### File: `js/game.js`

**Class:** `Game` — application wrapper around `chess.js`

| Method | Purpose |
|--------|---------|
| `constructor()` | Creates a new chess.js instance |
| `newGame(options)` | Start new game, optionally as Chess960 |
| `move(from, to, promotion)` | Attempt a move, returns move object or null |
| `getLegalMoves(square)` | Get legal destinations for a piece |
| `getPosition()` | Get current board as piece objects |
| `getStatus()` | Returns human-readable status string |
| `isGameOver()` | Check if game has ended |
| `getResult()` | Returns result string (`'1-0'`, `'0-1'`, `'1/2-1/2'`) |
| `getResultReason()` | Returns reason (checkmate, stalemate, etc.) |
| `getCapturedPieces()` | Returns captured pieces grouped by colour |
| `getMaterialAdvantage()` | Returns numeric material difference |
| `generateChess960()` | Generates a valid Chess960 starting FEN |

### Chess960 Generation

The `generateChess960()` method produces a random back rank satisfying:
1. Bishops on opposite-coloured squares
2. King between the two rooks
3. All eight unique pieces placed

Standard piece values for material: P=1, N=3, B=3, R=5, Q=9.

## Integration

- **`js/board.js`** — queries legal moves for highlighting, executes moves
- **`js/app.js`** — checks game status after each move, handles game-over conditions
- **`js/ai.js`** — receives FEN from game state for engine analysis
- **`js/database.js`** — receives move SAN and FEN for persistence
- **`js/timer.js`** — game-over triggers timer stop

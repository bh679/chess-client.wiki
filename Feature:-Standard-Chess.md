[[Home]] · [[Features]] · Standard Chess

# Feature: Standard Chess

**Status:** Implemented | **Module:** `js/game.js`, `js/app.js` | **Category:** Game Modes

## Overview

Standard chess mode with the traditional starting position. This is the default game mode.

## User-Facing Behaviour

- Default mode on app load
- Standard starting position: `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1`
- All standard chess rules apply (castling, en passant, promotion, etc.)
- Game type label shows "Standard" in the status row
- Label is clickable pre-game to toggle to Chess960

## Technical Details

When a new game starts, `game.js` initialises a fresh `Chess()` instance with the default FEN. The game type is tracked in `app.js` and stored in game metadata as `gameType: 'standard'`.

### Game Type Label

The `.game-type-label` element displays the current mode. Before the first move, clicking it toggles between Standard and Chess960. After the game starts, the label becomes read-only.

## Integration

- **`js/game.js`** — `newGame()` with no Chess960 flag produces standard position
- **`js/app.js`** — manages game type state, renders label
- **`js/database.js`** — stores `gameType: 'standard'` in game metadata

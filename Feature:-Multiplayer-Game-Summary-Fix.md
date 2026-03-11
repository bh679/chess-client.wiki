[[Home]] · [[Features]] · Multiplayer Game Summary Fix

# Feature: Multiplayer Game Summary Fix

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Analysis / Bug Fix

## Overview

Fixes a crash in `buildMultiplayerGameRecord` where replaying moves using SAN strings (from `chess.history()`) failed for Chess960 games and other multiplayer variants, causing the post-game summary to show blank or throw an unhandled exception. The fix switches to coordinate-based replay using `{ from, to, promotion }` move objects, which are unambiguous regardless of starting position.

## User-Facing Behaviour

- Post-game summary now correctly appears after multiplayer games (including Chess960)
- Game summary no longer crashes or shows blank results after online matches
- If reconstruction still fails for any edge case, the summary degrades gracefully to a partial record rather than an unhandled exception

## Technical Details

### File: `js/app.js`

| Function | Change |
|---|---|
| `buildMultiplayerGameRecord` | Uses `chess.history({ verbose: true })` to get move objects; replays via `{ from, to, promotion }` coordinates instead of SAN strings |
| Call site (~line 3269) | Wrapped in try-catch so any unexpected exception doesn't silently kill the game-end handler |

**Root cause:** `chess.history()` returns SAN strings which chess.js may reject during replay if the board state diverges (e.g. Chess960 castling notation differences). Coordinate-based moves are unambiguous and always accepted.

## Integration

- Interacts with `js/post-game-summary.js` — game record is passed to the summary modal
- Interacts with `js/analysis.js` — reconstructed positions are used for move classification

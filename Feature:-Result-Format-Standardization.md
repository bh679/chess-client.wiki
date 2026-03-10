[[Home]] · [[Features]] · Result Format Standardization

# Feature: Result Format Standardization

**Status:** Implemented | **Module:** `js/app.js`, `js/post-game-summary.js`, `js/replay.js`, `js/profile.js` | **Category:** Bug Fix / Refactor

## Overview

Standardized all game result values across the client to use chess notation (`'1-0'`, `'0-1'`, `'1/2-1/2'`) instead of word format (`'white'`, `'black'`, `'draw'`). This fixed a bug where the post-game summary modal showed the wrong winner for multiplayer timeout games.

## User-Facing Behaviour

- Post-game summary modal now correctly shows "White wins" or "Black wins" for all game end conditions (checkmate, timeout, resignation)
- Status bar text matches the modal header
- Game Review replay header shows the correct result
- Profile game history displays correct Win/Loss/Draw labels

## Technical Details

### File: `js/app.js`

| Function | Change |
|----------|--------|
| `getGameResult()` | Returns `'1-0'`/`'0-1'`/`'1/2-1/2'` instead of `'white'`/`'black'`/`'draw'` |
| `timer.onTimeout` | Stores `'0-1'`/`'1-0'` instead of word format |
| `formatReplayResult()` | Checks `'1/2-1/2'` and `'1-0'` instead of `'draw'` and `'white'` |

### File: `js/post-game-summary.js`

| Function | Change |
|----------|--------|
| `_renderResult()` | Checks `'1-0'`/`'1/2-1/2'` instead of `'white'`/`'draw'` to determine winner display text |

### File: `js/replay.js`

| Function | Change |
|----------|--------|
| `_formatResult()` | Same pattern as post-game-summary — checks chess notation |

### File: `js/profile.js`

| Function | Change |
|----------|--------|
| `_loadGames()` | Simplified to chess notation only — removed dual-format checks for backward compatibility |

## Screenshots

![White wins by checkmate (Scholar's Mate)](images/result-format-white-wins.png)

Post-game summary correctly showing "Checkmate! White wins" after Scholar's Mate.

![Black wins by checkmate (Fool's Mate)](images/result-format-black-wins.png)

Post-game summary correctly showing "Checkmate! Black wins" after Fool's Mate.

## Integration

- **chess-api** — the server already used chess notation for multiplayer results; the companion API change (see chess-api wiki) standardized DB queries and added a migration for old records
- **WebSocket multiplayer** — `buildMultiplayerGameRecord()` passes server results through unchanged (already chess notation)
- **Local games** — `getGameResult()` and `timer.onTimeout` now produce chess notation, matching the server format

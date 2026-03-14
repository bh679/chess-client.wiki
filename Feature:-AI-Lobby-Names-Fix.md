[[Home]] · [[Features]] · AI Lobby Names Fix

# Feature: AI Lobby Names Fix

**Status:** Implemented | **Module:** `js/game-controller.js`, `js/multiplayer-ui.js` | **Category:** AI System

## Overview

Fixes three bugs in the AI game lobby that were especially visible after leaving a multiplayer game: stale player names (including "You" showing on the AI side), missing board flip when playing as Black, and a "Ready" button that had no meaning in single-player context.

## User-Facing Behaviour

- When starting a game as Black vs AI, the board now flips automatically so the user's pieces are always at the bottom — matching multiplayer behaviour
- Engine name (e.g. "Stockfish 17.1") appears in the player bar immediately when the new game screen opens, before the WASM engine finishes loading — previous multiplayer names ("You"/"Opponent") no longer bleed through
- The lobby "Ready" button shows "Start" when an AI game is being set up

## Technical Details

### File: `js/game-controller.js`

| Change | Detail |
|--------|--------|
| `aiCfg`/`wIsAI`/`bIsAI` moved before board flip | These are needed to compute `userIsBlack` before calling `setFlipped()` |
| Board flip logic | `const userIsBlack = wIsAI && !bIsAI` → `setFlipped(userIsBlack)` replaces unconditional `setFlipped(false)` |
| Names set before `await configure()` | Uses `getEngineInfo(engineId).name` from registry (available without loading); after the await, names are updated to the precise loaded engine name |
| `multiplayer-opponent` class cleared | Removed from both player name elements at the start of `startNewGame()` |
| `setAIMode(true/false)` calls | `true` at start of `startNewGame()`; `false` at start of `startMultiplayerGame()` |

### File: `js/multiplayer-ui.js`

| Change | Detail |
|--------|--------|
| `_aiMode` field | Added to constructor, defaults to `false` |
| `setAIMode(enabled)` | Public setter called by `game-controller.js` |
| `_renderLobbyPanel()` | Ready button text: if `_aiMode` → "Start"; else if `_myReady` → "Not Ready"; else → "Ready" |

## Integration

- `game-controller.js` calls `this._mpUI.setAIMode(true)` before `hideLobbyPanel()` in `startNewGame()`, and `setAIMode(false)` at the top of `startMultiplayerGame()`
- `getEngineInfo()` callback (from `engines/registry.js`) used for immediate name display before engine loads

[[Home]] · [[Features]] · Hard Reset

# Hard Reset

**Version:** 1.93.0000
**PR:** [#177](https://github.com/bh679/chess-client/pull/177)

## Overview

When exiting a game from the multiplayer lobby, the camera feed stayed on and the board didn't reset. This feature adds a consolidated cleanup system that fully resets all transient application state.

## Functions

### `stopAllVideo()`
Stops all video subsystems: WebRTC peer connection, camera tracks, KingCam, VideoBoard, SplitCam, SplitCamH. Sets `videoActive = false` and `activeCamMode = 'none'`.

### `resetState()`
Full cleanup of all transient state without starting a new game. Calls `stopAllVideo()` and additionally resets:
- Shared review state
- Multiplayer connection (resign/cancel + disconnect + clear reconnect timers)
- Timers and lobby polling
- Multiplayer UI (game controls, lobby panel, modal)
- Board rendering (removes stale video overlays)

**Preserves:** settings, account details, username cache.

### `hardReset()`
Calls `resetState()` then `startNewGame()` to return to a fresh local game.

## Usage

| Call site | Function | Behavior |
|-----------|----------|----------|
| New Game button (MP active) | `resetState()` | Cleanup → show New Game menu |
| New Game menu exit | `hardReset()` | Cleanup → start fresh local game |
| End Call button | `stopAllVideo()` | Stop video only, game continues |
| Opponent video ended | `stopAllVideo()` | Stop video only, game continues |

## What gets reset

| Category | Reset? |
|----------|--------|
| Board / game state | ✅ |
| Network (WebSocket) | ✅ |
| Video (WebRTC, camera) | ✅ |
| Auto-reconnection timers | ✅ |
| Shared review state | ✅ |
| UI (lobby, game controls) | ✅ |
| Settings / preferences | ❌ preserved |
| Account / auth | ❌ preserved |
| Username cache | ❌ preserved |

## Files Changed

- `chess-client/js/app.js` — added `stopAllVideo()`, `resetState()`, `hardReset()`; refactored 4 call sites

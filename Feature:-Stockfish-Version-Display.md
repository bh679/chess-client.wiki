[[Home]] · [[Features]] · Stockfish Version Display

# Feature: Stockfish Version Display

**Status:** Implemented | **Module:** `js/ai.js`, `js/app.js` | **Category:** AI System

## Overview

Displays the real Stockfish engine name and version (e.g. "Stockfish 17.1 Lite WASM") in the player info bar, parsed dynamically from the UCI handshake instead of using a hardcoded "Stockfish" label.

## User-Facing Behaviour

- When AI is enabled for a side, the player bar shows the full engine name reported by the Stockfish WASM binary (e.g. "Stockfish 17.1 Lite WASM")
- The engine name appears alongside the ELO rating and timer
- Game database records include the full engine name with ELO (e.g. "Stockfish 17.1 Lite WASM 1500")
- If the engine fails to report its name, falls back to "Stockfish"

## Technical Details

### File: `js/ai.js`

| Member | Purpose |
|--------|---------|
| `_engineName` | Stores the engine name parsed from UCI `id name` response (default: `'Stockfish'`) |
| `getEngineName()` | Returns the parsed engine name |
| `init()` onmessage handler | Parses `id name <value>` lines during UCI handshake |

During UCI initialization, the engine sends `id name Stockfish 17.1 Lite WASM` before `uciok`. The `onmessage` handler captures lines starting with `id name ` and stores the remainder as the engine name.

### File: `js/app.js`

The `startNewGame()` function uses `ai.getEngineName()` instead of the hardcoded string `'Stockfish'` for:
- Player name display in the info bar
- Game database record names

## Configuration

No user-facing configuration. The engine name is automatically detected.

## Integration

- **[[Feature: AI Opponents]]** — uses the same AI module; engine name is set during `ai.init()`
- **[[Feature: Player Configuration]]** — player bar displays the dynamic engine name for AI sides
- **[[Feature: Local Storage]]** / **[[Feature: Server Sync]]** — game records include the full engine name
- **[[AI Engine Selection]]** — this feature provides the foundation; AI Engine Selection would extend it for multiple engines

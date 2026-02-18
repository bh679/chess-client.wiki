[[Home]] · [[Roadmap]] · Stockfish Version Display

**Status:** Planned | **Priority:** Low | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Display which version of Stockfish is being used in the UI, and store engine info in game metadata for replays.

## Workflow
1. On app startup, the AI module initializes Stockfish and extracts the version string from the UCI handshake
2. The engine version (e.g., "Stockfish 17.1") is displayed in the player info area next to the AI name
3. When a game is created, the engine version is stored in game metadata
4. In the replay viewer, the engine version is shown alongside the AI player info

## Repos Affected
- `bh679/Chess` — version extraction, UI display, metadata storage

## Implementation Approach

### 1. Extract version from UCI response in `js/ai.js`
During `init()`, the AI module sends the `uci` command and receives lines like:
```
id name Stockfish 17.1
id author T. Romstad, M. Costalba, J. Kiiski, G. Linscott
uciok
```

Parse the `id name` line to extract the engine name and version:
- Add a `_engineName` property to the `AI` class
- In the `uci` response handler, capture `id name <value>` and store it
- Expose via `getEngineName()` method

### 2. Display in player info (`js/app.js`)
- When AI is enabled for a side, show the engine name in the player bar
- Replace the hardcoded "AI" or "Stockfish" label with the dynamic `ai.getEngineName()`
- Format: "Stockfish 17.1 (1500)" showing name + ELO

### 3. Store in game metadata
- Pass `engineName` to `database.createGame()` in the metadata
- No server schema changes needed — the engine name can be stored in the existing `white_name` / `black_name` fields (which already store "Stockfish 17 (1500)")
- For replay display, the name is already in the game data

### 4. Relationship to AI Engine Selection
This feature is a subset of [[AI Engine Selection]]. If AI Engine Selection is built first, this is automatically covered. If this is built first, it provides the foundation (version extraction) that AI Engine Selection extends.

## Dependencies
- None — the Stockfish WASM engine is already present and working
- Related: [[AI Engine Selection]] — superset feature

## Files Likely Affected

### Chess (client)
- `js/ai.js` — parse `id name` from UCI response, add `getEngineName()` method
- `js/app.js` — display engine name in player info bar, pass to game metadata

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (parse UCI id name, display in player bar)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_This is a small, self-contained feature. If [[AI Engine Selection]] is prioritized instead, this feature comes for free as part of that work._

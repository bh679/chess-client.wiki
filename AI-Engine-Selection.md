[[Home]] · [[Roadmap]] · AI Engine Selection

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Let users choose between different AI engines and versions when starting a game against the computer.

## Workflow
1. User opens settings or the pre-game inline controls
2. An engine selector appears alongside the AI toggle and ELO slider
3. User picks an engine (e.g., Stockfish 17.1, Torch 4)
4. The selected engine is used for that game
5. Engine preference is remembered in localStorage for next time
6. Game metadata stores which engine was used (shown in replay)

## Engines to Support
- **Stockfish 17.1** (current, WASM) — the existing engine
- **Torch 4** — newer neural-network-based engine (future addition)

## Repos Affected
- `bh679/Chess` — engine abstraction layer, selector UI, metadata storage

## Implementation Approach

### 1. Abstract engine interface in `js/ai.js`
Refactor the current `AI` class to support multiple engine backends:

- Define an `Engine` interface contract:
  - `init()` → Promise (load WASM, perform UCI handshake)
  - `configure(elo)` → set strength parameters
  - `requestMove(fen, options)` → Promise<{ from, to, promotion }>
  - `stop()` → cancel current search
  - `newGame()` → reset
  - `getName()` → string (e.g., "Stockfish 17.1")
  - `getVersion()` → string
  - `getEloRange()` → { min, max }
- Extract current Stockfish logic into a `StockfishEngine` class implementing this interface
- Future engines (Torch 4) implement the same interface
- `AI` class becomes a thin wrapper that delegates to the selected engine

### 2. Engine registry
A simple registry mapping engine IDs to their classes:
```js
const ENGINES = {
  'stockfish-17': { name: 'Stockfish 17.1', class: StockfishEngine, eloRange: [200, 3190] },
  // 'torch-4': { name: 'Torch 4', class: Torch4Engine, eloRange: [800, 3500] }
};
```

### 3. UI: Engine selector
- Add a dropdown/selector in the settings panel next to each AI toggle
- In pre-game inline controls: clicking the AI icon area shows engine choice
- Show engine name in the player info bar during games (e.g., "Stockfish 17.1 (1500)")
- Store selected engine ID in localStorage: `chess-engine-white`, `chess-engine-black`

### 4. Game metadata
- Pass engine ID when creating a game via `database.createGame()`
- Store in game metadata so replays show which engine was used
- Display engine name/version in the replay viewer player info

### 5. Stockfish version detection
- Query Stockfish's `uci` command response for the `id name` line to extract version
- Display dynamically rather than hardcoding the version string
- This satisfies [[Stockfish Version Display]] as a subset

## Dependencies
- None — the existing Stockfish WASM is already working
- Related: [[Stockfish Version Display]] — version display is a subset of this feature

## Files Likely Affected

### Chess (client)
- `js/ai.js` — refactor to abstract engine interface, extract StockfishEngine class, add engine registry
- `js/app.js` — engine selector UI in settings and pre-game controls, pass engine to AI
- `index.html` — engine selector dropdown in settings panel
- `js/database.js` — include engine ID in game metadata
- `js/replay.js` — display engine info in replay viewer

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (abstract engine interface, registry pattern)
- [ ] Engine interface contract
- [ ] UI placement (settings panel + pre-game inline)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_The initial version ships with Stockfish 17.1 only — the abstraction layer enables adding Torch 4 later without UI changes. This feature also covers [[Stockfish Version Display]] (dynamic version string from UCI)._

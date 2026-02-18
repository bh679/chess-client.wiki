[[Home]] · [[Roadmap]] · Board Analysis

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Core analysis engine that evaluates chess positions and classifies moves using Stockfish WASM. This is a **data layer only** — it produces structured analysis results but does not handle any UI rendering. The UI is handled by [[Analysis Review]].

## Workflow
1. After a game ends (or during review), the player triggers analysis
2. A dedicated Stockfish Web Worker evaluates each position at configurable depth
3. Each move is classified based on centipawn loss: best, good, inaccuracy, mistake, blunder
4. Centipawn evaluations and best move alternatives are stored for every position
5. Critical moments (where advantage shifted ≥200cp) are identified
6. Structured analysis result is returned for the UI layer to consume

## Repos Affected
- `bh679/Chess` — new analysis module, integration with existing Stockfish WASM

## Implementation Approach

### 1. Create `js/analysis.js` module
A new ES module that exposes an `AnalysisEngine` class:

- **Constructor** — creates a dedicated Stockfish Web Worker (separate from the game AI worker in `ai.js`) so analysis can run without interfering with active games
- **`analyze(moves, startingFen, options)`** — main entry point
  - Takes an array of move objects `[{ san, fen }]` from a completed game
  - `options`: `{ depth: 18, onProgress: callback }`
  - For each position, sends `position fen <fen>` then `go depth <depth>` to the worker
  - Parses the `info` lines for `score cp <value>` and `pv <line>`
  - Waits for `bestmove` before advancing to the next position
  - Calls `onProgress(ply, totalPlies)` after each position completes
  - Returns a structured result object (see below)
- **`stop()`** — cancels in-progress analysis
- **`destroy()`** — terminates the worker

### 2. Analysis result structure
```js
{
  positions: [
    {
      ply: 0,
      fen: "rnbqkbnr/...",
      eval: 0.3,           // centipawn evaluation (from white's perspective)
      bestMove: "e4",      // engine's preferred move
      bestLine: ["e4", "e5", "Nf3"],  // principal variation
      played: null,        // null for starting position
      classification: null // null for starting position
    },
    {
      ply: 1,
      fen: "rnbqkbnr/...",
      eval: 0.2,
      bestMove: "e4",
      bestLine: ["e4", "d5", "exd5"],
      played: "d4",
      classification: "good",  // based on centipawn loss
      cpLoss: 10               // centipawn loss vs best move
    },
    // ...
  ],
  criticalMoments: [5, 12, 28],  // ply numbers where eval swung ≥200cp
  summary: {
    white: { accuracy: 82.5, best: 12, good: 8, inaccuracy: 3, mistake: 1, blunder: 0 },
    black: { accuracy: 76.1, best: 10, good: 7, inaccuracy: 4, mistake: 2, blunder: 1 }
  }
}
```

### 3. Move classification thresholds
Based on centipawn loss (difference between played move eval and best move eval):
- **Best** — 0cp loss (the engine's top choice)
- **Good** — 1–49cp loss
- **Inaccuracy** — 50–99cp loss
- **Mistake** — 100–299cp loss
- **Blunder** — 300+cp loss or missed forced mate

### 4. Accuracy calculation
Average centipawn loss converted to a percentage:
`accuracy = max(0, 100 - (avgCpLoss * 0.5))`

### 5. Modify `js/ai.js`
The existing AI module creates a single Stockfish worker for gameplay. Analysis needs its own worker to avoid conflicts. Two options:
- **Option A (preferred):** `analysis.js` creates its own worker directly from `js/lib/stockfish.js` — fully independent, no changes to `ai.js`
- **Option B:** Extract a shared `StockfishWorker` helper class from `ai.js` that both modules use

Option A is simpler and avoids coupling. The only shared resource is `js/lib/stockfish.js` + `stockfish.wasm`, which can have multiple workers.

### 6. Caching
Store analysis results in localStorage keyed by game server ID:
- Key: `chess-analysis-<serverId>`
- Value: compressed JSON of the analysis result
- Eviction: LRU with a max of 20 cached analyses

## Dependencies
- Stockfish WASM (already available via `js/lib/stockfish.js`) | **Status:** Done | **Page exists:** No (built-in)

## Files Likely Affected

### Chess (client)
- New `js/analysis.js` — core analysis engine module (AnalysisEngine class)
- `js/lib/stockfish.js` — no changes needed (reused by a second worker)
- `index.html` — no changes needed (analysis.js imported by consuming modules, not index.html)

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (dedicated worker, independent from ai.js)
- [ ] Move classification thresholds (0/50/100/300cp)
- [ ] Analysis result data structure
- [ ] Caching strategy (localStorage, LRU 20)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_This is a data-only module. The UI for displaying analysis results is covered by [[Analysis Review]]. The [[Post-Game Summary]] and [[Evaluation Bar]] features also consume this module's output._

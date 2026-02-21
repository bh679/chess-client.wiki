[[Home]] · [[Features]] · AI Engine Selection

# Feature: AI Engine Selection

**Status:** Implemented | **Module:** `js/engines/`, `js/ai.js`, `js/app.js` | **Category:** AI System

## Overview

Per-side AI engine selection allowing white and black to use different chess engines. Four engines are available: Stockfish 17.1 (strongest), Fairy-Stockfish (variant-capable), Lozza 9 (lightweight), and Random Mover (random legal moves). Engines are lazy-loaded — no WASM is fetched until an engine is selected.

## User-Facing Behaviour

- **Settings panel** — each AI side has an engine dropdown showing all 4 engines with icons
- **Inline engine switcher** — clicking an AI player's name on the player bar shows a dropdown to switch engines mid-session
- **ELO slider** — adapts range per engine (Stockfish 100-3200, Fairy-Stockfish 500-2850, Lozza 500-2200, Random fixed 100)
- **Player bar** — shows engine-specific name and icon (🐟 Stockfish, 🧚 Fairy-Stockfish, ⚡ Lozza, 🎲 Random)
- **Persistence** — engine selections saved to localStorage and restored on reload
- **AI vs AI** — supports cross-engine matchups (e.g. Lozza vs Stockfish)

## Available Engines

| Engine | Icon | ELO Range | Size | Technology |
|--------|------|-----------|------|------------|
| Stockfish 17.1 Lite | 🐟 | 100-3200 | 7 MB | WASM + Web Worker (UCI) |
| Fairy-Stockfish | 🧚 | 500-2850 | 1.7 MB | WASM + Emscripten pthreads |
| Lozza 9 | ⚡ | 500-2200 | 100 KB | Pure JavaScript + Web Worker (UCI) |
| Random Mover | 🎲 | 100 (fixed) | 0 KB | Pure JavaScript (no Worker) |

## Technical Details

### Architecture

```
Engine (base class)
├── UciEngine (Web Worker + UCI protocol)
│   ├── StockfishEngine
│   └── LozzaEngine
├── FairyStockfishEngine (Emscripten pthreads module)
└── RandomEngine (pure JS, no Worker)
```

### File: `js/engines/engine.js`

Abstract base class defining the engine interface: `init()`, `requestMove()`, `stop()`, `newGame()`, `destroy()`, `getEngineName()`, `isReady()`, `isThinking()`, `getEloRange()`.

### File: `js/engines/uci-engine.js`

Shared UCI protocol handling for Web Worker-based engines. Manages the Worker lifecycle, UCI handshake (`uci`/`uciok`/`isready`/`readyok`), strength configuration (`UCI_LimitStrength`, `UCI_Elo`), and move parsing.

### File: `js/engines/registry.js`

Engine registry with metadata (name, icon, ELO range, description) and lazy loading via dynamic `import()`. Exports `getEngineInfo()`, `getAllEngines()`, `createEngine()`.

### File: `js/engines/fairy-stockfish-engine.js`

Special adapter for Fairy-Stockfish which uses the Emscripten pthreads model (SharedArrayBuffer) instead of a simple Web Worker. Loaded via `<script>` tag, communicates via `addMessageListener()`/`postMessage()` API.

### File: `js/ai.js`

Rewritten as a per-side engine coordinator. Each side (white/black) can have a different engine instance. `configure()` handles lazy loading, engine switching, and cleanup. `getEngineName(turn)` returns the per-side engine name.

## Screenshots

![Engine settings panel](images/engine-02-settings.png)
![AI vs AI with different engines](images/engine-07-ai-vs-ai.png)

[[Home]] · [[Features]] · AI Opponents

# Feature: AI Opponents

**Status:** Implemented | **Module:** `js/ai.js` | **Category:** AI System

## Overview

Configurable AI opponents powered by Stockfish WASM running in a Web Worker. Each side (white/black) can independently be set to AI or human, with individual ELO strength ratings.

## User-Facing Behaviour

- Toggle AI on/off for each side independently via player icon (🤖/👤) or settings
- ELO slider per side: 100–3200 rating range
- AI "thinks" indicator shown in status bar ("AI thinking...")
- AI moves execute automatically after a brief computation
- AI respects time controls — adjusts search depth based on remaining clock time
- Pre-game: if AI plays white, a "Start" button appears to defer AI's first move

## Technical Details

### File: `js/ai.js`

**Class:** `AI`

| Method | Purpose |
|--------|---------|
| `constructor()` | Initialises Stockfish Web Worker |
| `init()` | Sends UCI handshake, configures engine |
| `setEnabled(side, enabled)` | Toggle AI for white or black |
| `setElo(side, elo)` | Set ELO strength for a side |
| `isEnabled(side)` | Check if AI is active for a side |
| `think(fen, timeWhite, timeBlack, increment)` | Request best move for current position |
| `stop()` | Abort current search |

### ELO → Engine Parameter Mapping

The AI uses two different modes depending on the requested ELO:

**Weak play (ELO < 1320):**
- Uses `setoption name Skill Level value <0-6>`
- Limits search depth proportionally
- Skill Level mapping: `Math.floor((elo - 100) / (1320 - 100) * 7)`

**Strong play (ELO ≥ 1320):**
- Uses `setoption name UCI_LimitStrength value true`
- Uses `setoption name UCI_Elo value <elo>`
- Engine self-limits to approximate the requested strength

### Time-Aware Search

When time controls are active, the AI sends time information to Stockfish:
```
go wtime <ms> btime <ms> winc <ms> binc <ms>
```

When no time control is set, a fixed depth search is used:
```
go depth <calculated_depth>
```

### Web Worker Architecture

Stockfish runs in a dedicated Web Worker (`js/lib/stockfish.js`) to avoid blocking the UI thread. Communication uses `postMessage` with UCI text commands and responses.

### UCI Protocol Flow

```
→ uci
← id name Stockfish 17.1
← uciok
→ setoption name Threads value 1
→ setoption name Hash value 16
→ isready
← readyok
→ position fen <fen>
→ go wtime ... btime ...
← info depth 12 score cp 35 ...
← bestmove e2e4
```

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| White AI enabled | Off | Runtime state |
| Black AI enabled | On | Runtime state |
| White ELO | 1500 | `localStorage['chess-ai-elo-white']` |
| Black ELO | 1500 | `localStorage['chess-ai-elo-black']` |

## Integration

- **`js/app.js`** — manages AI turn flow, calls `think()` after opponent moves
- **`js/board.js`** — executes AI moves via `executeAIMove()`
- **`js/game.js`** — provides FEN position for engine input
- **`js/timer.js`** — provides remaining time for time-aware search
- **`js/lib/stockfish.js`** — Stockfish WASM binary and Web Worker wrapper

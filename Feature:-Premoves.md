[[Home]] · [[Features]] · Premoves

# Feature: Premoves

**Status:** Implemented | **Module:** `js/board.js`, `js/app.js` | **Category:** Core Gameplay

## Overview

Premoves let the player queue a move during the opponent's turn. When the opponent finishes, the premove executes instantly if legal, or is silently discarded if not. This is a standard feature in competitive chess platforms. Gated behind a settings toggle (default OFF).

## User-Facing Behaviour

- **Enable in settings** — check the "Premoves" checkbox in the settings panel
- **Queue a premove** — during the opponent's turn, click one of your pieces then click a target square (or drag-to-drop)
- **Visual highlights** — queued premove shows blue-purple highlights on the from and to squares
- **Auto-execution** — when your turn begins, the premove fires instantly if the move is legal
- **Silent discard** — if the premove becomes illegal (piece captured, path blocked), it is quietly removed
- **Single premove** — only one premove at a time; new premove replaces the old one
- **Cancel** — press Escape, click an empty square, or start a new game
- **Auto-queen** — promotion premoves default to queen (no modal)

## Technical Details

### File: `js/board.js`

| Method | Purpose |
|--------|---------|
| `setPremovesEnabled(enabled)` | Toggle from settings |
| `setPremove(from, to)` | Store premove, apply CSS highlights |
| `clearPremove()` | Remove premove and highlights |
| `getPremove()` | Return current premove for app.js |
| `executePremove()` | Validate against current position, execute if legal |
| `_handlePremoveClick(square)` | Handle click-to-premove during opponent's turn |
| `_selectSquareForPremove(square)` | Select piece without showing legal move dots |
| `_renderPremoveHighlights()` | Apply `.premove-from`/`.premove-to` CSS classes |

### File: `js/app.js`

- **Move callback hook** — after opponent moves, checks for queued premove and executes with 50ms delay (so the opponent's move renders first)
- **Settings wiring** — `#premoves-toggle` checkbox, persisted in `localStorage` as `chess-premoves`
- **Cancellation** — premove cleared on Escape key, new game, game over, and setting disable

### File: `css/style.css`

Blue-purple highlights for light (`.premove-from`: `#b3b8e8`) and dark (`.premove-to`: `#7a80c0`) squares, distinct from yellow last-move and selection highlights.

## Screenshots

![Premove queued with blue-purple highlights](images/premoves-queued.png)

d2 and d4 show blue-purple premove highlights while it is still black's turn (AI thinking).

![Premove executed after AI moves](images/premoves-executed.png)

After the AI moved, the premove d2-d4 auto-executed. Both pawns advanced.

![Settings panel with Premoves toggle](images/premoves-settings.png)

The Premoves checkbox in the settings panel, default OFF.

## Configuration

| Setting | Default | Storage | Key |
|---------|---------|---------|-----|
| Premoves enabled | OFF | localStorage | `chess-premoves` |

## Integration

- **AI system** — premove input activates when `ai.isAITurn()` returns true
- **Timer** — premove execution triggers timer switch as normal
- **Arrow overlay** — arrow annotations are cleared on move execution (including premoves)
- **Game database** — premove-executed moves are recorded to the database like any normal move

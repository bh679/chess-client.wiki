[[Home]] · [[Features]] · Live Move Review

# Feature: Live Move Review

**Status:** Implemented | **Module:** `js/app.js`, `css/style.css`, `index.html` | **Category:** Core Gameplay

## Overview

Adds a persistent move bar below the chess board during live games, allowing players to review past moves without abandoning the game. The bar is always visible — faded when no game is active, active during play.

## User-Facing Behaviour

- A move bar with 4 navigation buttons (|<, <, >, >|) is always visible below the board
- Before a game starts (or after game over), the bar is faded at ~35% opacity
- After the first move, the bar becomes active with the move list populating in real-time
- Back buttons (|<, <) are enabled when moves exist; forward buttons (>, >|) are greyed when at the latest move
- Clicking back enters **review mode**: amber border around the board, board becomes non-interactive
- Clicking forward to the latest move (or >|) automatically exits review mode
- Clicking on any move in the move list jumps directly to that position
- Keyboard shortcuts: Left/Right arrows, Home, End, Escape
- In multiplayer, opponent moves are buffered during review and applied on exit

## Technical Details

### File: `js/app.js`

| Function | Purpose |
|---|---|
| `enterLiveReview(targetPly)` | Saves game state via PGN, builds move array, disables board, enters review at target ply |
| `exitLiveReview()` | Restores PGN, applies buffered moves, re-enables board, resumes AI/multiplayer |
| `liveReviewGoToMove(ply)` | Loads FEN for given ply, updates board, highlights move in bar |
| `activateLiveMoveBar()` | Removes `.faded` class — bar becomes interactive |
| `fadeLiveMoveBar()` | Adds `.faded` class — bar fades to 35% opacity |
| `resetLiveMoveBar()` | Fades bar and clears move list (used on new game) |
| `appendLiveMove(san, side, plyIndex)` | Appends a move span to the move list, wires click handler |
| `updateLiveMoveBarButtons()` | Enables/disables buttons based on review state and move count |
| `highlightLiveMoveBarPly(ply)` | Highlights the active move and scrolls it into view |

### State Variables

| Variable | Type | Purpose |
|---|---|---|
| `isLiveReview` | boolean | Whether the player is currently reviewing past moves |
| `liveReviewMoves` | array | Move details: `{ san, fen, from, to, side }` |
| `liveReviewPly` | number | Current ply being viewed (-1 = starting position) |
| `liveReviewStartingFen` | string | FEN before any moves were made |
| `liveReviewSavedPgn` | string | Full PGN for state restoration on exit |
| `liveReviewPendingMoves` | array | Buffered opponent moves during multiplayer review |

### File: `css/style.css`

- `.live-move-bar` — flexbox container below the board
- `.live-move-bar.faded` — 35% opacity, `pointer-events: none`
- `.live-move-btn:disabled` — 30% opacity, `pointer-events: none`
- `.live-review-border` — amber border on the board during review
- `.status.live-review` — amber status text colour

## Screenshots

![Faded move bar before game starts](images/live-move-review-faded.png)

Move bar visible at low opacity before a game starts.

![Active move bar during a game](images/live-move-review-active.png)

Full-opacity bar showing `1. e4 f5` with back buttons enabled, forward buttons greyed.

![Review mode with amber border](images/live-move-review-review.png)

Reviewing move 1. e4 — amber border, highlighted move, all buttons active.

## Integration

- **Board (`board.js`)** — `setInteractive(false)` during review, `render()` on each navigation
- **Timer (`timer.js`)** — clocks continue during review; timeout exits review automatically
- **AI (`ai.js`)** — stopped during review, retriggered on exit
- **Multiplayer (`multiplayer.js`)** — opponent moves buffered via scratch `Chess` instance, applied on exit
- **Replay (`replay.js`)** — live move bar hidden/faded during post-game replay mode (separate controls)

[[Home]] · [[Features]] · AI vs AI

# Feature: AI vs AI

**Status:** Implemented | **Module:** `js/ai.js`, `js/app.js` | **Category:** AI System

## Overview

Watch two AI opponents play each other by enabling AI for both white and black sides. Each side can have a different ELO rating, enabling strength comparison.

## User-Facing Behaviour

- Enable AI for both white and black via player icons or settings
- Set different ELO ratings per side (e.g., 800 vs 2400)
- Click "Start" button to begin the AI-vs-AI game
- Game plays automatically with AI alternating moves
- Player can observe the game unfold in real time
- Time controls apply to both AI players

## Technical Details

When both sides have AI enabled, `app.js` enters a loop:
1. After each move, check if the next side is AI
2. If yes, call `ai.think()` with current position and clock state
3. On receiving `bestmove`, execute the move and repeat

The "Start" button prevents the game from auto-starting — the user must explicitly begin the match. This avoids the game running before the user is ready to watch.

### Timing Between Moves

AI moves are executed immediately after computation. There is no artificial delay between moves, so fast evaluations (low depth) can make games play very quickly.

## Configuration

Both sides' ELO sliders are independent. Typical configurations:
- Even match: both sides at same ELO
- Handicap match: different ELOs (e.g., 1500 vs 800)
- Maximum strength: both at 3200

## Integration

- **`js/ai.js`** — handles move computation for whichever side is active
- **`js/app.js`** — orchestrates the turn loop, manages "Start" button visibility
- **`js/timer.js`** — AI respects time controls for both sides

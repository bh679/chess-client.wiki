[[Home]] · [[Features]] · Combat Animations

# Feature: Combat Animations

**Status:** Implemented | **Module:** `js/combat.js`, `css/combat-enhanced.css` | **Category:** Game Modes

## Overview

Dramatic sprite-based animations triggered when a piece captures another piece. Shows the attacking and defending pieces with emoji-based visual effects.

## User-Facing Behaviour

- When a capture occurs and animations are enabled, a 900ms combat scene plays
- The scene appears between the source and destination squares
- Attacker and defender pieces are shown in a dramatic pose
- Emoji effects accompany the animation (varies by capturing piece type)
- The board state updates after the animation completes

## Technical Details

### File: `js/combat.js`

**Class:** `Combat`

| Method | Purpose |
|--------|---------|
| `constructor()` | Creates combat overlay container |
| `play(attacker, defender, fromSquare, toSquare)` | Triggers combat animation |
| `_getEffects(pieceType)` | Returns emoji effects for the capturing piece type |

### Emoji Effects by Piece

| Piece | Effects |
|-------|---------|
| Pawn | ⚔️ |
| Knight | ⚔️ 💥 |
| Bishop | ✨ ⚔️ |
| Rook | 💢 ⚔️ |
| Queen | ⚡ 💥 ✨ |
| King | 👑 ⚔️ |

### Animation Timing

- Total duration: 900ms
- Scene fades in, effects animate, then scene fades out
- Board move animation deferred until combat completes

### Styling

Defined in `css/combat-enhanced.css`:
- Combat overlay positioned absolutely between the two involved squares
- Effects are animated with CSS keyframes (scale, opacity, rotation)
- Z-index above board pieces but below modals

## Configuration

Combat animations are controlled by the global animations toggle. When animations are disabled (or during timed games where animations auto-disable), captures execute immediately without the combat scene.

## Integration

- **`js/board.js`** — triggers combat on capture moves before updating the board
- **`js/app.js`** — passes animation preference to board
- **`css/combat-enhanced.css`** — all combat scene styling and keyframe animations

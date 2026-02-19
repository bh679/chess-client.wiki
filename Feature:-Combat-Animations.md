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

## Animation Toggle

A checkbox labelled "Animations" in the settings panel controls all animations globally — both move animations and combat animations.

### Behaviour

- **Enabled (default):** move animations play (300ms CSS transform), combat scenes play (900ms) on captures
- **Disabled:** moves and captures execute immediately with no visual animation
- **Auto-disable for timed games:** when a time control is selected, animations are automatically disabled and the checkbox unchecked to reduce per-move overhead. Starting an untimed game restores the user's preference.

### Technical Details

| Component | File | Detail |
|-----------|------|--------|
| Toggle checkbox | `js/app.js` | `#animations-toggle` element, fires `change` event |
| State storage | `js/board.js` | `_animationsEnabled` instance variable (in-memory, not persisted) |
| Guard check | `js/board.js` | `_animateMove()` returns immediately if `_animationsEnabled` is `false` |
| Auto-disable | `js/app.js` | `startNewGame()` disables animations when a time config is set |

## Configuration

Combat animations are controlled by the global animations toggle described above. When animations are disabled (or during timed games where animations auto-disable), captures execute immediately without the combat scene.

## Integration

- **`js/board.js`** — triggers combat on capture moves before updating the board
- **`js/app.js`** — passes animation preference to board
- **`css/combat-enhanced.css`** — all combat scene styling and keyframe animations

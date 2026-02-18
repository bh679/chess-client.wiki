[[Home]] · [[Features]] · Move Animations

# Feature: Move Animations

**Status:** Implemented | **Module:** `js/board.js` | **Category:** Visual Customisation

## Overview

Smooth CSS-based animations for piece movement and visual feedback for the last move played.

## User-Facing Behaviour

### Piece Movement Animation
- Pieces slide smoothly from source to destination square
- Animation uses CSS `transform: translate()` for hardware acceleration
- Duration is brief (approximately 150–200ms)
- During drag, a floating piece clone follows the cursor with a drop shadow

### Last Move Highlighting
- After each move, both the source and destination squares are highlighted
- Light squares: yellow tint (`#f7f18d`)
- Dark squares: darker yellow (`#cbc34d`)
- Highlighting persists until the next move is played

### Auto-Disable for Timed Games
- When a time control is active, animations automatically disable
- This reduces UI overhead during fast-paced games
- Can be re-enabled manually via settings

## Technical Details

### Animation Method

```javascript
_animateMove(from, to, callback) {
  // Calculate pixel offset between squares
  // Apply CSS transform translate
  // On transitionend, remove transform and update board
}
```

The animation:
1. Creates a temporary CSS transform on the piece element
2. Translates it from the source to destination position
3. On `transitionend`, removes the transform and places the piece in its new square
4. Calls the completion callback

### Drag Animation

During drag:
1. A `.piece-dragging` element is appended to `<body>` at `position: fixed`
2. Follows `mousemove`/`touchmove` coordinates
3. Has a `drop-shadow(0 4px 8px rgba(0,0,0,0.4))` filter
4. Z-index: 1000 (above all board elements)
5. Removed on `mouseup`/`touchend`

### Ghost Piece

While dragging, the original piece on the source square becomes semi-transparent (`.piece.ghost` with `opacity: 0.3`) to show where the piece came from.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Animations enabled | On | `localStorage['chess-animations']` |
| Auto-disable for timed games | On | Hardcoded behaviour |

## Integration

- **`js/board.js`** — implements all animation logic
- **`js/app.js`** — passes animation preference, auto-disables for timed games
- **`css/style.css`** — `.piece-dragging`, `.ghost`, `.last-move` styles

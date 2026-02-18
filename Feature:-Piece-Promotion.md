[[Home]] · [[Features]] · Piece Promotion

# Feature: Piece Promotion

**Status:** Implemented | **Module:** `js/board.js` | **Category:** Core Gameplay

## Overview

When a pawn reaches the opposite back rank, a modal dialog appears letting the player choose which piece to promote to: Queen, Rook, Bishop, or Knight.

## User-Facing Behaviour

- Pawn reaches the 8th rank (or 1st rank for black)
- A fullscreen overlay appears with a semi-transparent background
- Four piece options displayed in a horizontal row
- Click a piece to select it — the pawn is replaced immediately
- The promoted piece matches the player's colour
- Piece images use the currently selected art style

## Technical Details

### Promotion Detection

When a move is attempted, `game.js` checks if it's a pawn reaching the back rank. If a promotion piece isn't specified, `board.js` pauses the move and shows the modal.

### Modal Structure

```html
<div class="promotion-modal">
  <div class="promotion-choices">
    <div class="promotion-piece" data-piece="q"><img src="img/.../wQ.svg"></div>
    <div class="promotion-piece" data-piece="r"><img src="img/.../wR.svg"></div>
    <div class="promotion-piece" data-piece="b"><img src="img/.../wB.svg"></div>
    <div class="promotion-piece" data-piece="n"><img src="img/.../wN.svg"></div>
  </div>
</div>
```

### Styling

- Modal background: `rgba(0, 0, 0, 0.6)` fullscreen overlay
- Piece buttons: 72×72px squares with light background (`#f0d9b5`)
- Hover state: gold background (`#ffd700`)
- Z-index: 2000 (above all other UI elements)

## Integration

- **`js/board.js`** — renders the modal, captures selection, completes the move
- **`js/game.js`** — receives the promotion choice and applies it to the move
- **`js/ai.js`** — AI moves include promotion piece automatically (always queen unless engine selects otherwise)

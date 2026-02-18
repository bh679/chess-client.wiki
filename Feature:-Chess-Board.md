[[Home]] · [[Features]] · Chess Board

# Feature: Chess Board

**Status:** Implemented | **Module:** `js/board.js` | **Category:** Core Gameplay

## Overview

An interactive 8×8 chess board that renders pieces, handles user input via click, drag-and-drop, and touch, highlights legal moves, and animates piece movement.

## User-Facing Behaviour

- Click a piece to select it, then click a destination square to move
- Drag a piece from its square and drop it on a valid destination
- Touch and drag works on mobile devices
- Selected piece is highlighted with a yellow background
- Legal moves shown as small dots on empty squares
- Legal captures shown as rings around enemy pieces
- Last move highlighted with a yellow tint on both source and destination squares
- King in check displayed with a red radial gradient
- Board coordinates (a–h, 1–8) shown on edge squares

## Technical Details

### File: `js/board.js`

**Class:** `Board`

| Method | Purpose |
|--------|---------|
| `constructor(el, game)` | Creates the 8×8 grid, binds event listeners |
| `render(position)` | Renders all pieces from a FEN-derived position object |
| `_handleSquareClick(rank, file)` | Processes click events — select piece or execute move |
| `_handleDragStart(e, rank, file)` | Begins drag with floating piece clone |
| `_handleDragMove(e)` | Updates floating piece position during drag |
| `_handleDragEnd(e)` | Resolves drop target, executes move if legal |
| `_showLegalMoves(square)` | Highlights legal destinations for selected piece |
| `_clearHighlights()` | Removes all highlight classes from squares |
| `_animateMove(from, to, callback)` | CSS translate animation from source to destination |
| `_renderPromotionModal(color, callback)` | Shows piece selection dialog for pawn promotion |
| `executeAIMove(from, to, promotion)` | Entry point for AI-initiated moves |
| `setOrientation(color)` | Flips board perspective (white on bottom or black on bottom) |

### Board Rendering

The board is a CSS Grid (`grid-template: repeat(8, 1fr) / repeat(8, 1fr)`) containing 64 `div.square` elements. Each square is either `.light` (#f0d9b5) or `.dark` (#b58863).

Pieces are rendered as `<img>` elements using the selected art style's SVG/PNG files.

### Input Handling

Three input methods are supported simultaneously:
1. **Click** — `mousedown`/`mouseup` on squares
2. **Drag** — `mousedown` → `mousemove` → `mouseup` with a floating piece clone
3. **Touch** — `touchstart` → `touchmove` → `touchend` mapped to the same drag logic

During drag, a `.piece-dragging` element follows the cursor with a drop shadow filter.

### Board Sizing

```css
.board {
  width: min(90vw, 60vh, 600px);
  height: min(90vw, 60vh, 600px);
}
```

The board scales responsively — it's the smallest of 90% viewport width, 60% viewport height, or 600px.

## Integration

- **`js/game.js`** — Board queries game state for legal moves and executes moves through the game engine
- **`js/app.js`** — Board emits move callbacks that app.js uses to trigger AI, timers, and persistence
- **`js/combat.js`** — Board triggers combat animations on captures when animations are enabled
- **`css/style.css`** — All board styling including square colours, highlights, and responsive sizing

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Board orientation | White on bottom | Runtime state |
| Art style | Classic | `localStorage['chess-art-style']` |
| Animations enabled | On | `localStorage['chess-animations']` |

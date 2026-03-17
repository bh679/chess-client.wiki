[[Home]] · [[Features]] · Chessmaster 3D Piece Rendering

# Feature: Chessmaster 3D Piece Rendering

**Status:** Implemented | **Module:** `css/style.css`, `js/board.js`, `js/settings-controller.js` | **Category:** Visual Customisation

## Overview

When the Chessmaster art style is selected, pieces are rendered at 2× the square size and depth-sorted by row, creating an isometric 3D parallax effect. Pieces closer to the bottom of the screen appear in front of pieces further away, giving the board a classic SNES RPG-style depth.

## User-Facing Behaviour

- Pieces are 2× the size of a square — the top half of each piece overlaps the square above
- Board squares remain fixed size; piece size doesn't affect square layout
- Front pieces (closer to the player) appear on top of back pieces
- Piece movements animate smoothly without z-order artefacts
- Only the Chessmaster style is affected; Classic, Staunton, and Gothic are unchanged

## Technical Details

### File: `css/style.css`

Chessmaster-specific rules are scoped under `[data-piece-style="chessmaster"]` so they have zero impact on other styles.

| Rule | Purpose |
|------|---------|
| `.square { overflow: visible }` | Allows pieces to paint outside their square's bounds |
| `.square[data-row="N"] .piece { z-index: N+1 }` | Z-index 1–8 applied to pieces by visual row (7=bottom=8) |
| `.piece { position: absolute; width/height: 200%; bottom: 0; left: -50% }` | 2× size, anchored at square bottom, horizontally centred |

### File: `js/board.js`

`_buildGrid()` now sets `el.dataset.row = row` on each square. The `row` variable is always 0 (top of screen) → 7 (bottom of screen) regardless of board flip, so z-index ordering is always correct.

### File: `js/settings-controller.js`

`_applyPieceStyle(style)` sets `this._board.container.dataset.pieceStyle = style` whenever the art style changes (picker click or server settings sync). This attribute is what scopes the Chessmaster CSS.

### Animation compatibility

The centering uses `left: -50%` (not `transform: translateX(-50%)`) to avoid conflicts with the animation system, which applies `style.transform = translate(dx, dy)` to move pieces. Z-index is set on `.piece` rather than `.square` so animating pieces (z-index: 100) are not trapped inside a square's stacking context.

### Piece Art Fix

The original Chessmaster SVG files had `wB.svg`/`bB.svg` (bishop filenames) containing rook pixel art, and vice versa. These were corrected as part of this feature.

## Screenshots

![Chessmaster 3D — starting position](images/chessmaster-3d-starting-position.png)

Starting position with Chessmaster style: pieces are 2× square size, white front pieces at rank 1 appear in front of rank 2 pawns.

![Chessmaster 3D — after e2-e4](images/chessmaster-3d-after-move.png)

After 1. e4: the pawn on e4 renders at 2× size with correct depth ordering.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Art Style | Classic | `localStorage` + server |

Select Chessmaster in ⚙ Settings → Art Style.

## Integration

- **`settings-controller.js`** — applies `data-piece-style` attribute on the board container when style is selected or synced from server
- **`board.js`** — supplies `data-row` on each square for CSS z-index targeting
- **`css/style.css`** — all visual logic is CSS-only, scoped to Chessmaster

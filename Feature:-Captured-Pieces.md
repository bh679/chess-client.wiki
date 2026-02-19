[[Home]] · [[Features]] · Captured Pieces

# Feature: Captured Pieces

**Status:** Implemented | **Module:** `js/app.js`, `js/game.js` | **Category:** UI

## Overview

Displays captured pieces for each side in the player bars, sorted by piece value, with a material advantage badge showing the point difference.

## User-Facing Behaviour

- Captured pieces appear in each player's bar as small piece images
- Pieces are sorted by value: queen, rook, bishop, knight, pawn
- Each captured piece slides in with a brief animation (0.3s scale-up)
- A material advantage badge (e.g. `+5`) appears when one side leads in captured material
- Display updates after every move

## Technical Details

### File: `js/game.js`

Tracks captured pieces in the `_captured` object with separate arrays for white and black.

| Member | Purpose |
|--------|---------|
| `_captured` | `{ w: [], b: [] }` — pieces captured BY each colour |
| `getCaptured()` | Public getter returning the captured data |

Pieces are added to the array when `chess.js` reports a capture (`result.captured`).

### File: `js/app.js`

Renders captured pieces and calculates material advantage.

| Constant | Purpose |
|----------|---------|
| `PIECE_ORDER` | Display sort order: `{ q: 0, r: 1, b: 2, n: 3, p: 4 }` |
| `PIECE_VALUES` | Point values: `{ q: 9, r: 5, b: 3, n: 3, p: 1 }` |

| Function | Purpose |
|----------|---------|
| `renderCaptured()` | Sorts captured pieces, renders SVG images, calculates and displays material advantage badge |

The rendered pieces use the current art style's SVG images (e.g. `img/pieces/bQ.svg`). The material advantage badge shows the point difference as `+{value}` in grey text.

### CSS Styling (`css/style.css`)

| Selector | Purpose |
|----------|---------|
| `.captured-pieces` | Flex container in player bar, `min-height: 24px` |
| `.captured-piece` | 22x22px images at 0.9 opacity |
| `.material-advantage` | Grey badge text (`0.8rem`, `font-weight: 600`) |
| `.captured-piece.animating-in` | 0.3s scale-up entrance animation |

## Configuration

No user-configurable settings. Captured pieces always display when pieces are captured.

## Integration

- **`js/game.js`** — provides captured piece data
- **`js/app.js`** — renders display, called after every move and new game
- **`js/board.js`** — art style determines which piece SVGs are used

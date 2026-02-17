**Status:** Idea | **Priority:** Medium

Draw arrows and highlight squares on the board for analysis and planning.

## Features
- **Right-click drag** to draw arrows between squares
- **Right-click** a square to highlight it
- Color options (green, red, yellow, blue) via modifier keys
- Arrows persist until cleared (click or new move)
- Works in both live play and replay/analysis modes

## Implementation Notes
- Canvas overlay on top of the board SVG/DOM
- Arrow rendering: SVG `<line>` or `<path>` elements with arrowheads
- Store arrows as array of `{ from, to, color }` objects
- Clear on left-click or when a move is made

## Files Likely Affected
- New `js/arrows.js` module
- `js/board.js` — add right-click event handlers
- `css/style.css` — arrow colors, overlay z-index
[[Home]] · [[Roadmap]] · Arrow Tools

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Draw arrows and highlight squares on the board for analysis and planning, using right-click interactions like chess.com and Lichess.

## Workflow
1. Player right-clicks a square to highlight it (toggles a colored square overlay)
2. Player right-click-drags from one square to another to draw an arrow
3. Default color is green; modifier keys select other colors (Shift=red, Alt=yellow, Ctrl=blue)
4. Left-clicking anywhere or making a move clears all arrows and highlights
5. Works in both live play and replay/analysis modes

## Repos Affected
- `bh679/Chess` — new arrows module, board event handler integration

## Implementation Approach

### 1. Create `js/arrows.js` module
New ES module exposing an `ArrowOverlay` class:

- **Constructor(`boardEl`)** — creates an SVG overlay element sized to the board, positioned absolutely on top of it
- **`addArrow(from, to, color)`** — adds an SVG line/path with arrowhead between two squares
- **`addHighlight(square, color)`** — adds a colored semi-transparent square overlay
- **`toggleHighlight(square, color)`** — toggles a highlight on/off
- **`clear()`** — removes all arrows and highlights
- **`resize()`** — recalculates positions when the board size changes

SVG rendering:
- Arrows: `<line>` or `<path>` with a `<marker>` arrowhead definition
- Highlights: `<rect>` with 40% opacity fill
- All elements use board-relative coordinates (calculate square center from board dimensions)
- Colors: green (`#15781B`), red (`#882020`), yellow (`#E6912C`), blue (`#003088`)

### 2. Integrate with `js/board.js`
Add right-click event handlers to the board:

- **`contextmenu`** — prevent default on the board element
- **`mousedown` (right button)** — record start square, set drag flag
- **`mousemove` (right button held)** — optional: show preview arrow
- **`mouseup` (right button)** — if same square as start: toggle highlight. If different: add arrow
- **Modifier key detection** — check `event.shiftKey`, `event.altKey`, `event.ctrlKey` for color selection
- **Left click** — add `arrows.clear()` to existing click handler
- **On move** — add `arrows.clear()` to the move callback

### 3. Touch support
For mobile/tablet:
- Long-press to highlight a square
- Two-finger gesture or long-press-drag for arrows (more complex, can defer)

### 4. Integration with replay viewer
- The `ArrowOverlay` can be instantiated on any board element
- `replay.js` creates its own board — create a separate overlay instance for replay mode
- Analysis features ([[Analysis Review]]) can use arrows to show best move suggestions

## Dependencies
- None — works with the existing board rendering in `board.js`

## Files Likely Affected

### Chess (client)
- New `js/arrows.js` — ArrowOverlay class (SVG overlay, arrow/highlight rendering)
- `js/board.js` — add right-click event handlers, clear arrows on move/click
- `js/replay.js` — optionally integrate for replay mode
- `css/style.css` — SVG overlay z-index, pointer-events passthrough for non-right-click

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (SVG overlay, right-click events)
- [ ] Color scheme and modifier key mapping
- [ ] Touch support approach (defer complex gestures)
- [ ] Files affected
- [ ] Priority is appropriate

### Notes
_Touch support for arrows is complex and can be deferred to a follow-up. The initial implementation targets desktop mouse/trackpad input._

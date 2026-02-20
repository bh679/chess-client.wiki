[[Home]] · [[Features]] · Move Strip Drag Scroll

# Feature: Move Strip Drag Scroll

**Status:** Implemented | **Module:** `js/replay.js`, `css/style.css` | **Category:** UX

## Overview

Adds click-and-drag scrolling to the replay viewer's move history strips. When a game has many moves, the horizontal move strips above and below the board can overflow. Users can now grab and drag the strip to scroll through moves, in addition to using the existing arrow buttons.

## User-Facing Behaviour

- **Grab cursor**: Hovering over a move strip shows an open-hand cursor, indicating the area is draggable
- **Drag to scroll**: Clicking and dragging horizontally scrolls the move list. The cursor changes to a closed hand during the drag
- **Click suppression**: If the user drags more than 5 pixels, the click event is suppressed to prevent accidentally navigating to a move
- **Existing interactions preserved**: Clicking a move (without dragging) still navigates to that move. The ◀ ▶ arrow buttons at each end still work. Touch scrolling is unaffected.

## Technical Details

### File: `js/replay.js`

| Method | Purpose |
|--------|---------|
| `_setupDragScroll(movesEl)` | Attaches mousedown/mousemove/mouseup/mouseleave listeners to a `.strip-moves` element for drag-to-scroll behaviour |

The method is called from `_setupScrollButtons()` after the existing button setup. It tracks:
- `isDragging` — whether a drag is in progress
- `startX` / `startScrollLeft` — the initial mouse position and scroll offset
- `hasDragged` — whether the mouse moved more than 5px (used for click suppression)

Click suppression is implemented via a capturing `click` listener that calls `stopPropagation()` and `preventDefault()` if `hasDragged` is true.

### File: `css/style.css`

| Selector | Properties |
|----------|------------|
| `.strip-moves` | `cursor: grab` |
| `.strip-moves.dragging` | `cursor: grabbing; user-select: none; scroll-behavior: auto` |

The `scroll-behavior: auto` override ensures that drag scrolling is immediate rather than animated (the base `.strip-moves` uses `scroll-behavior: smooth` for button clicks and auto-scroll).

## Integration

- **Replay Viewer** (`js/replay.js`) — the drag scroll is set up as part of each move strip's initialisation in `_buildMoveStrip()`
- **Existing scroll buttons** — unaffected; the drag scroll operates alongside them
- **Move click navigation** — preserved via the 5px drag threshold and click suppression

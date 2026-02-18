[[Home]] · [[Features]] · Responsive Design

# Feature: Responsive Design

**Status:** Implemented | **Module:** `css/style.css`, `index.html` | **Category:** UI & Settings

## Overview

Fully responsive layout that works across mobile phones, tablets, and desktop browsers. The board and UI elements scale automatically to fit the viewport.

## User-Facing Behaviour

- Board resizes to fit available screen space
- Touch input fully supported on mobile devices
- Layout remains usable from ~320px width up to large desktop monitors
- No horizontal scrolling required
- Settings panel scrollable on small screens

## Technical Details

### Viewport Configuration

```html
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
```

### Board Sizing

The board uses responsive CSS with `min()`:

```css
.board {
  width: min(90vw, 60vh, 600px);
  height: min(90vw, 60vh, 600px);
}
```

This ensures the board:
- Never exceeds 90% of viewport width (mobile)
- Never exceeds 60% of viewport height (leaves room for UI above/below)
- Caps at 600px on large screens

### Full Viewport Layout

```css
html, body {
  height: 100%;
  overflow: hidden;
  position: fixed;
  width: 100%;
}

.app {
  max-height: 100vh;
  max-height: 100dvh; /* Dynamic viewport height for mobile */
}
```

Uses `100dvh` (dynamic viewport height) to account for mobile browser chrome (address bar, toolbar) that changes height during scrolling.

### Player Bar Width

```css
.player-bar {
  width: min(80vw, 80vh);
}
```

### Replay Viewer Responsive

```css
@media (max-width: 768px) {
  .replay-board {
    width: min(85vw, 45vh, 400px);
    height: min(85vw, 45vh, 400px);
  }
}
```

### Touch Support

- Board: `touch-action: none` prevents browser gestures during piece interaction
- Settings open: `touch-action: pan-y` allows vertical scrolling
- Move strips: `touch-action: pan-x` allows horizontal scrolling
- `-webkit-overflow-scrolling: touch` for momentum scrolling on iOS

### Coordinate Labels

Font size uses `em` units relative to square size, so coordinates scale with the board:

```css
.coord {
  font-size: 0.65em;
}
```

## Integration

- **`css/style.css`** — all responsive rules, media queries, and touch behaviour
- **`index.html`** — viewport meta tag configuration
- **`js/board.js`** — touch event handling alongside mouse events

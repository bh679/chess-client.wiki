[[Home]] · [[Features]] · Art Styles

# Feature: Art Styles

**Status:** Implemented | **Module:** `js/board.js`, `js/app.js` | **Category:** Visual Customisation

## Overview

Four interchangeable piece design themes. The selected style changes all piece images throughout the application — board, promotion modal, captured pieces, and replay viewer.

## User-Facing Behaviour

- Four style options available in settings: Classic, Pixel, Neo, Fish
- Click a style button to switch immediately
- All pieces update in real time without restarting the game
- Selection persists across sessions

## Available Styles

| Style | Description | Format |
|-------|-------------|--------|
| **Classic** | Traditional chess piece designs | SVG |
| **Pixel** | Pixel art style pieces | PNG |
| **Neo** | Bold geometric modern designs | SVG/PNG |
| **Fish** | Thematic fish-inspired pieces | SVG/PNG |

## Technical Details

### Image Path Pattern

Piece images are stored in `img/<style>/<color><Piece>.<ext>`:
- `img/classic/wK.svg` — white king, classic style
- `img/pixel/bQ.png` — black queen, pixel style

### Style Switching

When the user selects a new style:
1. `app.js` saves the preference to localStorage
2. `board.js` re-renders all piece images using the new path prefix
3. All piece references (captured pieces, promotion modal) update accordingly

### Settings UI

```html
<div class="art-style-options">
  <button class="art-style-btn active" data-style="classic">Classic</button>
  <button class="art-style-btn" data-style="pixel">Pixel</button>
  <button class="art-style-btn" data-style="neo">Neo</button>
  <button class="art-style-btn" data-style="fish">Fish</button>
</div>
```

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Art style | `classic` | `localStorage['chess-art-style']` |

## Integration

- **`js/board.js`** — uses current style to resolve piece image paths
- **`js/app.js`** — handles style selection, saves preference
- **`js/replay.js`** — replay viewer also uses the selected art style
- **`img/`** — contains subdirectories for each style with all piece images

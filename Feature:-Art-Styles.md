[[Home]] · [[Features]] · Art Styles

# Feature: Art Styles

**Status:** Implemented | **Module:** `js/settings-controller.js`, `js/board.js` | **Category:** Visual Customisation

## Overview

Three interchangeable piece design themes. The selected style changes all piece images throughout the application — board, promotion modal, captured pieces, and replay viewer.

## User-Facing Behaviour

- Three style options available in settings: Classic, Staunton, Gothic
- Click a style button to switch immediately
- All pieces update in real time without restarting the game
- Selection persists across sessions

## Available Styles

| Style | Description | Format |
|-------|-------------|--------|
| **Classic** | Traditional chess piece designs | SVG |
| **Staunton** | Classic Staunton design | SVG |
| **Gothic** | Gothic style pieces | SVG |

## Technical Details

### Image Path Pattern

Piece images are stored in `img/<style-dir>/<color><Piece>.svg`:
- `img/pieces/wK.svg` — white king, classic style
- `img/pieces-staunton/bQ.svg` — black queen, staunton style
- `img/pieces-gothic/wN.svg` — white knight, gothic style

### Style Switching

`STYLE_PATHS` in `js/settings-controller.js` maps style keys to image directories:

```js
const STYLE_PATHS = {
  classic:  'img/pieces',
  staunton: 'img/pieces-staunton',
  gothic:   'img/pieces-gothic',
};
```

When the user selects a new style:
1. `settings-controller.js` updates `window.chessPiecePath` to the new directory
2. The board re-renders all piece images using the new path prefix
3. All piece references (captured pieces, promotion modal) update accordingly

### Settings UI

```html
<div id="art-style-picker" class="art-style-picker">
  <button class="art-style-option selected" data-style="classic">Classic</button>
  <button class="art-style-option" data-style="staunton">Staunton</button>
  <button class="art-style-option" data-style="gothic">Gothic</button>
</div>
```

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Art style | `classic` | server settings / localStorage |

## Integration

- **`js/settings-controller.js`** — owns the style picker UI, `STYLE_PATHS` mapping, and `window.chessPiecePath`
- **`js/board.js`** — uses `window.chessPiecePath` to resolve piece image paths
- **`js/replay.js`** — replay viewer also uses the selected art style
- **`img/`** — contains subdirectories for each style with all piece images

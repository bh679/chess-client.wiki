[[Home]] · [[Features]] · Chessmaster Art Style

# Feature: Chessmaster Art Style

**Status:** Implemented | **Module:** `js/settings-controller.js`, `img/pieces-chessmaster/` | **Category:** Visual Customisation

## Overview

Adds the Chessmaster SNES pixel art piece set as a selectable art style in the Settings panel. Sprites are sourced from the Chessmaster SNES game sprite sheet, with magenta chroma-key backgrounds removed for transparent pieces.

## User-Facing Behaviour

- A "Chessmaster" button appears in the Art Style picker in Settings
- Selecting it switches all 32 pieces to retro SNES pixel art
- Pieces have transparent backgrounds and sit bottom-aligned on each square (3D standing-piece effect)
- Style persists across reloads via localStorage
- Switching back to other styles works cleanly

## Technical Details

### File: `img/pieces-chessmaster/`

12 SVG files (wK, wQ, wB, wN, wR, wP, bK, bQ, bB, bN, bR, bP). Each SVG:
- `viewBox="0 0 45 45"` — matches all other piece styles (prevents board square stretching)
- Contains a base64-embedded PNG crop of the sprite (self-contained, no external file reference)
- Piece is bottom-centre aligned: `x = (45 - W) / 2`, `y = 45 - H`
- `image-rendering: pixelated` for crisp pixel art at all board sizes

### File: `img/chessmaster-atlas.png`

The full SNES sprite sheet with magenta chroma-key (#f830f8) removed. Kept as a provenance reference (not used at runtime — each SVG embeds its own crop).

### File: `js/settings-controller.js`

Added one entry to `STYLE_PATHS`:
```javascript
chessmaster: 'img/pieces-chessmaster',
```

### File: `index.html`

Added one button to `#art-style-picker`:
```html
<button class="art-style-option" data-style="chessmaster" aria-label="Chessmaster style" title="Chessmaster">
  <img src="img/pieces-chessmaster/wN.svg" alt="Chessmaster" draggable="false">
</button>
```

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| pieceStyle | `classic` | localStorage + server settings |

## Integration

- **SettingsController** — reads/writes `window.chessPiecePath` and calls `board.render()` on style change
- **Board renderer** — loads `${window.chessPiecePath}/${color}${type}.svg` — no changes needed
- **combat.js** — uses same path for capture animations — no changes needed

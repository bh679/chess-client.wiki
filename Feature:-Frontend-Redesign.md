[[Home]] · [[Features]] · Frontend Redesign

# Feature: Frontend Redesign

**Status:** Implemented | **Module:** `css/style.css`, `index.html`, `js/app.js`, `js/arrows.js` | **Category:** UI & Settings

## Overview

Comprehensive UI overhaul that consolidates the layout, introduces a settings bottom sheet, adds four new piece art styles (48 SVGs), improves arrow overlays with curved paths and numbered PV badges, and unifies typography to a single system font stack.

## User-Facing Behaviour

- **Control bar at top** with game type label, status text, gear/history icons, and New Game button — all uniform 34px height
- **Settings bottom sheet** slides up from the bottom with a dark backdrop overlay; three organized sections: Game, Players, Display
- **8 art styles** to choose from: Classic (default), Sovereign, Staunton, Gothic, Kawaii, Pixel, Neo, Fish
- **Larger board on desktop** — board scales up to 800px / 75vh instead of the previous 600px / 60vh cap
- **Curved arrow overlays** with drop shadows; PV continuation arrows display numbered badges (2, 3, 4)
- **Analyze toggle** moved inline with replay navigation buttons
- **No external font dependencies** — Google Fonts removed, system fonts throughout

## Technical Details

### File: `css/style.css`
- 20+ CSS custom properties extracted into `:root` (colors, radii, fonts)
- Bottom sheet overlay pattern: `.settings-panel.open` + `.settings-backdrop.visible`
- Board sizing: `min(90vw, 75vh, 800px)` applied to board, player bars, and header bar
- Uniform 34px height for all control bar elements

### File: `index.html`
- HTML restructured: header bar at top, player bars flanking board, replay controls below
- Settings panel as fixed-position overlay outside `.app` div
- Art style picker with 8 thumbnail buttons

### File: `js/app.js`
- `openSettings()` / `closeSettings()` functions replace simple class toggle
- `STYLE_PATHS` object maps 8 style names to image directories
- Backdrop click handler for dismissing settings

### File: `js/arrows.js`
- Quadratic bezier curves (`<path>` with Q command) replace straight `<line>` elements
- Drop shadow paths beneath each arrow for depth
- Numbered circle + text badges on PV continuation moves
- Unique marker IDs per arrow to avoid SVG conflicts

## Screenshots

![Default Classic layout with control bar at top](images/frontend-redesign-default.png)
Mobile view — Classic pieces, control bar at top, board fills viewport.

![Settings bottom sheet](images/frontend-redesign-settings.png)
Settings bottom sheet with Game, Players, and Display sections.

![Sovereign art style](images/frontend-redesign-sovereign.png)
Sovereign piece set — warm cream/amber whites, charcoal/bronze blacks.

![Kawaii art style](images/frontend-redesign-kawaii.png)
Kawaii piece set — cute rounded shapes with expressive faces.

![Desktop layout](images/frontend-redesign-desktop.png)
Desktop view — board fills viewport, control bar at top with uniform button heights.

## Configuration

| Setting | Location | Default |
|---------|----------|---------|
| Art style | Display section in settings | Classic |
| Board max size | CSS `min()` function | `min(90vw, 75vh, 800px)` |

## Integration

- **Board (`board.js`)** — reads `window.chessPiecePath` to load piece images
- **Arrows (`arrows.js`)** — `ArrowOverlay` class creates SVG overlay on the board element
- **Analysis (`analysis.js`)** — calls `setEngineArrows()` to display best move and PV line
- **Settings panel** — controls all display preferences (animations, eval bar, premoves, art style)

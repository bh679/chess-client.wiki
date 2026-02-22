[[Home]] · [[Features]] · Settings Panel

# Feature: Settings Panel

**Status:** Implemented | **Module:** `js/app.js` | **Category:** UI & Settings

## Overview

An expandable settings panel providing access to game configuration options including game mode, AI settings, time controls, visual preferences, and animations.

## User-Facing Behaviour

- Toggle open/closed via the gear icon (⚙️) button
- Panel slides open below the board area
- When open, the page becomes scrollable on mobile to accommodate the extra height
- Settings are applied immediately — no "save" button needed

### Available Settings

| Setting | Control | Default |
|---------|---------|---------|
| Chess960 mode | Checkbox | Off |
| Animations | Checkbox | On |
| White AI enabled | Toggle (via player icon) | Off |
| White AI ELO | Slider (100–3200) | 1500 |
| Black AI enabled | Toggle (via player icon) | On |
| Black AI ELO | Slider (100–3200) | 1500 |
| Time control | Dropdown | No Timer |
| Art style | 4-button selector | Classic |

## Technical Details

### Panel Structure

```html
<div class="settings-panel hidden">
  <div class="settings-group">
    <!-- Chess960 toggle -->
    <!-- Animation toggle -->
  </div>
  <div class="settings-group">
    <!-- AI configuration per side -->
    <!-- ELO sliders -->
  </div>
  <div class="settings-group">
    <!-- Time control dropdown -->
  </div>
  <div class="settings-group">
    <!-- Art style buttons -->
  </div>
</div>
```

### Toggle Behaviour

The settings button toggles a `.settings-open` class on `.app`:
- When open: settings panel visible, app container allows vertical scrolling
- When closed: settings panel hidden, app returns to fixed viewport layout

### Mobile Considerations

When settings are open on mobile:
- The `.app` container switches to `overflow-y: auto` to allow scrolling
- The board's `touch-action` changes to `pan-y` so touch scrolling works
- Settings panel gets `flex-shrink: 0` to maintain its size

## Footer

The settings panel includes a footer bar with links and version info:

- **GitHub** — external link to the repository
- **Archive** — dropdown menu to navigate between deployed versions
- **Version number** — current app version in monospace font

All footer items use `--text-muted` (#666) with smooth hover transitions (color brightening + subtle underline on links/button).

## Screenshots

![Settings footer](images/settings-footer.png)

Settings panel footer showing GitHub link, Archive button, and version number.

## Integration

- **`js/app.js`** — manages panel visibility, handles all settings changes
- **`index.html`** — settings panel HTML structure
- **`css/style.css`** — panel layout, toggle animation, responsive behaviour

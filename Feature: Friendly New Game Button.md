[[Home]] · [[Features]] · Friendly New Game Button

# Feature: Friendly New Game Button

**Status:** Implemented | **Module:** `css/style.css` | **Category:** UI

## Overview

The "New Game" button in the header has been restyled to be more friendly and inviting before a game concludes. It previously used standard grey/surface colours.

## User-Facing Behaviour

- The "New Game" button has a soft light blue background tint (`--info` with 10% opacity) by default.
- The text and border are colored light blue (`--info`).
- Upon hovering, the background turns completely light blue with white text.
- Once a game is finished, the button behavior is unchanged and turns solid green (`--accent`).

## Technical Details

### File: `css/style.css`

| Selector | Original Value | New Value |
|----------|---------------|-----------|
| `#new-game` | `background: var(--bg-surface); color: var(--text-secondary); border: 1.5px solid var(--border);` | `background: rgba(100, 181, 246, 0.1); color: var(--info); border: 1.5px solid var(--info);` |
| `#new-game:hover` | `background: var(--bg-hover); color: var(--text-primary); border-color: var(--border-hover);` | `background: var(--info); color: #fff; border-color: unset (-);` |

## Screenshots

![New Game Default State](images/friendly-new-game-button-default.png)

*The friendly default state of the New Game button before or during a match.*

![New Game Hover State](images/friendly-new-game-button-hover.png)

*Hovering over the button triggers a fully opaque blue fill.*

## Configuration

None.

## Integration

N/A

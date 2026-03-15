[[Home]] · [[Features]] · Open Games Listing UI

# Feature: Open Games Listing UI

**Status:** Implemented | **Module:** `css/style.css`, `index.html` | **Category:** Multiplayer / UI

## Overview

The open games panel below the board was redesigned to be more visually inviting and CTA-driven. Previously a compact list with small text and minimal styling, it now shows larger rounded cards with a green outlined Join button per game, making it immediately clear that real players are ready and waiting.

## User-Facing Behaviour

- The panel title reads **"Players ready and waiting for a game"** — bold, full-brightness, no longer muted uppercase text
- Each open game is shown as a distinct **rounded card** with elevated background and comfortable padding
- The **Join** button uses a green outline (matching the accent colour) and fills solid green on hover
- Cards are separated by a gap rather than thin divider lines

## Technical Details

### File: `css/style.css`

| Rule | Change |
|------|--------|
| `.public-lobbies-header` | `0.7rem` muted uppercase → `0.95rem` bold `--text-primary` |
| `.public-lobbies-list` | Added `gap: 6px`, `padding: 4px 8px 10px` |
| `.public-lobby-row` | `border-top` divider → `border-radius: var(--radius-lg)` card with elevated bg |
| `.public-lobby-info` | `0.85rem` → `0.95rem`, `font-weight: 500` |
| `.public-lobby-join-btn` | Grey bg/border → `2px solid var(--accent)` green outline, transparent bg, solid fill on hover |

### File: `index.html`

Title text changed from `Open Games` → `Players ready and waiting for a game`.

## Screenshots

![Open games listing showing CTA title, rounded cards, and green join buttons](images/open-games-ui-cards.png)

Three open games displayed as rounded cards, each with a green outlined Join button.

## Integration

- The panel is rendered by `renderPublicLobbies()` in `js/ui-controller.js`
- It appears below the board when not in a game and public rooms are available
- Separate from the "or join a public game" section inside the New Game wizard (`#ng-public-lobbies`)

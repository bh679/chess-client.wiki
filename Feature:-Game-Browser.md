[[Home]] · [[Features]] · Game Browser

# Feature: Game Browser

**Status:** Implemented | **Module:** `js/browser.js` | **Category:** Game History

## Overview

A modal interface for browsing saved games. Shows both locally-created games and all public games from the server, with pagination and click-to-replay.

## User-Facing Behaviour

- Open via the "History" button in the footer area
- Two tabs: "My Games" and "Public"
- Each game card shows: players, result, date, move count, time control
- Own games highlighted with a green left border
- Click a game card to open it in the Replay Viewer
- Pagination: 15 games per page with Previous/Next buttons
- Empty state message when no games are available
- Close via X button or clicking outside the modal

### Game Card Display

```
Player1 vs Player2
1-0 • Checkmate • 42 moves • 3+2 • Today 2:30 PM
```

### Result Colour Coding

| Result | Colour |
|--------|--------|
| White wins (1-0) | Green |
| Black wins (0-1) | Blue |
| Draw (½-½) | Grey |

## Technical Details

### File: `js/browser.js`

**Class:** `GameBrowser`

| Method | Purpose |
|--------|---------|
| `constructor(onReplay)` | Creates browser UI, binds replay callback |
| `open()` | Shows browser modal, loads first page |
| `close()` | Hides browser modal |
| `_loadMyGames(page)` | Fetches user's local games via API |
| `_loadPublicGames(page)` | Fetches all public games via API |
| `_renderGameList(games)` | Renders game cards in the list |
| `_renderPagination(total, page)` | Renders page controls |
| `_formatDate(timestamp)` | Formats date relative to today |

### Data Flow

**My Games tab:**
1. Read local game IDs from localStorage
2. Send IDs to `POST /api/games/list` with pagination
3. Render results

**Public tab:**
1. Call `POST /api/games/list-all` with pagination
2. Render results

### Filtering

Games with fewer than 4 moves are filtered out (treated as abandoned games).

### Date Formatting

| Time | Format |
|------|--------|
| Today | "Today 2:30 PM" |
| Yesterday | "Yesterday 2:30 PM" |
| This year | "Jan 15, 2:30 PM" |
| Older | "Jan 15, 2024" |

## Integration

- **`js/app.js`** — mounts browser, provides replay callback
- **`js/replay.js`** — receives selected game for playback
- **`js/database.js`** — provides local game IDs for "My Games" tab
- **Server API** — `POST /api/games/list` and `POST /api/games/list-all`

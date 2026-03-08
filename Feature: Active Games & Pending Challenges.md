[[Home]] · [[Features]] · Active Games & Pending Challenges

# Feature: Active Games & Pending Challenges

**Status:** Implemented | **Module:** `browser.js`, `multiplayer.js` | **Category:** Game Modes

## Overview

Allows players to see their unfinished games and pending challenges directly in the Live tab. Players can rejoin active games or manage pending room invitations without losing track of their ongoing matches, even across page reloads.

## User-Facing Behaviour

- The Live tab now shows unfinished games (games without checkmate, timeout, resign, or abandon results)
- A "YOUR ACTIVE ROOMS" section displays pending challenges and active games belonging to the current session
- Pending challenges display a **PENDING** badge alongside the room code, time control, Copy Link button, and Cancel button
- Active (in-progress) games display an **IN PROGRESS** badge with a Rejoin button to return to the game
- Session ID persists via `localStorage` across page reloads, so active rooms survive browser refresh
- The `MIN_DISPLAY_MOVES` filter is skipped for in-progress live games, ensuring they always appear in the game list

## Technical Details

### File: `browser.js`

Handles the display and filtering of live games in the game browser. Updated to exclude finished games (those with checkmate, timeout, resign, or abandon results) from the Live tab, and to bypass the minimum display moves filter for games that are still in progress.

### File: `multiplayer.js`

Manages the "YOUR ACTIVE ROOMS" UI section. Requests the list of active rooms from the server on connection, renders pending challenges with room code, time control, and action buttons (Copy Link, Cancel), and renders in-progress games with a Rejoin button. Handles the `list_rooms` and `cancel_room` WebSocket message responses.

### File: `app.js`

Implements session ID persistence using `localStorage`. On page load, retrieves or generates a session ID and stores it so that it survives page reloads. This ensures the server can associate returning connections with their existing rooms.

### File: `style.css`

Adds styling for the active rooms section, PENDING and IN PROGRESS badges, room action buttons, and the overall layout of the active games panel.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Session ID | Auto-generated UUID | `localStorage` |

## Integration

- **[[Feature: Live Multiplayer]]** — builds on the existing WebSocket room system, adding room listing and cancellation
- **[[Feature: Game Browser]]** — modifies live game filtering to show unfinished games and skip minimum move requirements for in-progress games
- **chess-api** — relies on new `GET /api/chess/rooms/active` endpoint and `list_rooms` / `cancel_room` WebSocket handlers (see [[chess-api wiki|https://github.com/bh679/chess-api/wiki/Feature:-Active-Games-&-Pending-Challenges]])

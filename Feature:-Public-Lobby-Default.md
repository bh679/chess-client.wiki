[[Home]] · [[Features]] · Public Lobby Default

# Feature: Public Lobby Default

**Status:** Implemented | **Module:** `js/multiplayer-ui.js` | **Category:** Multiplayer

## Overview

New online games are now open to the public by default. When a host creates a waiting room, the lobby is immediately visible in the public games list so other players can find and join without needing a share link.

## User-Facing Behaviour

- When you click **New Game → Online**, the waiting room opens with the globe icon (🌐) already highlighted/active
- Your game is immediately listed as a public lobby for other players to find
- The globe icon can still be toggled off to make the room private (invite-only via share link)
- Toggling back on re-lists the game publicly

## Technical Details

### File: `js/multiplayer-ui.js`

`showWaiting()` is called when a new online waiting room opens. Previously it reset `_isPublic` to `false`. Now it:

1. Sets `_isPublic = true`
2. Adds the `active` CSS class to the public toggle button
3. Sets the button title to `'Lobby is public'`
4. Calls `this.mp.setPublic(true)` to notify the server immediately

The server (`set_public` WebSocket message) marks the room as visible in `list_public_rooms` responses.

## Screenshots

![Lobby panel with public toggle active by default](images/public-lobby-default-active.png)

The globe icon (🌐) in the bottom-right of the lobby bar is highlighted by default when a new room is created.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Public visibility | `true` (public) | In-memory; can be toggled per session |

## Integration

- **`multiplayer.js`** — `setPublic(isPublic)` sends the `set_public` WebSocket message to the server
- **`chess-api`** — server responds with `public_set` confirmation and includes the room in `list_public_rooms` responses

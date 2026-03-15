[[Home]] · [[Features]] · Per-Player Connection Status

# Feature: Per-Player Connection Status

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `index.html`, `css/style.css` | **Category:** Multiplayer

## Overview

Replaces the single combined connection status indicator below the board with two separate per-player inline connection dots — one next to each player's name in the player bar. Each dot reflects that specific player's connection state independently.

## User-Facing Behaviour

- **Hidden by default** — no dots appear in local or AI games; player bars look unchanged
- **Waiting room** — when you create a friend game room, a green dot appears to the left of your name immediately
- **Lobby** — once the opponent joins, both player bars show green dots (connected)
- **In-game** — both dots remain visible throughout the game
- **Non-connected states** — a text label appears before the dot: e.g. `Disconnected ●` (red), `Reconnecting ●` (amber, pulsing), `Lost ●` (red)
- **Opponent disconnects** — only the opponent's bar changes to `Disconnected ●`; yours stays green
- **Layout** — `[status text] [●] [name] [elo] [icon] [timer]`

## Technical Details

### File: `js/multiplayer-ui.js`

| Method | Purpose |
|--------|---------|
| `setPlayerColor(color)` | Called before showing game controls; stores `'w'` or `'b'` to determine which bar is "mine" vs "opponent's" |
| `setConnectionStatus(status)` | Routes status to the correct dot(s): `connected` updates both; `reconnecting`/`disconnected`/`connection-lost` update only the local player's dot; `opponent-disconnected` updates only the opponent's dot |
| `_updateConnDot(el, state)` | Sets the element's class, `aria-label`, and text content; connected = empty text (dot only via CSS `::after`); others = label text |
| `showGameControls()` | Unhides both dots, sets both to `connected` |
| `hideGameControls()` | Hides both dots, resets `_myColor` to `null` |
| `showWaiting()` | Shows only the local player's dot (opponent not present) |
| `showLobby()` | Shows both dots as `connected` (opponent has joined) |
| `hideLobbyPanel()` | Hides both dots |

### File: `index.html`

Added `<span id="player-connection-status-black">` and `<span id="player-connection-status-white">` before each player name span. Removed old `<div id="mp-connection-status">` from `#mp-game-controls`.

### File: `css/style.css`

```css
.player-conn-dot { font-size: 0.65rem; font-weight: 600; user-select: none; }
.player-conn-dot::after { content: ' ●'; }
.player-conn-dot.connected { color: var(--accent-soft); }
.player-conn-dot.reconnecting { color: var(--warning); animation: mp-pulse 1.5s ease-in-out infinite; }
.player-conn-dot.disconnected, .player-conn-dot.connection-lost { color: var(--danger); }
.player-conn-dot.hidden { display: none; }
```

## Configuration

No user-configurable settings. Dots are automatically shown/hidden by the multiplayer UI lifecycle.

## Integration

- **`js/app.js`** — calls `mpUI.setPlayerColor(payload.color)` in `onRoomCreated` before `showWaiting()`
- **`js/game-controller.js`** — calls `this._mpUI.setPlayerColor(color)` before `showGameControls()`
- **`js/multiplayer-ui.js`** — manages dot visibility and state throughout the multiplayer session lifecycle

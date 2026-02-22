[[Home]] · [[Features]] · Live Multiplayer

# Feature: Live Multiplayer

**Status:** Implemented | **Module:** `js/multiplayer.js`, `js/multiplayer-ui.js`, `js/app.js` | **Category:** Game Modes

## Overview

Real-time live multiplayer chess over WebSocket. Two players can play against each other online with server-authoritative moves and clocks. Supports private room codes for friends and a quick match queue for finding random opponents.

## User-Facing Behaviour

- **Play Online button** in the header opens the multiplayer modal
- **Find Opponent** joins a matchmaking queue and auto-pairs with another player
- **Create Room** generates a 6-character room code to share with a friend
- **Join Room** accepts a room code to connect to a friend's game
- **"Any" time control** matches with any waiting player regardless of their time setting
- **"No Timer"** option for untimed online games
- **Board flips** for the black player so they see the board from their perspective
- **Offer Draw / Resign** buttons during the game
- **Rematch** button after a game ends (swaps colours)
- **URL sharing** — share a link with `?room=CODE` that auto-joins when opened
- **Connection status** indicator shows Connected/Disconnected in real-time
- **Post-game analysis** runs automatically after multiplayer games end
- **Eval bar disabled** during online play for fair competition

## Technical Details

### File: `js/multiplayer.js`

WebSocket client class with auto-reconnect and event-driven architecture.

| Class | Purpose |
|-------|---------|
| `MultiplayerClient` | Manages WebSocket connection, auth, room/queue operations, move sync |

Key methods: `connect()`, `createRoom()`, `joinRoom()`, `quickMatch()`, `sendMove()`, `resign()`, `offerDraw()`, `offerRematch()`

Auto-reconnect: 3 attempts with exponential backoff (1s, 2s, 4s, max 8s).

### File: `js/multiplayer-ui.js`

Modal UI and in-game controls.

| Class | Purpose |
|-------|---------|
| `MultiplayerUI` | Manages modal views (menu/waiting/searching), game controls, draw/rematch toasts |

Three modal views: menu (quick match / create / join), waiting (room code display), searching (spinner).

### File: `js/app.js` (additions)

- `startMultiplayerGame(color, fen, timeControl, opponentName)` — sets up board, timer, and UI for multiplayer
- `buildMultiplayerGameRecord(result, reason)` — builds game record from chess.js history for post-game analysis
- `multiplayerActive` flag — set `true` immediately when joining (manual code entry, URL `?room=` param, or `game_start` event) to prevent `startNewGame()` from racing and overwriting multiplayer state with local bot settings
- `mp.onError` handler — resets `multiplayerActive` on pre-game errors (room not found, room full) so the user can start a local game
- Event handler wiring for all multiplayer events

### File: `js/board.js` (additions)

- `setFlipped(flipped)` — flips the board for the black player by reversing file/rank arrays

### File: `js/timer.js` (additions)

- `setServerAuthoritative(enabled)` — when true, server controls the clocks; client renders but doesn't fire timeouts
- `setTime(side, ms)` — syncs clock to server-provided time

## Screenshots

![Multiplayer Modal](images/live-multiplayer-modal.png)

The Play Online modal with Find Opponent, Create Room, and Join Room options. Time control selector includes "Any" and "No Timer".

![White Player View](images/live-multiplayer-game-white.png)

White player's view during a multiplayer game. Shows "Your turn" status, 5:00 clocks, Connected indicator, and game controls.

![Black Player View](images/live-multiplayer-game-black.png)

Black player's view with the board flipped. Rank 8 at top, rank 1 at bottom.

![Post-Game Summary](images/live-multiplayer-postgame.png)

Post-game analysis after a multiplayer game showing accuracy percentages and move classifications.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Player name | "Anonymous" | Session only (entered in modal) |
| Time control | 5+0 (Rapid) | Session only (selected in modal) |
| Session ID | Random UUID | `sessionStorage` |

## Integration

- **chess-api WebSocket server** — all moves validated server-side, clocks managed by server
- **Timer** — uses server-authoritative mode during multiplayer
- **Post-Game Summary** — triggers after multiplayer games using `buildMultiplayerGameRecord()`
- **Eval Bar** — force-disabled during multiplayer to prevent engine assistance
- **Board** — uses `setFlipped()` for black player perspective
- **Game** — uses `makeMoveSan()` to apply opponent's moves

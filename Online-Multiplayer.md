[[Home]] · [[Roadmap]] · Online Multiplayer

**Status:** Planned | **Priority:** High | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Enable real-time online multiplayer chess games between two human players via WebSockets.

## Workflow
1. Player clicks "Play Online" and chooses to create or join a game
2. Creating a game generates a shareable room code/link
3. Second player joins via the link or code
4. Both players connect to the server via WebSocket
5. Moves are validated server-side and broadcast to the opponent in real-time
6. Chess clocks are synchronized by the server
7. Draw offers, resignation, and rematch are handled via WebSocket messages
8. On disconnect, the player can rejoin — the server sends missed moves

## Repos Affected
- `bh679/Chess` — multiplayer game flow UI, WebSocket client, room management
- `bh679/chess-api` — WebSocket server, room management, server-authoritative game state

## Implementation Approach

### 1. Server: WebSocket server (`ws.js`)
Add WebSocket server alongside existing Express HTTP server using the `ws` npm package:
- Attach to the same HTTP server instance in `index.js`
- **Room-based model:** each game is a room with a 6-char alphanumeric code
- **JSON message protocol:** `{ type, payload }`

Message types:
- `create_room` → `room_created { roomId, color }`
- `join_room { roomId }` → `game_start { roomId, color, fen, timeControl }`
- `move { san, fen }` → validates, broadcasts `opponent_move { san, fen, timestamps }`
- `draw_offer` / `draw_accept` / `draw_decline`
- `resign` → ends game, broadcasts result
- `rematch_offer` / `rematch_accept`
- `ping` / `pong` — keep-alive every 30s

### 2. Server: Room manager (`rooms.js`)
- In-memory room store: `Map<roomId, Room>`
- Room: `{ id, white: { ws, sessionId }, black: { ws, sessionId }, game: Chess(), timeControl, clocks, moves[], status }`
- **Server-authoritative:** all moves validated server-side via chess.js
- **Clock management:** server tracks timestamps, sends authoritative clock values
- Rooms cleaned up after game ends + 5min, or both players disconnect for 60s

### 3. Server: Reconnection
- Players identified by session token (JWT or anonymous session ID)
- On disconnect, room keeps player slot for 60 seconds
- On reconnect: server sends all moves since last acknowledged ply

### 4. Server: Database integration
- Multiplayer games saved to existing `games` table with `game_type: 'multiplayer'`
- Moves persisted in real-time via existing `addMove` flow

### 5. Client: Multiplayer module (`js/multiplayer.js`)
New ES module:
- `connect()` — establish WebSocket connection
- `createRoom(timeControl)` / `joinRoom(roomId)`
- `sendMove(san, fen)` — send move to server
- `onOpponentMove(callback)` — handler for incoming moves
- `offerDraw()` / `resign()` / `offerRematch()`
- `disconnect()` — clean close

### 6. Client: UI changes (`app.js` + `index.html`)
- "Play Online" button alongside "New Game"
- Room creation dialog: time control + shareable link
- Join flow: URL param `?room=XXXXXX` or paste code
- During multiplayer: disable input on opponent's turn
- Draw offer / resign buttons during multiplayer
- Rematch button after game ends

## Dependencies
- [[User Account System]] or anonymous session identity | **Status:** Idea | **Page exists:** Yes
- [[Local-First Game Persistence]] — offline buffer | **Status:** Planned | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- New `js/multiplayer.js` — WebSocket client module
- `js/app.js` — multiplayer game flow, UI
- `js/board.js` — remote move execution, input blocking
- `js/timer.js` — server-authoritative clock sync
- `index.html` — "Play Online" button, room UI, draw/resign buttons

### chess-api (server)
- New `ws.js` — WebSocket server
- New `rooms.js` — room manager
- `index.js` — attach WebSocket to HTTP server
- `package.json` — add `ws` dependency

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (WebSocket with `ws`, room-based, server-authoritative)
- [ ] Message protocol design
- [ ] Reconnection strategy (60s window, session-based)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_Large feature — consider breaking into sub-issues: (1) WebSocket server + room manager, (2) move validation + persistence, (3) client WebSocket module, (4) UI integration, (5) reconnection + edge cases._

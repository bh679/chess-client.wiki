**Status:** Idea | **Priority:** High

Enable real-time online multiplayer chess games between two human players.

## Features
- **Create/join game** — share a link or matchmake with a random opponent
- **Real-time moves** — moves transmitted instantly via WebSockets
- **Reconnection** — rejoin a game in progress after disconnect
- **Game state sync** — server is authoritative, clients sync from last known ply
- **Spectating** — ties into [[Live Spectating]] feature
- **Draw offers / Resign** — in-game communication for game actions
- **Rematch** — quick rematch button after game ends

## Technical Architecture
- **WebSocket server** (e.g. Socket.io or raw WS) for real-time bidirectional communication
- **Server-authoritative game state** — validate moves server-side to prevent cheating
- **Room-based model** — each game is a room, players and spectators join
- **Reconnection protocol** — client sends last known ply, server sends missing moves
- Builds on [[Local-First Game Persistence]] — local store acts as offline buffer

## Implementation Approach
1. Add WebSocket server alongside existing REST API
2. Game creation returns a room/game ID shareable as a link
3. Both players connect to the room via WebSocket
4. Moves validated server-side, broadcast to opponent and spectators
5. Game state persisted to SQLite (existing DB) for history

## Dependencies
- [[User Account System]] or anonymous session identity
- Server infrastructure upgrade (WebSocket support)
- [[Local-First Game Persistence]] for offline resilience

## Files Likely Affected
- New `server/ws.js` — WebSocket server
- `server/routes/games.js` — multiplayer game creation endpoints
- `js/database.js` — WebSocket client integration
- `js/app.js` — multiplayer game flow
- `js/board.js` — handle remote opponent moves
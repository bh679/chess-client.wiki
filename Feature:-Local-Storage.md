[[Home]] · [[Features]] · Local Storage

# Feature: Local Storage

**Status:** Implemented | **Module:** `js/database.js` | **Category:** Persistence

## Overview

Local-first game persistence using `localStorage`. Every game and move is saved locally immediately, ensuring no data loss even when the server is unavailable.

## User-Facing Behaviour

- Games save automatically — no manual save action needed
- Games persist across browser refreshes and sessions
- Works entirely offline
- Old fully-synced games are automatically evicted after 7 days to manage storage
- No visible UI for storage management

## Technical Details

### File: `js/database.js`

**Class:** `Database`

| Method | Purpose |
|--------|---------|
| `createGame(metadata)` | Create a new game record in localStorage and server |
| `addMove(gameId, moveData)` | Append a move to a game's move list |
| `endGame(gameId, result, reason)` | Mark a game as finished |
| `updatePlayerName(gameId, side, name)` | Update a player's name |
| `getLocalGameIds()` | Return all locally stored game IDs |

### Storage Schema

All games stored under the key `chess-local-games` as a JSON object:

```json
{
  "games": {
    "local_1708300000000": {
      "localId": "local_1708300000000",
      "serverId": 42,
      "metadata": {
        "gameType": "standard",
        "timeControl": "3+2",
        "startingFen": "rnbqkbnr/...",
        "white": { "name": "Player 1", "isAI": false, "elo": null },
        "black": { "name": "Stockfish", "isAI": true, "elo": 1500 }
      },
      "moves": [
        { "ply": 0, "san": "e4", "fen": "...", "timestamp": 1708300001000, "side": "white" }
      ],
      "result": null,
      "resultReason": null,
      "syncedMoves": 0,
      "synced": false
    }
  }
}
```

### Local ID Generation

Local IDs use the format `local_<timestamp>` (e.g., `local_1708300000000`). Once a game is synced to the server, the server-assigned numeric ID is stored in the `serverId` field.

### Game Eviction

The eviction process runs periodically and removes games that:
1. Have been fully synced to the server (`synced: true`)
2. Were last modified more than 7 days ago

This prevents localStorage from growing unbounded while keeping unsynced games safe.

### Storage Limits

`localStorage` typically has a 5–10MB limit per origin. Each game with 40 moves uses approximately 2–3KB, allowing storage of thousands of games.

## Integration

- **`js/app.js`** — creates games, adds moves, ends games through database methods
- **`js/database.js`** — server sync layer reads from localStorage and pushes to API
- **`js/browser.js`** — reads local game IDs for "My Games" tab

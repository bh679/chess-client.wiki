[[Home]] · [[Features]] · Server Sync

# Feature: Server Sync

**Status:** Implemented | **Module:** `js/database.js` | **Category:** Persistence

## Overview

Background synchronisation between localStorage and the chess-api server. Runs on a 10-second interval, syncing new games, moves, and game results. Designed for graceful degradation — the app works fully offline and syncs when the server becomes available.

## User-Facing Behaviour

- Completely invisible to the user — no sync indicators or controls
- Games appear in "Public" tab of the Game Browser after syncing
- Shared game URLs work once the game is synced to the server
- No data loss if the server is temporarily unavailable

## Technical Details

### Sync Interval

A `setInterval` runs every 10 seconds checking for unsynced data:

```javascript
setInterval(() => this._syncAll(), 10000);
```

### Sync Flow

For each local game:

1. **New game (no serverId):** `POST /api/games` → stores returned `serverId`
2. **Unsynced moves:** `POST /api/games/:id/moves` for each move after `syncedMoves` index
3. **Game ended but not synced:** `PATCH /api/games/:id/end` with result
4. **Name changes:** `PATCH /api/games/:id/player` with updated name

### Idempotent Design

The sync system is designed for safe retries:
- Move inserts use `INSERT OR IGNORE` on the server (UNIQUE constraint on `game_id, ply`)
- Duplicate move syncs return 409 (conflict) which the client treats as success
- Game creation is only attempted once (tracked by `serverId` presence)

### Health Check

On startup, the database module performs a health check:

```javascript
GET /api/health → { status: 'ok', version: '1.0.0' }
```

If the server is unreachable, sync is silently disabled. The health check retries on each sync interval.

### Legacy Server ID Mapping

When the server returns an ID for a newly created game, the client stores the mapping:
- `localId: "local_1708300000000"` → `serverId: 42`
- This mapping is used for subsequent move syncs and game URL sharing

### Error Handling

- Network errors are caught silently — no user-facing error messages
- Failed syncs are retried on the next interval
- The `syncedMoves` counter only advances when the server confirms receipt
- Partial sync recovery: if a sync is interrupted, it resumes from the last confirmed move

## Server Endpoints Used

| Operation | Method | Endpoint |
|-----------|--------|----------|
| Create game | POST | `/api/games` |
| Add move | POST | `/api/games/:id/moves` |
| End game | PATCH | `/api/games/:id/end` |
| Update name | PATCH | `/api/games/:id/player` |
| Health check | GET | `/api/health` |

## Integration

- **`js/database.js`** — contains all sync logic alongside local storage logic
- **Server (`chess-api`)** — receives synced data via REST endpoints
- **`js/app.js`** — initialises database which starts the sync interval

**Status:** Planned
**Priority:** High
**Plan doc:** [`plans/local-first-sync.md`](https://github.com/bh679/Chess/blob/main/plans/local-first-sync.md)

## Problem
When a move's API call fails, the move is silently lost. If `createGame` fails, `currentDbGameId` stays `null` and all writes for that game are skipped entirely.

## Solution
Adopt a **local-first** approach: every write saves to localStorage immediately, then syncs to the server in the background. The local copy is always the source of truth during gameplay.

```
app.js → database.js → localStorage (immediate, never fails)
                      → server API   (async, best-effort, retried)
```

## Key Changes
- **`js/database.js`** — Local game store in localStorage, background sync loop (every 10s), modified write methods (save locally first, then attempt API)
- **`js/app.js`** — `createGame` now always returns a local ID (never `null`)
- **Server `db.js`** — Add `UNIQUE(game_id, ply)` index + `INSERT OR IGNORE` for idempotent move retries
- **Server `routes/games.js`** — Return 409 on duplicate move (client treats as success)

## Why Local-First
- **Simpler** than a write-retry queue (no temp IDs, URL rewriting, FIFO concerns)
- **More resilient** — data is safe the instant it's written
- **Multiplayer-ready** — reconnection = "I have N moves, send me the rest" (same sync pattern)

## Implementation Order
1. Server: idempotent moves (UNIQUE index + INSERT OR IGNORE + 409)
2. Client: local store + sync loop + modified writes
3. Client: app.js remove `.catch` on `createGame`
4. Cache busters + test
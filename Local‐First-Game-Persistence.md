**Status:** Planned | **Priority:** High

## Context
When a move's API call fails (network hiccup, server down), the move is silently lost from the server record. Worse, if `createGame` fails, `currentDbGameId` stays `null` and **all** writes for that game are skipped — the whole game is lost.

Instead of a write-retry queue (complex, throwaway when multiplayer arrives), we adopt a **local-first** approach: every write saves to localStorage immediately, then syncs to the server. The local copy is always the source of truth during gameplay. This naturally extends to multiplayer (reconnection = "sync from ply N").

## Design Overview

```
app.js → database.js → localStorage (immediate, never fails)
                      → server API   (async, best-effort, retried)
```

Every `createGame`, `addMove`, `endGame`, `updatePlayerName` call:
1. Writes to localStorage **first** (instant, reliable)
2. Attempts the server API call (fire-and-forget)
3. If the API call fails, the data is already safe locally
4. A background sync process periodically pushes unsynced local data to the server

## localStorage Schema

Key: `chess-local-games`
Value: JSON object mapping local game IDs to game records:

```js
{
  "local_1": {
    metadata: { gameType, timeControl, startingFen, white, black },
    moves: [ { ply, san, fen, timestamp, side }, ... ],
    result: null | { result, reason },
    startTime: 1708000000000,
    serverId: null | 42,
    syncedMoveCount: 0,
    syncedResult: false,
    syncedMetadata: false
  }
}
```

## Implementation Order
1. Server `db.js` — dedup cleanup + UNIQUE index + INSERT OR IGNORE
2. Server `routes/games.js` — 409 on duplicate move
3. Restart pm2, test with curl
4. Client `database.js` — local store infrastructure + modify all write methods + sync loop
5. Client `app.js` — remove `.catch` on `createGame`, bump cache busters
6. Version bump + cache busters in `index.html`
7. Test in browser, commit, push

## Verification
1. **Normal flow:** Start game → make moves → check localStorage has local record → check server has matching data
2. **Server down:** Block API in DevTools → start game → make moves → verify localStorage has everything → unblock → wait for sync → verify server catches up
3. **Mid-game failure:** Make 5 moves (server gets them) → block API → make 5 more → unblock → sync sends only the missing 5
4. **Page reload:** Block API → play game → reload → verify local data persists → unblock → sync resumes
5. **Idempotent moves:** curl same move twice → 204 then 409, only one DB row

## Why Local-First over Write Queue
- **Simpler:** No temp IDs, no URL rewriting, no FIFO ordering concerns
- **More resilient:** Data is safe the instant it's written, not "queued for retry"
- **Multiplayer-ready:** Reconnection = "I have N moves, send me the rest" — same sync pattern
- **One bulk sync** instead of replaying N individual HTTP calls
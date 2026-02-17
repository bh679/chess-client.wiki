**Status:** Planned
**Priority:** High
**Plan doc:** [`plans/live-spectating.md`](https://github.com/bh679/Chess/blob/main/plans/live-spectating.md)

## Overview
Add a **"Live"** tab to the game browser that lists all in-progress games. Clicking a live game opens a spectating view starting from the **current position** with real-time move updates.

## Server Changes
- `GET /api/games/live` — returns games with no `end_time` and at least 1 move
- `GET /api/games/:id/moves?since=<ply>` — returns moves after a given ply (for polling)
- New db queries: `listLiveGames()`, `getMovesSince()`, `isGameOver()`

## Client Changes
- **database.js**: Add `listLiveGames()` and `getMovesSince()` methods
- **browser.js**: Add "Live" tab, auto-refresh list every 10s
- **New `spectator.js`**: Read-only viewer that polls for new moves every 2-3s, shows "LIVE" indicator
- **CSS**: Live indicator dot on tab, pulsing "LIVE" badge

## Approach
Start with **polling** (10s game list, 2-3s moves). Future upgrade to WebSockets.

## Implementation Order
1. Server: db queries + routes
2. Client: database.js methods
3. Client: "Live" tab in browser.js
4. Client: Build spectator.js
5. Wire up polling + CSS indicators
6. Test with two browser windows
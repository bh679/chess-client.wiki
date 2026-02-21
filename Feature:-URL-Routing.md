[[Home]] · [[Features]] · URL Routing

# Feature: URL Routing

**Status:** Implemented | **Module:** `js/router.js`, `js/app.js` | **Category:** Navigation

## Overview

Hash-based URL routing enables shareable links to specific game views and supports browser back/forward navigation. URLs update live as users navigate — no page refresh. Path-based URLs redirect to their hash equivalents.

## User-Facing Behaviour

- The URL bar reflects the current view at all times (e.g., `/#/games`, `/#/replay?gameid=42`)
- Users can copy the URL and share it — recipients see the same view
- Browser back/forward buttons navigate between views
- Typing a path-based URL (e.g., `/replay?gameid=42`) auto-redirects to the hash equivalent (`/#/replay?gameid=42`)

### Routes

| URL | View |
|-----|------|
| `/#/` | Default chess game |
| `/#/games` | Game browser |
| `/#/history` | Game browser with History filter |
| `/#/live` | Game browser with Live filter |
| `/#/replay?gameid=<id>` | Replay mode for a specific game |

## Technical Details

### File: `js/router.js`

Minimal hash-based Router class (~140 lines). No dependencies.

| Method | Purpose |
|--------|---------|
| `on(path, handler)` | Register a route handler |
| `navigate(path, params, silent)` | Change hash and invoke handler |
| `silentUpdate(path, params)` | Update URL without invoking handler |
| `start()` | Process initial hash and redirect path-based URLs |
| `current()` | Read current route without triggering handlers |

The router listens for `hashchange` events (browser back/forward) and re-invokes the matching handler.

### File: `js/app.js`

Five route handlers registered at module level. The init flow calls `router.start()` after DB and AI are ready (replacing the previous `startNewGame()` call). URL updates happen silently in `enterReplayMode()`, `startNewGame()`, and the game history button handler.

### File: `js/browser.js`

- `open(options)` accepts `{ showLive, me }` overrides for filter presets (used by `/history` and `/live` routes)
- `setOnClose(callback)` fires when the browser closes (updates URL back to `/#/`)
- `_suppressCloseCallback` prevents double URL update when selecting a game (close + replay would fire two navigations)

## Screenshots

![Home page at /#/](images/url-routing-home.png)
Default chess board at `/#/`.

![Game browser at /#/games](images/url-routing-games.png)
Game History browser opened via `/#/games`.

![Replay mode at /#/replay?gameid=141](images/url-routing-replay.png)
Replay mode loaded via `/#/replay?gameid=141` — blue border, move list, and replay controls.

## Configuration

No user-facing settings. The router auto-detects whether the app is served at `/` (dev) or `/chess/` (production) using the URL pathname.

## Integration

- **[[Feature: Game Browser]]** — routes `/games`, `/history`, `/live` open the browser with filter presets
- **[[Feature: Review on Main Board]]** — route `/replay?gameid=<id>` calls `enterReplayMode()`
- **[[Feature: Server Sync]]** — `db.getGame(id)` fetches game data for the `?gameid=` parameter
- **chess-api** — SPA catch-all in `index.js` serves `index.html` for path-based URLs in dev mode

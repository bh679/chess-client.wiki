[[Home]] · [[Features]] · Post-Game Shared Review

# Feature: Post-Game Shared Review

**Status:** Implemented | **Module:** `js/app.js`, `js/arrows.js`, `js/board.js`, `js/multiplayer.js` | **Category:** Game Modes / Analysis

## Overview

After a multiplayer game ends, both players automatically enter a shared review board where they can navigate through moves together, share annotation arrows in real-time, and run analysis that is visible to both players. Video chat persists through the transition so players can discuss the game.

## User-Facing Behaviour

- Video chat stays active after a multiplayer game ends (no longer cuts off immediately)
- When one player enters review mode, the other player automatically enters it too
- No "abandon game" confirmation prompt appears after a finished game
- Both players see a synchronized review board — navigating to a different move updates both screens
- Right-click drag arrows drawn by either player are visible to both in distinct colors:
  - Green arrows for white player's annotations
  - Purple arrows for black player's annotations
- Engine analysis started by one player is shared with the other (the peer's analysis is suppressed to avoid duplicates)
- Engine analysis is re-shared when the peer joins review, so cached analysis is never missed
- Arrow annotations work correctly on both white's and black's flipped board views
- Toggling an arrow off (drawing it again) correctly removes it from both players' boards

## Technical Details

### File: `js/app.js`

Key state variables for shared review:
- `sharedReviewActive` — true when both players are in review mode
- `isRemoteNavigation` — prevents echo loops when receiving navigation sync
- `lastMultiplayerGameRecord` — stores the game record after multiplayer game ends for auto-enter

Key integrations:
- `mp.onReviewEntered` — auto-calls `enterReplayMode()` for the peer; re-shares cached analysis with newly joined peer
- `mp.onReviewNavigate` — syncs ply position, uses `isRemoteNavigation` flag to prevent echo
- `mp.onReviewArrow` — adds/removes peer arrows via `ArrowOverlay`
- `mp.onReviewAnalysis` — applies shared analysis results from peer
- Video teardown removed from `onGameEnd`; replaced with `onVideoEnded` for graceful cleanup

### File: `js/arrows.js`

Three-tier SVG rendering stack: engine arrows (bottom) → peer arrows (middle) → user arrows (top).

| Method | Purpose |
|--------|---------|
| `addPeerArrow(from, to, side)` | Draw a peer's arrow in green (white) or purple (black) |
| `removePeerArrow(from, to, side)` | Remove a specific peer arrow |
| `clearPeerAnnotations(side?)` | Clear all peer arrows, optionally filtered by side |
| `setFlipped(flipped)` | Update coordinate mapping for flipped board orientation |

### File: `js/board.js`

- Arrow callback hooks (`onUserArrowDrawn`, `onUserHighlightToggled`) fire when user draws annotations; `onUserArrowDrawn` now receives an `action` param (`'added'`/`'removed'`) for accurate peer sync
- `setFlipped()` propagates flip state to ArrowOverlay
- `_buildGrid()` re-appends the arrow overlay SVG after clearing the container (prevents SVG destruction on board flip)

### File: `js/multiplayer.js`

Eight new send methods and eight callback properties for all review message types: `review_enter`, `review_navigate`, `review_arrow`, `review_clear_arrows`, `review_analysis_started`, `review_analysis`, `review_exit`, `video_end`.

## Configuration

No new configuration. Uses existing WebSocket connection for review sync messages.

## Integration

- **chess-api** `rooms.js` — server-side review state tracking and message relay (see [[Feature: Shared Review Relay]])
- **chess-api** `ws.js` — routes all `review_*` and `video_end` message types
- **Video Call Mode** — video persistence relies on existing WebRTC infrastructure; only the teardown timing changed
- **Arrow Overlays** — extended with peer layer; existing engine and user arrows unchanged
- **Video Board Squares** (elastic-liskov) — designed to be compatible; video persistence benefits both features

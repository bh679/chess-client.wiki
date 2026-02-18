[[Home]] · [[Roadmap]] · Review on main board

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Replay games directly on the main board instead of inside a modal overlay, providing a more immersive review experience using the full-size board.

## Workflow
1. User opens the Game History browser and selects a game
2. Instead of (or in addition to) the current modal replay viewer, user clicks "Review on Board"
3. The main board switches to replay mode — no new game is active
4. The existing player bars show the game's player info (names, ELO, time control)
5. Playback controls (step forward/back, play/pause, jump) appear below the board
6. Move list appears alongside the board using the existing game info area
7. User can step through moves, with the main board rendering each position
8. Clicking "New Game" exits replay mode and returns to normal play

## Repos Affected
- `bh679/Chess` — replay mode state management, main board integration

## Implementation Approach

### 1. Add replay mode to `js/app.js`
Introduce a mode flag `isReplayMode` in the app orchestrator:

- When entering replay mode:
  - Store the current game state (or just note that no active game is running)
  - Load the selected game's data via `database.getGame(id)`
  - Set `isReplayMode = true`
  - Disable AI, timer, and move input
  - Update player bars with the historical game's player info
  - Render the starting position on the main board
  - Show playback controls (reuse or adapt from `replay.js`)
- When exiting replay mode:
  - Set `isReplayMode = false`
  - Call `startNewGame()` to restore normal play state
  - Hide playback controls

### 2. Playback controls
Add playback control buttons to the DOM (hidden by default, shown in replay mode):
- ⏮ Jump to start
- ◀ Step back
- ▶/⏸ Play/Pause (auto-advance using move timestamps)
- ▶ Step forward
- ⏭ Jump to end
- Keyboard: ArrowLeft/Right for step, Space for play/pause, Home/End for jump

### 3. Move list display
- Render the game's move list in the status/info area below the board
- Color-code moves if analysis data is available (ties into [[Analysis Review]])
- Highlight the current move position
- Clicking a move jumps to that position

### 4. Board rendering
- Use `game.chess.load(fen)` to set each position
- Call `board.render()` to update the main board
- Highlight the last move (from/to squares) as in normal play

### 5. Integration with browser.js
- Add a "Review on Board" button/option when clicking a game in `GameBrowser`
- This calls a new `app.enterReplayMode(gameId)` function
- The existing modal `ReplayViewer` remains available as an alternative

## Dependencies
- None — uses existing board, game, and database infrastructure

## Files Likely Affected

### Chess (client)
- `js/app.js` — replay mode state, `enterReplayMode()`/`exitReplayMode()`, playback controls
- `js/board.js` — disable input during replay mode
- `js/browser.js` — add "Review on Board" option for games
- `index.html` — playback control buttons (hidden by default)
- `css/style.css` — playback control styling, replay mode indicators

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (replay mode flag in app.js, reuse main board)
- [ ] Playback controls design
- [ ] UX flow (browser → "Review on Board" → main board replay)
- [ ] Files affected
- [ ] Priority is appropriate

### Notes
_This feature coexists with the existing modal ReplayViewer — it's an alternative, not a replacement. The modal viewer is still useful for quick previews without leaving the current game._

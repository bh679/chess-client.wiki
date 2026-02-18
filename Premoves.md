[[Home]] · [[Roadmap]] · Premoves

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Allow players to queue a move before their opponent has moved, executed instantly when it becomes their turn. Essential for timed games where speed matters.

## Workflow
1. While waiting for the opponent (AI or human) to move, player clicks a piece and target square
2. The premove is shown visually — highlighted squares and a translucent piece on the target
3. When the opponent moves, the premove is validated against the new position
4. If still legal: executed instantly (no delay)
5. If illegal (opponent's move invalidated it): premove is cancelled with a brief visual indicator
6. Player can cancel a queued premove with right-click or Escape

## Repos Affected
- `bh679/Chess` — premove queue logic, visual overlay, execution on opponent move

## Implementation Approach

### 1. Premove state in `js/board.js`
Add premove management to the Board class:

- **`_premove`** — stored as `{ from, to, promotion }` or `null`
- **`_setPremove(from, to)`** — queue a premove:
  - Don't validate legality at queue time (the position will change)
  - Store the premove object
  - Render visual indicators (highlighted squares, ghost piece)
- **`_clearPremove()`** — remove premove and clear visuals
- **`_executePremove()`** — called after opponent moves:
  - Check if `game.getLegalMoves(from)` includes `to` in the new position
  - If legal: execute the move (same flow as normal `_executeMove`)
  - If illegal: call `_clearPremove()` and flash an indicator
  - Check for promotion before executing

### 2. Input handling changes in `js/board.js`
Currently, clicks during the opponent's turn are blocked (when AI is enabled). Change this:

- When it's not the player's turn AND premoves are enabled:
  - Allow piece selection and target clicks, but route to `_setPremove()` instead of `_executeMove()`
  - Show legal moves from the current position (even though it's not the player's turn) — these are approximate since the position will change
  - Right-click or Escape: cancel premove
- Drag-and-drop: same flow — drag during opponent's turn sets a premove

### 3. Execution trigger in `js/app.js`
After each opponent move (AI or multiplayer):
- Call `board.executePremove()` before checking if it's AI's turn again
- The premove should execute with zero delay to give the speed advantage
- After premove execution, the normal move callback fires (save to DB, switch timer, etc.)

### 4. Visual indicators
- **Premove highlight:** source and target squares get a distinct color (e.g., semi-transparent blue) different from the normal selection green
- **Ghost piece:** show a 50% opacity piece image on the target square
- **Cancel indicator:** brief flash/shake if premove becomes illegal

### 5. Settings toggle
- Add a "Premoves" toggle in the settings panel (on by default)
- Store preference in localStorage
- When disabled: input during opponent's turn is blocked as before

## Dependencies
- None — works with the existing `board.js` move system and AI callback
- Enhanced by: [[Online Multiplayer]] — premoves are most valuable in timed multiplayer games

## Files Likely Affected

### Chess (client)
- `js/board.js` — premove state, input handling during opponent turn, visual indicators, `executePremove()`
- `js/app.js` — call `executePremove()` after opponent move, settings toggle
- `index.html` — premoves toggle in settings panel
- `css/style.css` — premove highlight color, ghost piece opacity, cancel animation

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (queue in board.js, execute on opponent move callback)
- [ ] Visual design (blue highlights, ghost piece)
- [ ] Single premove only (no multiple premoves in sequence for v1)
- [ ] Files affected
- [ ] Priority is appropriate

### Notes
_Multiple premoves in sequence (queuing a series of moves) is an advanced feature that can be added later. The initial version supports a single queued premove._

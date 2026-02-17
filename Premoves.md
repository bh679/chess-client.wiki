**Status:** Idea | **Priority:** Medium

Allow players to queue a move before their opponent has moved, executed instantly when it becomes their turn.

## Features
- **Click-to-queue** a move while waiting for opponent
- Premove shown as a translucent/highlighted piece on the target square
- Automatically executed when opponent moves (if still legal)
- Cancelled if the premove becomes illegal after opponent's move
- Multiple premoves in sequence (optional, advanced)
- Right-click or Escape to cancel queued premove

## Implementation Notes
- Store premove as `{ from, to, promotion }` pending object
- On opponent move: validate premove legality, if legal execute immediately, if illegal clear and alert
- Visual: ghost piece overlay or highlighted squares showing the queued move
- Important for timed games against AI where speed matters

## Dependencies
- Works with existing `board.js` move system
- Needs integration with AI move callback in `app.js`

## Files Likely Affected
- `js/board.js` — premove queue logic, visual overlay
- `js/app.js` — execute premove after AI responds
- `css/style.css` — premove highlight styles
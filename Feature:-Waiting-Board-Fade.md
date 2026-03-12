[[Home]] · [[Features]] · Waiting Board Fade

# Feature: Waiting Board Fade

The board fades to 30% opacity and becomes non-interactive as soon as the host creates a room — matching the existing lobby behaviour once an opponent has joined.

## Behaviour

- **Before this fix:** board was fully interactive while waiting for an opponent; pieces could be moved and the board was at full opacity
- **After this fix:** board enters `lobby-active` state immediately on room creation — pieces fade to 30%, squares become non-interactive, and the starting position is rendered oriented to the host's colour
- Cancelling via the New Game button restores the board to full opacity and interactive state

## Implementation

`js/app.js` — `onRoomCreated` handler:
- Adds `lobby-active` CSS class to the board element
- Renders starting position (`game.newGame(false)`) and orients to host colour

`js/app.js` — `startNewGame()`:
- Removes `lobby-active` and hides the lobby panel, ensuring a clean board state when the user cancels a waiting room by starting a local game

The `lobby-active` CSS class (already defined in `style.css`) sets piece opacity to `0.3` and `pointer-events: none` on squares.

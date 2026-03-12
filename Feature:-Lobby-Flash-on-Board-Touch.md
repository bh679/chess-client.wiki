[[Home]] · [[Features]] · Lobby Flash on Board Touch

# Feature: Lobby Flash on Board Touch

**Status:** Implemented | **Module:** `js/app.js`, `css/style.css` | **Category:** UX

## Overview

When a player taps or clicks the chess board during the pre-game lobby, the lobby panel below the board briefly pulses with a glowing border ring. This draws attention to the Ready button for users who instinctively interact with the board before noticing the lobby panel.

## User-Facing Behaviour

- Tapping or clicking the board during the lobby state triggers a 0.6s glowing border animation on the lobby panel
- The animation re-triggers on every tap (force-reflows to restart cleanly)
- Once both players are ready and the game starts, board clicks no longer trigger the flash

## Technical Details

### File: `js/app.js`

A `pointerdown` listener on `boardEl` checks for the `lobby-active` class (added by `mp.onLobbyJoined`) before triggering the flash:

```javascript
boardEl.addEventListener('pointerdown', () => {
  if (!boardEl.classList.contains('lobby-active')) return;
  const panel = document.getElementById('lobby-panel');
  if (!panel || panel.classList.contains('hidden')) return;
  panel.classList.remove('flash');
  void panel.offsetWidth; // force reflow to restart animation
  panel.classList.add('flash');
});
```

Because `.board.lobby-active .square` has `pointer-events: none`, pointer events on squares bubble up to the board container where this listener fires.

### File: `css/style.css`

```css
@keyframes lobby-panel-flash {
  0%   { box-shadow: none; }
  30%  { box-shadow: 0 0 0 3px var(--accent, #f0a500); }
  100% { box-shadow: none; }
}
.lobby-panel.flash {
  animation: lobby-panel-flash 0.6s ease-out forwards;
}
```

## Screenshots

![Lobby panel flashing with glowing border ring after board tap](images/lobby-flash-active.png)

Lobby panel with glowing accent-colour border ring, triggered by tapping the board. Pieces are at 30% opacity (lobby-active state).

## Integration

- Listens on `boardEl` (set up in `app.js` during initial load)
- Reads `lobby-active` class managed by `mp.onLobbyJoined` / `mpUI.hideLobbyPanel`
- Applies `flash` class to `#lobby-panel` (managed by `multiplayer-ui.js`)

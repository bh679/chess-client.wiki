[[Home]] · [[Features]] · TC Odds You Opponent Labels

# Feature: TC Odds You Opponent Labels

**Status:** Implemented | **Module:** `js/multiplayer-ui.js` | **Category:** Multiplayer / Time Controls

## Overview

When the custom time control modal is opened from the multiplayer lobby with "Different time per player" enabled, the per-player time labels now show **"Your time (min):"** and **"Opponent's time (min):"** based on the player's assigned color, instead of always showing "White minutes:" / "Black minutes:".

## User-Facing Behaviour

- White player opening the custom TC modal in the lobby sees: `Your time (min):` / `Opponent's time (min):`
- Black player sees: `Opponent's time (min):` / `Your time (min):`
- On modal close (OK or Cancel), labels reset to `White minutes:` / `Black minutes:` for non-lobby use (single-player, shared device)

## Technical Details

### File: `js/multiplayer-ui.js`

In the `inlineTcSelect` `change` event listener, when `value === 'custom'`, the player's color is read from `_lobbyState?.color ?? mp.color` and the labels are updated before showing the modal:

```js
const playerColor = this._lobbyState?.color ?? this.mp.color;
if (playerColor === 'w') {
  whiteLabel.textContent = 'Your time (min):';
  blackLabel.textContent = "Opponent's time (min):";
} else if (playerColor === 'b') {
  whiteLabel.textContent = "Opponent's time (min):";
  blackLabel.textContent = 'Your time (min):';
}
```

The underlying input IDs (`custom-white-minutes`, `custom-black-minutes`) and TC string format (`wMin/bMin+increment`) are unchanged — only the display labels are updated.

## Integration

- Label reset on close is handled by existing code in `app.js` (`customTimeOk` and `customTimeCancel` handlers)
- Works in both waiting state (creator) and full lobby state (both players joined), since `mp.color` is set on `room_created`

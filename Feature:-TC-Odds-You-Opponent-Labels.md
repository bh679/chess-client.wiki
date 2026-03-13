[[Home]] · [[Features]] · TC Odds You Opponent Labels

# Feature: TC Odds You Opponent Labels

**Status:** Implemented | **Module:** `js/multiplayer-ui.js` | **Category:** Multiplayer / Time Controls

## Overview

When the custom time control modal is opened from the multiplayer lobby with "Different time per player" enabled, the per-player time labels always show **"Your time (min):"** on top and **"Opponent's time (min):"** below — regardless of the player's color or whether a color has been assigned yet.

## User-Facing Behaviour

- Labels are stable: "Your time (min):" always on top, "Opponent's time (min):" always below
- Labels do not change when the player swaps colors in the lobby
- On modal close (OK or Cancel), labels reset to `White minutes:` / `Black minutes:` for non-lobby use

## Technical Details

### File: `js/multiplayer-ui.js`

When `value === 'custom'` in the `inlineTcSelect` change handler, labels are set unconditionally (no color check):

```js
document.getElementById('custom-white-label').textContent = 'Your time (min):';
document.getElementById('custom-black-label').textContent = "Opponent's time (min):";
```

`applyCustomTc` sends the entered values as-is without color-based reordering, since color may not be defined when the TC is set (e.g. single player in waiting room):

```js
applyCustomTc(yourMin, opponentMin, increment) {
  const tcString = yourMin === opponentMin
    ? `${yourMin}+${increment}`
    : `${yourMin}/${opponentMin}+${increment}`;
  ...
}
```

## Integration

- Label reset on close is handled by existing code in `app.js` (`customTimeOk` and `customTimeCancel` handlers)
- The creator is always assigned as `room.white` on the server, so "Your time" input maps correctly to the white clock by default

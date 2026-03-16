[[Home]] · [[Features]] · Odds Lobby TC Shortcut

# Feature: Odds Lobby TC Shortcut

**Status:** Implemented | **Module:** `index.html`, `js/multiplayer-ui.js` | **Category:** Timers

## Overview

Adds "Odds..." as a dedicated option in the lobby/waiting room time control dropdown. Selecting it opens the Custom Time Control modal with "Different time per player" pre-checked and the per-player time fields already visible — skipping the manual checkbox step.

## User-Facing Behaviour

- "Odds..." appears in the lobby TC dropdown between "No Timer" and "Custom..."
- Selecting "Odds..." opens the Custom Time Control modal with:
  - "Different time per player" checkbox already checked
  - "Your time (min)" and "Opponent's time (min)" fields visible immediately
- Selecting "Custom..." still opens the modal with the checkbox unchecked (unchanged behaviour)

## Technical Details

### File: `index.html`

Added `<option value="odds">Odds...</option>` to `#lobby-tc-select` before the existing "Custom..." option.

### File: `js/multiplayer-ui.js`

Updated `inlineTcSelect` change handler to detect `value === 'odds'`, pre-check `#custom-odds-toggle`, toggle field visibility, then open the modal — matching the existing custom TC flow.

## Integration

Works alongside the existing [[Feature: Custom Time Controls for Friend Games]] and [[Feature: TC Odds You Opponent Labels]] features. The modal flow, value format (`yourSec|increment|oppSec`), and label assignment are unchanged.

[[Home]] · [[Features]] · Odds TC Player-Relative Refactor

# Feature: Odds TC Player-Relative Refactor

**Status:** Implemented | **Module:** `js/app.js`, `js/multiplayer-ui.js`, `js/replay.js` | **Category:** Time Controls

## Overview

Refactored the odds time control system from color-based naming (white/black) to player-relative naming (creator/opponent). The previous implementation used a fragile "swap hack" that reversed the TC string when the creator was randomly assigned black. This refactor eliminates that hack by storing clocks as creator/opponent pre-game and mapping to w/b only at game start.

## User-Facing Behaviour

- Custom time modal shows **"Your time" / "Opponent's time"** for bot, online, and friend games
- Custom time modal shows **"Player 1 time" / "Player 2 time"** for local (shared device) games
- Lobby TC display shows player-relative format: **"You: 10min / Opp: 5min"** — each player sees their own time first
- Display label format changed from "Custom W10 / B5 +3" to **"Custom 10/5+3"**
- No references to "White" or "Black" in any time control UI

## Technical Details

### File: `index.html`

HTML IDs renamed from color-based to player-relative:

| Old ID | New ID |
|--------|--------|
| `custom-white-minutes` | `custom-your-minutes` |
| `custom-black-minutes` | `custom-opponent-minutes` |
| `custom-white-label` | `custom-your-label` |
| `custom-black-label` | `custom-opponent-label` |

### File: `js/app.js`

- Variables renamed to match new HTML IDs
- Context-dependent label logic: checks `newGameMenu.getMode()` to determine which labels to show
- Timer configuration uses `isCreator` flag from server to map odds times to correct clock side
- `parseReplayTimeControl()` updated for new format with legacy fallback

### File: `js/multiplayer-ui.js`

- Added `isCreator()` getter for player identity
- Lobby TC display shows player-relative odds format
- Label-setting uses new element IDs

### File: `js/new-game-menu.js`

- Added `getMode()` public method returning `'bot'|'local'|'online'|'friend'|null`

### File: `js/replay.js`

- Updated odds TC parsing regex for new `"10/5+3"` format
- Legacy `"Custom W10 / B5 +2"` format still supported via fallback
- `blackBaseSec` renamed to `secondPlayerBaseSec`

## Screenshots

![Custom TC modal in bot mode showing "Your time" / "Opponent's time"](images/odds-tc-refactor-bot.png)

![Custom TC modal in local mode showing "Player 1 time" / "Player 2 time"](images/odds-tc-refactor-local.png)

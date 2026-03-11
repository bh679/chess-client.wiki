[[Home]] · [[Features]] · Custom Time Controls for Friend Games

# Feature: Custom Time Controls for Friend Games

**Status:** Implemented | **Module:** `js/new-game-menu.js`, `js/app.js`, `index.html` | **Category:** Time Controls

## Overview

Extends the "Play with Friend" game creation flow to support custom time controls. Players can set any minutes+increment combination (not just the preset list), and optionally enable "time odds" mode to give each player a different amount of time. The server correctly assigns clocks after random color assignment, so your chosen time follows you regardless of which color you receive.

## User-Facing Behaviour

- In the New Game Wizard → Vs Friend step, the Time Control dropdown includes a **"Custom..."** option at the bottom
- Selecting **Custom...** opens the existing custom time modal (same modal used for local/bot games)
- In the modal, checking **"Different time per player"** reveals two inputs labelled **"Your time (min):"** and **"Opponent's time (min):"** — not "White/Black minutes", since colors are assigned randomly
- Clicking **OK** inserts a labelled custom option into the dropdown (e.g. **"Custom 8+10"** or **"Custom W10/B5+0"**) and returns to the friend step
- Clicking **Cancel** returns to the friend step with the previous time control unchanged
- Custom symmetric TC (`"X+Y"`) behaves identically to built-in presets — both players get the same time
- Custom asymmetric TC (`"W/B+inc"`) gives each player a different starting time; the server maps "your time" to your actual color after the random flip

## Technical Details

### File: `index.html`

- Added `<option value="custom">Custom...</option>` to `#ng-friend-tc` select
- Added `id="custom-white-label"` and `id="custom-black-label"` on the odds input label spans (JS swaps their text based on context)

### File: `js/new-game-menu.js`

| Addition | Purpose |
|---|---|
| `_pendingFriendCustomTime` flag | Tracks whether the custom modal was opened from the friend flow |
| Change listener on `friendTcSelect` | Detects `value === 'custom'`, sets flag, closes wizard, fires `_onCustomTime` |
| `hasPendingFriendCustomTime()` | Returns the flag |
| `resumeFriendWithCustomTc(wMin, bMin, increment)` | Builds TC string, inserts custom option, reopens wizard at friend step |
| `resetFriendCustomTime()` | Clears flag, reverts dropdown to `5+0`, reopens wizard at friend step |

### File: `js/app.js`

- `onCustomTime` callback: if friend pending, swaps label text to "Your time" / "Opponent's time" before showing modal; restores to "White/Black minutes" on close
- `customTimeOk` handler: checks `hasPendingFriendCustomTime()` first; if true, calls `resumeFriendWithCustomTc()` and returns (bypasses local game start)
- `customTimeCancel` handler: checks `hasPendingFriendCustomTime()` first; if true, calls `resetFriendCustomTime()` and returns
- Multiplayer timer setup: added `tcOddsMatch` regex (`/^(\d+)\/(\d+)\+(\d+)$/`) to parse asymmetric TC and call `timer.configure(wMin*60, inc, bMin*60)`

### File: `chess-api/rooms.js`

| Change | Purpose |
|---|---|
| `parseTimeControl()` extended | Handles both `"X+Y"` (symmetric) and `"W/B+inc"` (asymmetric) formats, returning `{ whiteMinutes, blackMinutes, increment }` |
| `createRoom()` updated | Uses `whiteMsBase`/`blackMsBase` separately; stores `creatorSessionId` on room |
| `joinRoom()` clock swap | After random color flip, if creator ends up as black with an asymmetric TC, swaps `clocks.w`/`clocks.b` and reverses the TC string so the client receives correct per-color initial times |
| Rematch path fixed | Updated stale `tc.minutes` reference to `tc.whiteMinutes`/`tc.blackMinutes` |

## New TC Format

| Game type | Format | Example | Meaning |
|---|---|---|---|
| Symmetric (existing) | `"X+Y"` | `"10+0"` | Both players get X min, Y sec increment |
| Asymmetric (new) | `"W/B+inc"` | `"10/5+3"` | White W min, Black B min, inc sec increment |

## Configuration

No settings or defaults — the custom values are chosen by the room creator each time. The selected TC is sent to the server as the `timeControl` field in `create_room`.

## Integration

- Reuses `#custom-time-modal` (existing modal for local/bot games) — no new UI elements
- Extends `NewGameMenu` state machine with the `_pendingFriendCustomTime` flag
- Server clock sync (`clock_update` messages) send `{ w, b }` ms values, so the client timer is corrected on the first move regardless of initial client-side configuration — low risk for odds games

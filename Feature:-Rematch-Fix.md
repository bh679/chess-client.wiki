[[Home]] · [[Features]] · Rematch Fix

# Feature: Rematch Fix

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `chess-api/rooms.js` | **Category:** Multiplayer

## Overview

Fixed a bug where the rematch button could get stuck showing "Accept" after a player had accepted a rematch in a previous game. Clicking "Accept" without a pending offer caused the server to start a new game unilaterally. Additionally, each rematch now creates a fresh room with a new ID, giving a clean slate instead of resetting the existing room in place.

## User-Facing Behaviour

- After any game ends, the rematch button always shows "Rematch" — regardless of what it showed in the previous game
- Offering and accepting a rematch starts a new game in a brand-new room (the room link changes)
- Game settings (time control, variant, camera mode) are preserved across rematches
- Colors are swapped each rematch (same as before)
- Multiple rematches in sequence all work correctly

## Technical Details

### File: `js/multiplayer-ui.js`

`showRematchControls()` now explicitly resets the button text:

```js
showRematchControls() {
  this.rematchControls.classList.remove('hidden');
  this.rematchStatus.textContent = '';
  this.rematchOfferBtn.textContent = 'Rematch';   // ← added
  this.rematchOfferBtn.classList.remove('hidden');
}
```

**Root cause:** When Player B accepted a rematch, the button text changed to "Accept". On the next game-over, `showRematchControls()` was called again but didn't reset the text — so Player B's button still read "Accept". Clicking it sent `rematch_respond {accept: true}` to the server with no pending offer, which the server interpreted as an accepted rematch and started a new game unilaterally.

### File: `chess-api/rooms.js` — `handleRematchResponse()`

Replaced the in-place room reset with full new-room creation:

| Step | What happens |
|------|-------------|
| 1 | `clearTimeout(room.cleanupTimer)` |
| 2 | Create `newRoom` with `generateRoomCode()` ID |
| 3 | Swap colors: oldBlack → white, oldWhite → black |
| 4 | Copy settings: `timeControl`, `chess960`, `camMode`, `videoEnabled`, `creatorSessionId`, `colorPreference` |
| 5 | Fresh `Chess` instance (or Chess960 FEN) |
| 6 | Recalculate clocks from `timeControl` |
| 7 | `rooms.set(newRoom.id, newRoom)` |
| 8 | Update `sessionRooms` for both players |
| 9 | `rooms.delete(room.id)` — clean up old room |
| 10 | Create DB game record |
| 11 | Send `rematch_start` with new `roomId` to both players |

The client already updates `this.roomId` when it receives `rematch_start`, so no client changes were needed for the new-room approach.

## Configuration

No configuration — this is a bug fix with no user-configurable settings.

## Integration

- **`multiplayer-ui.js`** — `showRematchControls()` called by `MultiplayerUI` when game ends
- **`chess-api/rooms.js`** — `handleRematchResponse()` called when either player sends `rematch_respond`
- **`multiplayer.js`** — client handles `rematch_start` event and updates `this.roomId` to the new room

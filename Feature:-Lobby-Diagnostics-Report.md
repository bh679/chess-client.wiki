[[Home]] · [[Features]] · Lobby Diagnostics Report

# Feature: Lobby Diagnostics Report

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Observability

## Overview

Diagnostic events are flushed with the room code immediately when the lobby is set up (room created or joined). This ensures that if an issue is reported from the lobby before a game starts, the report appears on the diagnostics dashboard — it was previously invisible because lobby sessions had no game ID.

## User-Facing Behaviour

- Submitting an issue report from the lobby flag button now always appears on the diagnostics dashboard
- The diagnostics dashboard nav shows a "Room XXXX" entry for any lobby session, even if no game was ever started
- Clicking a Room entry in the nav shows the lobby lifecycle events and any issue reports for that room

## Technical Details

### File: `js/app.js`

In `mp.onRoomCreated` and `mp.onLobbyJoined`, `diagnostics.setContext(null, payload.roomId)` is now called immediately, followed by a `lobby_created` or `lobby_joined` lifecycle event and an immediate `diagnostics.flush()`. This writes all buffered events to the server with the room code attached.

**Before:** Diagnostic events in the lobby had `gameId: null, roomCode: null` → invisible to the dashboard.
**After:** Diagnostic events in the lobby have `gameId: null, roomCode: "XXXX"` → visible via room-scoped dashboard view.

[[Home]] · [[Features]] · Cam Button Lobby Sync

# Feature: Cam Button Lobby Sync

**Status:** Implemented | **Module:** `js/app.js`, `js/multiplayer-ui.js` | **Category:** Video Call / Multiplayer

## Overview

Fixes the lobby cam mode button so that changes made by either player are correctly reflected on both ends — both the button UI and the live video display. Previously, cam mode was local-only and the other player's display was never updated.

## User-Facing Behaviour

- Joining player sees the room creator's cam mode selection (not always "Board - Face")
- Clicking the cam button in the lobby updates the other player's cam button in real time
- The actual video display (board-face vs king-cam vs hidden) switches on both ends when the mode changes
- Works symmetrically — either player can change the cam mode

## Technical Details

### Three bugs fixed

**1. Server not accepting cam changes** (`chess-api/rooms.js`):
- `'camMode'` was missing from `validFields` in `handleSettingChange` — changes were silently dropped
- Added handler to store `room.camMode` and update `room.videoEnabled`
- Added `'split-cam'` to valid cam modes in `createRoom`
- Added `camMode` to `updatedSettings` broadcast and `lobby_joined` payloads

**2. Client not sending cam changes** (`js/app.js`):
- `onCamChange` only updated local state; never called `mp.proposeSetting('camMode', mode)`
- Added the emit call

**3. Video not switching on remote change** (`js/app.js`):
- Extracted `applyCamMode(mode)` function containing the video switching logic (videoBoard/kingCam enable/disable)
- Called from both local click (`onCamChange`) and received setting (`onSettingChanged`)
- When switching away from board-face, restored the raw camera track to WebRTC via `videoChat.replaceVideoTrack(rawTrack)` — videoBoard had replaced it with a stopped canvas stream

**4. Button not initialised from room settings** (`js/multiplayer-ui.js`):
- `showLobby` always reset cam button to `'board-face'`; now reads from `payload.settings.camMode`
- Added `syncCamMode(mode)` method to update button text and `data-mode`

### File: `js/app.js`

| Change | Detail |
|--------|---------|
| `applyCamMode(mode)` | New shared function for video switching, called by local click and remote setting |
| `onCamChange` | Added `mp.proposeSetting('camMode', mode)` |
| `onSettingChanged` | Added camMode block: update `activeCamMode`, call `syncCamMode`, call `applyCamMode` |
| Raw track restore | After `videoBoard.disable()`, restores `videoChat._localStream` video track to WebRTC sender |

### File: `js/multiplayer-ui.js`

| Change | Detail |
|--------|---------|
| `syncCamMode(mode)` | New method — updates button `data-mode` and `textContent` |
| `showLobby` | Initialises cam button from `payload.settings?.camMode` instead of hardcoding `'board-face'` |

## Integration

- **`MultiplayerClient`** (`js/multiplayer.js`): `proposeSetting('camMode', mode)` sends the change; `onSettingChanged` receives it
- **`VideoBoard`** (`js/video-board.js`): disabled/enabled by `applyCamMode`; its `onCroppedStreamReady` → `videoChat.replaceVideoTrack` is the reason the raw track must be restored on disable
- **`KingCam`** (`js/king-cam.js`): enabled/disabled by `applyCamMode`
- **`VideoChat`** (`js/video-chat.js`): `replaceVideoTrack(track)` used to restore raw camera track after videoBoard stops its canvas stream
- **`chess-api/rooms.js`**: stores `room.camMode`, broadcasts via `setting_changed` and `lobby_joined`

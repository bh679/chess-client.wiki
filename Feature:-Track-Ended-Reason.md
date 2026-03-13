[[Home]] · [[Features]] · Track Ended Reason

# Feature: Track Ended Reason

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Diagnostics

## Overview

The `local_track_ended` WebRTC diagnostic event now includes a `reason` field that captures why a local video track ended. This helps diagnose camera drops in production, particularly the silent drops that occur on iOS Safari when the app is backgrounded.

## User-Facing Behaviour

- No visible UI changes — this is a diagnostic instrumentation improvement.
- The diagnostics dashboard will show `reason` alongside each `local_track_ended` event.

## Technical Details

### File: `js/app.js`

| Addition | Purpose |
|----------|---------|
| `_userStoppedCamera` flag | Set to `true` before `videoChat.stop()` calls triggered by the user (preview cancel, end call), so `onended` can classify the reason as `"user"` |
| `visibilitychange` listener | Records `lastHiddenAt` timestamp when the page goes hidden; used to detect iOS backgrounding |
| `track.onmute` handler | Fires when the system mutes the track (iOS interruption); logs `local_track_muted` event and sets `pendingMuteReason = "muted"` |
| `track.onended` with reason | Resolves reason by priority: `user` → `muted` → `visibility` (hidden within 2s) → `ended` |

### Reason Values

| Reason | When |
|--------|------|
| `"user"` | User clicked Cancel or End Call |
| `"muted"` | `track.onmute` fired immediately before `onended` (iOS backgrounding) |
| `"visibility"` | Page became hidden within 2 seconds of track ending |
| `"ended"` | Default — cause unknown |

### New Diagnostic Event

`local_track_muted { kind: "video" }` — logged when the track is muted by the system, even if it doesn't subsequently end.

## Integration

- `videoUI.onPreviewCancel` — sets `_userStoppedCamera = true` before `videoChat.stop()`
- `videoUI.onEndCall` — sets `_userStoppedCamera = true` before `videoChat.stop()`
- `videoChat.onLocalStream` — attaches `onmute` and `onended` handlers to each video track

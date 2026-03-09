[[Home]] · [[Features]] · WebRTC ICE Fix

# Feature: WebRTC ICE Fix

**Status:** Implemented | **Module:** `js/video-chat.js`, `js/app.js` | **Category:** Multiplayer / Video

## Overview

Fixes a race condition in the WebRTC signaling flow that caused the P2P connection to silently fail — resulting in only the local player's camera appearing on the board and no audio. Also adds a server-side endpoint for optional TURN relay server credentials.

## User-Facing Behaviour

- Both players now see each other's camera on the board during multiplayer board-face games
- Voice (audio) now works between players
- Players on restrictive networks (symmetric NAT) can use a TURN relay server when configured

## Technical Details

### Bug 1 — ICE Candidate Race Condition

`handleIceCandidate` previously called `addIceCandidate` immediately. Both `handleAnswer` and `handleOffer` `await setRemoteDescription(sdp)` — an async operation. WebSocket messages are macrotasks; the `await` suspends the current handler, allowing other WebSocket messages (including `rtc_ice`) to be processed. If an ICE candidate arrived while `setRemoteDescription` was pending, `addIceCandidate` would fail with `InvalidStateError` (no remote description set) and the candidate was silently dropped.

**Fix:** `handleIceCandidate` now queues candidates in `_pendingIceCandidates[]` when `_remoteDescriptionReady` is false. After `setRemoteDescription` completes in `handleOffer` or `handleAnswer`, `_flushIceCandidates()` processes the queue.

### Bug 2 — No TURN Server

The original config used only Google STUN servers. STUN works for most home NATs but fails for symmetric NAT (enterprise networks, some ISPs). Without a TURN relay, the P2P connection stays in `checking` state indefinitely, `ontrack` never fires, and `onRemoteStream` is never called.

**Fix:** `fetchIceServers()` fetches `/api/chess/ice-servers` before starting a call. The server returns STUN servers by default; if `TURN_SECRET` and `TURN_URL` env vars are set, it also returns time-limited TURN credentials (HMAC-SHA1, 24h expiry, coturn REST API format).

## Files Changed

- `js/video-chat.js` — ICE queuing + `fetchIceServers()` + `_flushIceCandidates()`
- `js/app.js` — `await videoChat.fetchIceServers()` before `startCall` in `onVideoStart`

## Related

- Server endpoint: chess-api `routes/ice-servers.js` (`GET /api/chess/ice-servers`)
- [[Feature: Video Board Squares]]
- [[Feature: Video Call Mode]]

[[Home]] · [[Features]] · WebRTC ICE Race Fix

# Feature: WebRTC ICE Race Fix

**Status:** Implemented | **Module:** `js/video-chat.js` | **Category:** Multiplayer & Video

## Overview

Fixes a race condition where the non-initiator (responder) creates an `RTCPeerConnection` with STUN-only fallback — no TURN relay — causing ICE failure on mobile and NAT-heavy networks. The opponent's video never appeared; only the local camera feed was visible.

## User-Facing Behaviour

- Both players now see each other's video feed in multiplayer games with video enabled
- Fixes consistent ICE failure on iPhone/iOS Safari and other mobile devices
- No behaviour change for users on direct connections — the fix only adds a fast async guard

## Technical Details

### Root Cause

`app.js` wires up WebRTC signalling independently of the ICE server fetch:

```js
// Fires immediately when offer arrives — no ICE server guard:
mp.onRtcOffer = (payload) => videoChat.handleOffer(payload.sdp);

// Separately awaits ICE servers before startCall():
mp.onVideoStart = async (payload) => {
  if (!videoChat.hasIceServers()) await videoChat.fetchIceServers();
  await videoChat.startCall(payload.initiator);
};
```

The initiator fetches ICE servers, creates an offer, and sends it via WebSocket. The offer can arrive at the responder while `onVideoStart` is still suspended at `await fetchIceServers()`. `handleOffer()` then calls `_createPeerConnection()` with `this._iceServers = null`, falling back to STUN only.

Without TURN relay, ICE fails for peers behind NAT — particularly iPhone on cellular networks.

**Diagnostics evidence (pre-fix, Game 609):**
| Session | TURN relay candidates | ICE result |
|---------|----------------------|------------|
| Desktop (initiator) | 4 relay | checking |
| iPhone (responder) | **0 relay** | **failed** |

### Fix — `js/video-chat.js`

One line added at the top of the `if (!this._peerConnection)` block in `handleOffer()`:

```js
// Ensure ICE servers (including TURN) are fetched before creating the peer connection.
// The offer can arrive while onVideoStart is still awaiting fetchIceServers(), so we
// must guard here too — otherwise the responder gets STUN-only and ICE fails on mobile.
if (!this._iceServers) await this.fetchIceServers();
```

This mirrors the guard already present in `onVideoStart` and ensures both initiator and responder always create the `RTCPeerConnection` with TURN credentials.

### Key Method

| File | Method | Change |
|------|--------|--------|
| `js/video-chat.js` | `handleOffer(sdp)` | Added ICE server guard before `_createPeerConnection()` |

[[Home]] · [[Features]] · TURN Server Diagnostics

# Feature: TURN Server Diagnostics

**Status:** Implemented | **Module:** `js/video-chat.js`, `js/diagnostics.js` | **Category:** Diagnostics

## Overview

The client records detailed TURN server information in diagnostic events when video is enabled. This covers which TURN provider is active, which specific TURN server URLs are configured, and whether a relay candidate was successfully gathered — confirming the TURN server is reachable.

## User-Facing Behaviour

- No visible UI change for players
- Diagnostics dashboard (accessed by developers) shows the TURN provider name in the WebRTC summary bar (e.g., `TURN off [stun-only]` or `TURN [cloudflare] ✓ (2 relay)`)
- `ice_servers_config` event now includes `turnUrls` — the sanitized list of TURN server hostnames
- `turn_candidate_gathered` event fires when a relay ICE candidate is gathered, confirming TURN reachability

## Technical Details

### File: `js/video-chat.js`

`fetchIceServers()` parses both the new `{ iceServers, turnProvider }` response format and the legacy flat-array format. It extracts TURN server URLs, strips embedded credentials (all `turn:user:pass@host` formats), and passes sanitized URLs to `diagnostics.iceServersConfig()`.

The `onicecandidate` handler in `_createPeerConnection()` now detects relay-type candidates and calls `diagnostics.turnCandidateGathered()`.

### File: `js/diagnostics.js`

`iceServersConfig(count, hasTurn, turnProvider, turnUrls)` includes sanitized TURN URLs in the `ice_servers_config` event.

`turnCandidateGathered(protocol)` records a `turn_candidate_gathered` event when a relay ICE candidate is gathered.

### Diagnostic Events

| Event | When | Data |
|-------|------|------|
| `ice_servers_config` | ICE config fetched | `count`, `hasTurn`, `turnProvider`, `turnUrls[]` |
| `turn_candidate_gathered` | Relay candidate gathered | `protocol` (udp/tcp) |

**Diagnosing TURN failures:** If `ice_servers_config` shows `hasTurn: true` but no `turn_candidate_gathered` follows, the TURN server is unreachable for that session.

## Screenshots

![Diagnostics dashboard showing TURN provider](images/turn-diag-dashboard-with-provider.png)

The diagnostics dashboard displays `TURN off [stun-only]` in the WebRTC summary bar, and each `ice_servers_config` event row includes `"turnProvider":"stun-only"` in its data.

## Integration

- **Server** (`chess-api/routes/ice-servers.js`) provides the `turnProvider` field in the ICE servers response
- **Server** (`chess-api/routes/diagnostics-html.js`) displays the provider in the diagnostics dashboard
- Backward-compatible: handles both new object and legacy flat-array response formats

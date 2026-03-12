[[Home]] · [[Features]] · TURN Server Diagnostics

# Feature: TURN Server Diagnostics

**Status:** Implemented | **Module:** `js/video-chat.js`, `js/diagnostics.js` | **Category:** Diagnostics

## Overview

The client now records which TURN server provider is being used in diagnostic events. When fetching ICE servers from the API, the response includes a `turnProvider` field that identifies the active credential mode (Cloudflare, Metered, HMAC, or STUN-only). This is logged in the `ice_servers_config` diagnostic event and displayed on the server's diagnostics dashboard.

## User-Facing Behaviour

- No visible UI change for players
- Diagnostics dashboard (accessed by developers) now shows the TURN provider name in the WebRTC summary bar (e.g., `TURN off [stun-only]` or `TURN [cloudflare] ✓ (2 relay)`)

## Technical Details

### File: `js/video-chat.js`

`fetchIceServers()` now parses both the new `{ iceServers, turnProvider }` response format and the legacy flat-array format for backward compatibility. The `turnProvider` string is extracted and passed to `diagnostics.iceServersConfig()`.

### File: `js/diagnostics.js`

`iceServersConfig(count, hasTurn, turnProvider)` now accepts a third parameter and includes it in the `ice_servers_config` event data sent to the server.

## Screenshots

![Diagnostics dashboard showing TURN provider](images/turn-diag-dashboard-with-provider.png)

The diagnostics dashboard displays `TURN off [stun-only]` in the WebRTC summary bar, and each `ice_servers_config` event row includes `"turnProvider":"stun-only"` in its data.

## Integration

- **Server** (`chess-api/routes/ice-servers.js`) provides the `turnProvider` field in the ICE servers response
- **Server** (`chess-api/routes/diagnostics-html.js`) displays the provider in the diagnostics dashboard
- Backward-compatible: handles both new object and legacy flat-array response formats

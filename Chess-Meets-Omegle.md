[[Home]] · [[Roadmap]] · Chess Meets Omegle

**Status:** Planned | **Priority:** Low | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

A social chess concept: get matched with a random stranger for a video-call-enabled chess game — like Omegle but for chess.

## Workflow
1. Player clicks "Play Random" to enter a matchmaking queue
2. Server pairs two queued players together
3. Both players enter a game room with live video/audio via WebRTC
4. Chess game proceeds with the standard multiplayer flow
5. Camera/mic can be toggled on/off at any time
6. Optional text chat alongside the video feed
7. After the game: rematch, find new opponent, or quit

## Repos Affected
- `bh679/Chess` — matchmaking UI, WebRTC video/audio, chat UI
- `bh679/chess-api` — matchmaking queue, WebRTC signaling via WebSocket

## Implementation Approach

### 1. Server: Matchmaking queue (`matchmaking.js`)
- Maintain an in-memory queue of players waiting for a match
- When two players are in the queue: pair them, create a room, notify both via WebSocket
- Optional ELO-based matching: pair players within ±200 ELO range, expand range after 30s
- Queue entry includes: session ID, preferred time control, ELO (if available)

### 2. Server: WebRTC signaling
Extend the WebSocket server from [[Online Multiplayer]] with signaling messages:
- `rtc_offer { sdp }` — forward SDP offer to peer
- `rtc_answer { sdp }` — forward SDP answer to peer
- `rtc_ice_candidate { candidate }` — forward ICE candidates to peer
- The server acts as a relay — it doesn't process media, just passes signaling messages

### 3. Client: WebRTC module (`js/video-chat.js`)
New ES module managing peer-to-peer video/audio:
- `startLocalStream()` — request camera/mic permissions, get local MediaStream
- `createPeerConnection(signalingChannel)` — set up RTCPeerConnection with STUN servers
- `call()` / `answer()` — initiate/accept the WebRTC connection
- `toggleCamera()` / `toggleMic()` — enable/disable video/audio tracks
- `destroy()` — close connection, stop local stream
- Use free STUN servers (e.g., `stun:stun.l.google.com:19302`)

### 4. Client: Video UI
- Video feeds displayed above or alongside the board
- Local video: small preview (picture-in-picture style)
- Remote video: larger display
- Camera/mic toggle buttons
- Text chat input and message area
- Responsive: on mobile, video above board; on desktop, video beside board

### 5. Client: Matchmaking UI
- "Play Random" button in the main menu
- Queue screen: "Finding an opponent..." with cancel button
- Time control selection before queuing

### 6. Moderation (future)
- Report/block button during or after game
- Content filtering (deferred to later version)

## Dependencies
- [[Online Multiplayer]] — WebSocket infrastructure and room-based game logic | **Status:** Planned | **Page exists:** Yes
- [[User Account System]] — optional, for ELO-based matchmaking | **Status:** Planned | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- New `js/video-chat.js` — WebRTC module
- New `js/matchmaking.js` — matchmaking queue UI
- `js/app.js` — "Play Random" button, matchmaking flow
- `index.html` — video containers, chat area, matchmaking UI
- `css/style.css` — video layout, chat styling, queue screen

### chess-api (server)
- New `matchmaking.js` — matchmaking queue logic
- `ws.js` — add WebRTC signaling message types

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (WebRTC peer-to-peer, server as signaling relay)
- [ ] Matchmaking strategy (simple queue, optional ELO matching)
- [ ] Moderation approach (deferred to later version)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_This is an exploratory/long-term feature. It builds heavily on [[Online Multiplayer]]. The main new work is WebRTC video/audio and matchmaking. STUN servers are free; TURN servers (for strict NATs) add cost and can be deferred._

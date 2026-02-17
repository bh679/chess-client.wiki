**Status:** Idea | **Priority:** Exploratory

A social chess concept: get matched with a random stranger for a video-call-enabled chess game — like Omegle but for chess.

## Concept
- Click "Play Random" to enter a matchmaking queue
- Get paired with another online player
- **Live video call** during the game via WebRTC
- Optional text chat alongside the video feed
- After the game, option to rematch or find a new opponent
- Camera/mic can be toggled on/off at any time

## Features
- **Video chat** — face-to-face interaction while playing, like sitting across a real board
- **Text chat** — fallback for players who prefer not to use video
- **Anonymous by default** — optional display name
- **Matchmaking** — could be ELO-based or random
- **Rematch / Next** — Omegle-style flow after game ends

## Technical Considerations
- **WebRTC** for peer-to-peer video/audio (low latency, no media server needed for 1:1)
- **STUN/TURN servers** for NAT traversal
- **Signaling server** via WebSockets (same infra as multiplayer)
- Moderation: report/block functionality, optional content filtering
- Bandwidth: video adds significant data usage, need graceful degradation
- Mobile support: camera permissions, responsive layout with video + board

## Dependencies
- [[Online Multiplayer]] must be built first
- WebSocket infrastructure for signaling and game state
- [[User Account System]] or session-based identity

## This is an exploratory/long-term idea
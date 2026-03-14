[[Home]] · [[Features]] · Diagnostics Dashboard

# Feature: Diagnostics Dashboard

**Status:** Implemented | **Module:** `dashboard.html`, `js/dashboard.js` | **Category:** Developer Tools

## Overview

Client-side diagnostics dashboard served at `/dashboard`. Displays diagnostic events, WebRTC connection summaries, game navigation, category filters, and issue reports. Replaces the previous server-rendered HTML dashboard that was served under `/api/chess/diagnostics`.

## User-Facing Behaviour

- Navigate to `/dashboard` to view diagnostics for the most recent game
- Use `?gameId=N` or `?roomCode=X` query params to view specific games/rooms
- Click category filter pills (lifecycle, webrtc, move, error) to show/hide event types
- Expand individual event rows to see formatted JSON data
- Use the games navigation sidebar to switch between recent games
- Color-coded status pills indicate game state (complete, abandoned, connection failed, ongoing)
- WebRTC summary bar shows TURN config, ICE state, connection state, and video status per session
- Copy JSON button exports all diagnostic data to clipboard

## Technical Details

### File: `dashboard.html`

Standalone HTML page with embedded dark theme CSS. Loads `js/dashboard.js` as an ES module.

### File: `js/dashboard.js`

| Function | Purpose |
|----------|---------|
| `init()` | Entry point — parses URL params, fetches data from API, renders dashboard |
| `renderDashboard()` | Assembles the full dashboard HTML from data and nav entries |
| `renderGamesNav()` | Renders the game navigation sidebar with color-coded pills |
| `renderSessionSection()` | Renders a session group with device info, WebRTC summary, events |
| `renderEventRow()` | Renders a single diagnostic event with timestamp, badge, and data |
| `renderMovesSection()` | Renders game moves table (if game data available) |
| `renderIssueReports()` | Renders flagged issue report cards |
| `computeWebRtcSummary()` | Aggregates WebRTC events into a connection summary |
| `bindEvents()` | Attaches click handlers for filter pills, copy buttons, refresh |

### API Endpoints Used

| Endpoint | Purpose |
|----------|---------|
| `GET /api/chess/diagnostics` | Main data (events, game, issues) — supports `?gameId`, `?roomCode` |
| `GET /api/chess/diagnostics/nav` | Recent games list for navigation sidebar |

## Screenshots

![Diagnostics Dashboard](images/diagnostics-dashboard.png)

Dashboard showing 8 diagnostic events across lifecycle, webrtc, move, and error categories for room ABCDEF. Includes WebRTC summary bar, category filter pills, and session device info.

## Configuration

| Setting | Value | Location |
|---------|-------|----------|
| Dashboard URL | `/dashboard` | `chess-api/index.js` route |
| API base | `/api/chess/diagnostics` | `js/dashboard.js` constant |

## Integration

- **chess-api `routes/diagnostics.js`** — all API endpoints now return JSON (previously the main GET returned HTML)
- **chess-api `index.js`** — `/dashboard` route serves `dashboard.html` before the SPA catch-all
- **`js/diagnostics.js`** (client collector) — unchanged, still POSTs events to the same API endpoint

[[Home]] · [[Features]] · User Accounts

# Feature: User Accounts

**Status:** Implemented | **Module:** `js/auth.js`, `js/auth-ui.js`, `js/profile.js`, `js/friends.js` | **Category:** User Management

## Overview

A full user accounts system with local authentication, user profiles with Glicko-2 ratings, friends, and game claiming. Users can register, sign in, view their game history with advanced filters, and replay past games directly from their profile.

## User-Facing Behaviour

- **Sign In / Register** — click "Sign In" in the top bar to open the auth modal. Switch to "Register" tab to create a new account with username, display name, and password.
- **User badge** — after login, a user badge replaces the sign-in button showing the display name. Click it for a dropdown with Profile, Friends, and Logout options.
- **Profile modal** — shows Glicko-2 rating cards for Bullet, Blitz, Rapid, and Classical categories, plus a paginated game list with full filters:
  - Result: All / Wins / Losses / Draws / Abandoned / Ongoing
  - Player Type: All / Human vs AI / Human vs Human / AI vs AI
  - Game Type: All / Standard / Chess960
  - Time Control: All / Bullet 1+0 / Blitz 3+2 / Rapid 5+0 / Rapid 10+0 / Classical 30+0
  - Elo Range: min/max number inputs with debounced search
  - Clear button to reset all filters
- **Clickable game rows** — each game row is a link that closes the profile and loads the game for replay
- **Color-coded results** — Won (green), Lost (red), Draw (grey), Abandoned (muted), Ongoing (blue)
- **Friends modal** — add friends by username, accept/reject incoming requests, view friend list with online status
- **Settings sync** — user settings (board preferences, AI config) persist to the server and restore on login
- **Game claiming** — games played before login are batch claimed to your account when you sign in; new games are linked automatically via optionalAuth

## Technical Details

### File: `js/auth.js`

Auth service managing registration, login, logout, and JWT token lifecycle.

| Method | Purpose |
|--------|---------|
| `register(username, displayName, password)` | POST to `/api/auth/register`, stores JWT |
| `login(username, password)` | POST to `/api/auth/login`, stores JWT, triggers batch claim |
| `logout()` | Clears JWT from localStorage |
| `getToken()` | Returns current JWT for authenticated requests |
| `getUser()` | Returns decoded user info from JWT |

### File: `js/auth-ui.js`

UI module for the sign-in/register modal and user badge dropdown.

### File: `js/profile.js`

Profile modal with rating cards and filtered game list. Constructor accepts `{ onGameClick }` callback for loading games. Filters are sent as query params to the API (server-side filtering).

### File: `js/friends.js`

Friends modal with add/accept/reject/remove functionality. Communicates with `/api/friends/*` endpoints.

### File: `js/app.js` (integration)

- Line 142: `const profile = new Profile(auth, { onGameClick: (id) => loadGameById(id) })`
- On login: batch claims unclaimed games, updates local game player names to display name
- `loadGameById()` (line 2413): fetches game from server and enters replay mode

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| JWT token | — | `localStorage('chess_auth_token')` |
| User preferences | — | Server-side via `/api/settings` |

## Integration

- **chess-api** — all auth, profile, friends, and settings endpoints
- **database.js** — game claiming helpers for batch claim on login
- **app.js** — `loadGameById()` callback for profile game clicks
- **browser.js** — shares filter concepts but profile uses server-side filtering

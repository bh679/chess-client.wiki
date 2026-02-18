[[Home]] · [[Roadmap]] · User Account System

**Status:** Planned | **Priority:** High | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Add user accounts so players have persistent identity, game history, and stats across devices.

## Workflow
1. User clicks "Sign In" from the nav/settings area
2. User authenticates via email/password or OAuth (Google/GitHub)
3. Session token stored in cookie/localStorage
4. Existing localStorage games are linked to the new account on first sign-in
5. Game history, stats, and ELO are associated with the account
6. User can view their profile page with stats and game history
7. Anonymous play continues to work without an account (current behavior preserved)

## Repos Affected
- `bh679/Chess` — login/logout UI, auth token management, profile page
- `bh679/chess-api` — auth endpoints, users table, JWT middleware, game ownership

## Implementation Approach

### 1. Server: Database schema (`db.js`)
Add a `users` table:
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT UNIQUE,
  display_name TEXT NOT NULL,
  password_hash TEXT,
  oauth_provider TEXT,
  oauth_id TEXT,
  elo INTEGER DEFAULT 1200,
  created_at INTEGER NOT NULL,
  last_login INTEGER
);
CREATE UNIQUE INDEX idx_users_oauth ON users(oauth_provider, oauth_id);
```

Add `user_id` columns to `games` table:
```sql
ALTER TABLE games ADD COLUMN white_user_id INTEGER REFERENCES users(id);
ALTER TABLE games ADD COLUMN black_user_id INTEGER REFERENCES users(id);
```

### 2. Server: Auth middleware (`middleware/auth.js`)
- New file implementing JWT-based authentication
- `generateToken(userId)` — creates a signed JWT (24h expiry)
- `requireAuth(req, res, next)` — validates JWT from `Authorization: Bearer <token>`, attaches `req.user`
- `optionalAuth(req, res, next)` — same but allows unauthenticated requests (for endpoints that work with or without auth)

### 3. Server: Auth routes (`routes/auth.js`)
- `POST /api/auth/register` — email + password registration, returns JWT
- `POST /api/auth/login` — email + password login, returns JWT
- `GET /api/auth/me` — returns current user profile (requires auth)
- `PATCH /api/auth/me` — update display name (requires auth)
- `POST /api/auth/link-games` — link existing server game IDs to authenticated user (one-time migration)

### 4. Server: Update game routes
- `POST /api/games` — accept optional `user_id` from auth middleware to associate games with accounts
- `POST /api/games/list` — add ability to list games by `user_id`
- `GET /api/users/:id/stats` — return win/loss/draw record, ELO history

### 5. Client: Auth module (`js/auth.js`)
New ES module managing client-side auth state:
- `login(email, password)` / `register(email, password, displayName)`
- `logout()` — clear token
- `getToken()` / `getUser()` / `isLoggedIn()`
- `linkLocalGames()` — on first login, send all local game server IDs to `/api/auth/link-games`

### 6. Client: Update `database.js`
- Include `Authorization` header in all API calls when logged in
- Pass `user_id` when creating games
- Add `listMyGames()` method using user ID instead of local server ID tracking

### 7. Client: UI integration (`app.js` + `index.html`)
- Add Sign In / Sign Up button in header area
- When logged in: show display name + Sign Out button
- Player name fields auto-fill from account display name
- Profile link opens stats view

### 8. Dependencies (npm packages)
Server will need: `jsonwebtoken`, `bcrypt`

## Dependencies
- No feature dependencies — this is a foundational feature
- Required by: [[Online Multiplayer]], [[Chess Meets Omegle]]

## Files Likely Affected

### Chess (client)
- New `js/auth.js` — authentication module
- `js/database.js` — add auth headers, user-based game listing
- `js/app.js` — login/logout UI, auto-fill player names
- `index.html` — sign in/out buttons, profile link

### chess-api (server)
- `db.js` — users table schema, migration, user queries
- New `middleware/auth.js` — JWT middleware
- New `routes/auth.js` — registration, login, profile endpoints
- `routes/games.js` — add user_id to game creation, user-based listing
- `package.json` — add `jsonwebtoken`, `bcrypt`

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Auth approach (JWT + email/password, OAuth deferred to later)
- [ ] Database schema (users table, game ownership columns)
- [ ] Implementation approach
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_OAuth (Google/GitHub) is included in the schema design but can be implemented as a follow-up. The initial version can ship with email/password only. Anonymous play must continue to work without an account._

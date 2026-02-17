**Status:** Idea | **Priority:** High

Add user accounts so players have persistent identity, game history, and stats.

## Options to Evaluate
- **WordPress integration** — if the site already runs WordPress, leverage its user system (cookies, REST API)
- **Custom auth** — simple email/password or magic-link auth with JWT tokens
- **OAuth only** — sign in with Google/GitHub/Discord, no custom passwords
- **Firebase Auth** — managed auth service, easy OAuth + email/password
- **Supabase Auth** — open-source alternative, pairs with Postgres

## Features
- **Sign up / Sign in** — create an account, log in
- **Display name** — shown to opponents and in game history
- **Game history** — all games linked to the account
- **Stats** — win/loss/draw record, accuracy trends
- **ELO rating** — calculated from multiplayer games
- **Profile page** — view player stats and game history

## Considerations
- **Anonymous play** — must still work without an account (current behavior)
- **Data migration** — link existing localStorage games to a new account
- **Session management** — JWT tokens, refresh tokens, secure cookies
- **Privacy** — minimal data collection, GDPR considerations
- **WordPress pros:** existing user base, mature auth, plugin ecosystem
- **WordPress cons:** tight coupling, PHP dependency, may not fit a JS-first app
- **Lightweight alternative:** simple Node.js auth (passport.js or custom) keeps the stack unified

## Dependencies
- Required by [[Online Multiplayer]], [[Chess Meets Omegle]]
- Server infrastructure — needs a users table and auth middleware

## Files Likely Affected
- New `server/routes/auth.js` — auth endpoints
- New `server/middleware/auth.js` — JWT/session middleware
- `server/db.js` — users table schema
- `js/app.js` — login/logout UI integration
- New `js/auth.js` — client-side auth module
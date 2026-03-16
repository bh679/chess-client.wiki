[[Home]] · [[Features]] · Account Name as Player Name

# Feature: Account Name as Player Name

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `js/new-game-menu.js`, `js/app.js` | **Category:** User Management

## Overview

When signed in, the multiplayer name inputs automatically pre-fill with the account's display name (or username as fallback). Previously, these inputs only read from the `chess-player-name` localStorage key, which was often blank for new users.

## User-Facing Behaviour

- Sign in and open a multiplayer game (New Game → Online or Join A Game) — the name field is pre-filled with your display name
- If your account has no display name set, your username is used instead
- If you're not signed in, the field falls back to the previously saved `chess-player-name` value (existing behaviour)
- Signing in mid-session (without reloading) updates the name input immediately

## Technical Details

### File: `js/multiplayer-ui.js`

| Change | Detail |
|--------|--------|
| `_initElements()` | Reads `chess-auth-user` from localStorage; prefers `displayName \|\| username` over saved `chess-player-name` |
| `updateNameFromAuth(user)` | New method — called by `app.js` on login to update the input live |

### File: `js/new-game-menu.js`

Same changes as `multiplayer-ui.js` for the `ng-online-name` input.

### File: `js/app.js`

In `auth.onAuthChange` handler: calls `mpUI.updateNameFromAuth(user)` and `newGameMenu.updateNameFromAuth(user)` when the user logs in.

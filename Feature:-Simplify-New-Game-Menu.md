[[Home]] · [[Features]] · Simplify New Game Menu

# Feature: Simplify New Game Menu

**Status:** Implemented | **Module:** `js/new-game-menu.js`, `index.html` | **Category:** Multiplayer / UI

## Overview

Streamlines the New Game menu now that public rooms are listed below the board. The Online button creates a room immediately without an intermediate step, and the Vs Friend option is renamed to Join A Game to reflect its new join-only purpose.

## User-Facing Behaviour

- **Online** — clicking immediately creates a room (no wizard step); closes the modal and starts lobby creation
- **Join A Game** — replaces "Vs Friend"; shows a room code input and Join button only (no Create Room button)
- **Label change** — "Find an opponent online" updated to "Start an online game"
- **Label change** — "Play with a room code" updated to "Join with a room code"
- The Create Room button has been removed from the join step since that action is now handled by the Online button

## Technical Details

### File: `js/new-game-menu.js`

| Change | Detail |
|--------|--------|
| Online handler | When `_mode === 'online'`, calls `this.close()` then `this._onFriend('create')` directly — same as the old Create Room button |
| Removed `createRoomBtn` | Element reference and click handler removed (button no longer in HTML) |
| Step title | `'Play with Friend'` → `'Join A Game'` |

### File: `index.html`

| Element | Before | After |
|---------|--------|-------|
| Online description | "Find an opponent online" | "Start an online game" |
| Friend button label | "Vs Friend" | "Join A Game" |
| Friend button description | "Play with a room code" | "Join with a room code" |
| Create Room button | Present in friend step | Removed |

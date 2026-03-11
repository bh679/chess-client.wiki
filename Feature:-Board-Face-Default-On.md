[[Home]] · [[Features]] · Board-Face Default On

# Feature: Board-Face Default On

**Status:** Implemented | **Module:** `js/new-game-menu.js` | **Category:** Multiplayer / UX

## Overview

Board-Face is now enabled by default when opening the Play Online or Play with Friend steps in the new game menu. Previously, users had to manually click the Board-Face toggle before starting a multiplayer game. Now it is pre-activated.

## User-Facing Behaviour

- When the Play Online step opens, the Board-Face button is already highlighted (active)
- When the Play with Friend step opens, the Board-Face button is already highlighted (active)
- Users can still click Board-Face to toggle it OFF before starting if they prefer
- Chess960 remains inactive by default (unchanged)

## Technical Details

### File: `js/new-game-menu.js`

In `_loadDefaults()`, two lines were added after the eval bar default:

```js
// Board-Face enabled by default in multiplayer
if (this.onlineVideoBtn) this.onlineVideoBtn.classList.add('active');
if (this.friendVideoBtn) this.friendVideoBtn.classList.add('active');
```

The `videoEnabled` flag at game-start reads `classList.contains('active')`, so this change causes Board-Face to be passed as `true` by default when calling `_onOnline` and `_onFriend` callbacks.

## Screenshots

![Play Online step with Board-Face active by default](images/board-face-default-online.png)

![Play with Friend step with Board-Face active by default](images/board-face-default-friend.png)

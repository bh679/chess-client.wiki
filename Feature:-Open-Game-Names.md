[[Home]] · [[Features]] · Open Game Names

# Feature: Open Game Names

**Status:** Implemented | **Module:** `js/new-game-menu.js`, `js/ui-controller.js` | **Category:** Multiplayer

## Overview

Open game labels in the public lobbies list now show the host's actual name instead of always displaying "Opponent". If the host has no name, the label falls back to "Opponent". Name changes made by the host while their room is waiting are broadcast in real-time to all connected viewers.

## User-Facing Behaviour

- Open game labels show the host's name: e.g. `Alice — 5+0 · Board Face`
- If the host is unnamed, the label shows `Opponent — 5+0`
- When the host types a new name while the room is waiting, the label updates live in both the "Play with Friend" modal and the below-board OPEN GAMES panel
- Camera mode is shown as a suffix (e.g. `· King·Cam`) when active; omitted for the default cam mode

## Technical Details

### File: `js/new-game-menu.js`

`setPublicRooms()` builds each room label as:

```js
const host = room.hostName || 'Opponent';
row.textContent = `${host} — ${tc}${variant}${cam}`;
```

### File: `js/ui-controller.js`

`_buildRoomText()` in `UIController` uses the same fallback:

```js
return `${room.hostName || 'Opponent'} — ${tc}${variant}${cam}`;
```

Both files previously used `'Anonymous'` as the fallback.

## Screenshots

![OPEN GAMES panel showing host name and camera mode](images/open-game-names-cam.png)

![OPEN GAMES panel showing updated name after host change](images/open-game-names-name.png)

## Related Features

- [[Feature: Public Lobbies]] — hosts make rooms discoverable; this feature improves room labels
- [[Feature: Lobby Player Names]] — player name display in the waiting room and lobby

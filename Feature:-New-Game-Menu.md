[[Home]] · [[Features]] · New Game Menu

# Feature: New Game Menu

**Status:** Implemented | **Module:** `js/new-game-menu.js` | **Category:** UI & Settings

## Overview

A multi-step wizard for starting new games, replacing the old instant-start button. Modeled after chess.com's new game flow, it guides players through opponent selection, time control, and game settings before starting.

## User-Facing Behaviour

- Clicking "New Game" opens the wizard at Step 1 (opponent selection)
- If a game is in progress, an "Abandon Game?" confirmation appears first
- **Step 1: Choose Opponent** — four options in a vertical list:
  - **Online** (green) — auto matchmaking with name and time control
  - **Vs Friend** (blue) — create or join a room with a code
  - **Vs Bot** — play against AI offline
  - **Shared Device** — pass-and-play on one device (offline)
- **Online step** — enter name, pick time control, click "Find Opponent" for auto matchmaking
- **Friend step** — enter name, pick time control, create a room or join with a code
- **Time Control** — four category tiles (Bullet, Blitz, Rapid, Classical) that expand to show specific options; one is pre-selected per category
- **Game Settings** — Chess960 toggle, Eval Bar toggle. For bot games: color picker (White/Black/Random), engine selection, ELO slider
- Back button (‹) navigates to the previous step; close button (×) dismisses the wizard
- "Play Online" button has been removed from the header

## Technical Details

### File: `js/new-game-menu.js`

| Class / Method | Purpose |
|---|---|
| `NewGameMenu` | Main wizard class following `MultiplayerUI` pattern |
| `open()` / `close()` | Show/hide wizard modal |
| `_showStep(step)` | Switch between views: opponent, online, friend, time, settings |
| `_selectCategory(cat)` | Expand time control category and update selected time |
| `_goBack()` | Navigate to previous step |
| `_startGame()` | Collect config and invoke `onStart` callback |
| `resumeAtSettings(tc)` | Re-open wizard at settings after custom time modal |
| `onOnline(cb)` | Callback: `(tc, name) => void` for auto matchmaking |
| `onFriend(cb)` | Callback: `(action, tc, name, code?) => void` for room create/join |
| `onStart(cb)` | Callback: `(config) => void` with mode, chess960, evalBar, timeControl, bot settings |

### File: `js/app.js`

Wiring section (~lines 2711-2808) connects wizard callbacks to existing game logic:
- `onStart` → applies config to settings controls, calls `startNewGame()`
- `onOnline` → connects multiplayer, calls `mp.quickMatch()`, shows searching view
- `onFriend` → connects multiplayer, calls `mp.createRoom()` or `mp.joinRoom()`
- `onCustomTime` → opens custom time modal; on OK, resumes wizard at settings

## Screenshots

![Step 1: Opponent Selection](images/new-game-menu-step1.png)
Step 1 showing Online (green), Vs Friend (blue), Vs Bot, and Shared Device options.

![Online Step](images/new-game-menu-online.png)
Play Online step with name, time control, and Find Opponent button.

![Friend Step](images/new-game-menu-friend.png)
Play with Friend step with Create Room and Join Room options.

![Time Control](images/new-game-menu-time.png)
Time Control with collapsible category tiles (Bullet selected, showing 1+0 and 2+1).

![Game Settings](images/new-game-menu-settings.png)
Game Settings for bot mode showing Chess960, Eval Bar, color picker, engine, and ELO.

## Configuration

| Setting | Default | Storage |
|---|---|---|
| Chess960 | Synced from settings panel | `chess960-toggle` checkbox |
| Eval Bar | From localStorage | `chess-eval-bar` key |
| Time category | Bullet (1+0) | In-memory only |
| Bot engine | First registered engine | In-memory only |
| Bot ELO | 1500 | In-memory only |

## Integration

- **MultiplayerUI** (`js/multiplayer-ui.js`) — Online/Friend steps connect to the existing multiplayer system for searching and waiting views
- **MultiplayerClient** (`js/multiplayer-client.js`) — `quickMatch()`, `createRoom()`, `joinRoom()` called from wizard callbacks
- **Engine Registry** (`js/engines/registry.js`) — populates engine dropdown in bot settings
- **Settings Panel** — wizard reads Chess960 default from the settings toggle; both coexist
- **Custom Time Modal** — wizard triggers it and resumes at settings step when complete

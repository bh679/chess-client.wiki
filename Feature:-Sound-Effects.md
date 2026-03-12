[[Home]] · [[Features]] · Sound Effects

# Feature: Sound Effects

**Status:** Implemented | **Module:** `js/sound.js` | **Category:** UI & Settings

## Overview

Plays audio feedback for chess game events using MIT-licensed piano sound files from the Lichess project. Sounds enhance game feel without being intrusive and can be toggled off in settings.

## User-Facing Behaviour

- **Move** — soft piano thud plays when any piece is moved to an empty square
- **Capture** — heavier piano thud plays when a piece captures another
- **Check** — higher-pitched piano note plays when the king is put in check (but not checkmate)
- **Checkmate / stalemate / draw** — piano melody plays when any game ends
- **Game start** — notification chime plays when a new game begins
- **Sound Effects toggle** — checkbox in the Display section of the settings panel; on by default; preference persists across page reloads via `localStorage`

## Technical Details

### File: `js/sound.js`

| Member | Purpose |
|--------|---------|
| `constructor()` | Creates `HTMLAudioElement` instances for each sound; reads `soundEnabled` from `localStorage` |
| `setEnabled(bool)` | Updates internal flag and writes to `localStorage` |
| `isEnabled()` | Returns current enabled state |
| `_play(name)` | Resets `currentTime` to 0 and calls `.play()` (catches autoplay policy errors silently) |
| `onMove(result)` | Selects the correct sound based on move result fields (`isCheckmate`, `isStalemate`, `isDraw`, `isCheck`, `captured`) |
| `start()` | Plays the game-start chime |
| `gameOver()` | Plays the victory melody for server-sent game endings |

### Sound Files (`sounds/` directory)

All files are from the Lichess piano sound theme, licensed MIT.

| File | Source | Trigger |
|------|--------|---------|
| `move.ogg` | Lichess piano/Move.ogg | Regular piece move |
| `capture.ogg` | Lichess piano/Capture.ogg | Piece capture |
| `check.ogg` | Lichess piano/Check.ogg | Check (not checkmate) |
| `start.ogg` | Lichess standard/GenericNotify.ogg | Game start |
| `victory.ogg` | Lichess piano/Victory.ogg | Game over (any result) |

### Integration in `js/app.js`

Sound is triggered at five event points:

1. `board.onMove` callback — covers human and AI moves
2. After `game.makeMoveSan(san)` in the multiplayer opponent-move handler — covers remote player moves
3. After `game.newGame()` in single-player start — game start chime
4. After `game.newGame()` in multiplayer game-start — game start chime
5. In `mp.onGameEnd` handler — server-confirmed game endings (timeout, resignation, draw)

## Screenshots

![Sound Effects toggle in the Display settings section](images/sound-effects-settings.png)

Sound Effects toggle visible alongside Animations, Eval Bar, and Premoves in the Display section.

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Sound Effects enabled | `true` | `localStorage['soundEnabled']` |

## Integration

- **`js/app.js`** — imports `Sound`, instantiates it, wires the toggle, and calls sound methods at game events
- **`index.html`** — adds the `#sound-toggle` checkbox to the Display settings row
- No server-side changes required

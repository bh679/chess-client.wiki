[[Home]] · [[Features]] · Player Configuration

# Feature: Player Configuration

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Player Management

## Overview

Configurable player settings for both sides — editable names, human/AI toggle, and ELO display. All configuration is available pre-game through the player bars.

## User-Facing Behaviour

### Player Names
- Click a player's name to edit it inline
- An input field replaces the name label
- Press Enter or click away to save
- Names sync to the server if a game is in progress

### Player Type Toggle
- Click the player icon (👤/🤖) before the game starts to switch between Human and AI
- Icon updates immediately: 👤 for human, 🤖 for AI
- Toggling to AI reveals the ELO slider in settings

### ELO Display
- When a player is AI, their ELO rating appears next to the robot icon
- Format: `(1500)` in monospace font
- Click the ELO label pre-game to quickly adjust (opens settings)

### Pre-Game vs In-Game

| Element | Pre-Game | In-Game |
|---------|----------|---------|
| Player icon | Clickable (toggles type) | Read-only |
| Player name | Clickable (editable) | Clickable (editable) |
| Timer | Clickable (opens preset dropdown) | Read-only countdown |
| ELO label | Clickable (opens settings) | Read-only |
| Game type label | Clickable (toggles mode) | Read-only |

## Technical Details

### Player Bar Structure

```html
<div class="player-bar">
  <div class="captured-pieces"><!-- captured piece images --></div>
  <div class="timer-group">
    <span class="player-name">Player 1</span>
    <span class="player-elo">(1500)</span>
    <span class="player-icon">👤</span>
    <div class="timer">10:00</div>
  </div>
</div>
```

### Name Editing

Clicking the `.player-name` element:
1. Replaces it with a `.player-name-input` text field
2. Pre-fills with the current name
3. On Enter/blur: saves the new name, updates display
4. If a game is in progress, syncs the name change to the server via `database.updatePlayerName()`

### Player Data in Game Metadata

```javascript
{
  white: { name: 'Player 1', isAI: false, elo: null },
  black: { name: 'Stockfish', isAI: true, elo: 1500 }
}
```

## Integration

- **`js/app.js`** — manages player state, renders player bars, handles toggling
- **`js/ai.js`** — receives enable/disable calls and ELO settings per side
- **`js/database.js`** — stores player metadata in game records, syncs name changes
- **`js/timer.js`** — timer element lives within the player bar

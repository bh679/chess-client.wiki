[[Home]] · [[Features]] · Game Review Filters

# Feature: Game Review Filters

**Status:** Implemented | **Module:** `js/browser.js`, `css/style.css` | **Category:** Game History

## Overview

Client-side filter controls for the Game History modal, allowing users to narrow down games by ownership, completion status, time control, player name, result, player type, game type, and ELO range. Uses a two-tier UI: a quick filter row (always visible) and an expandable advanced panel.

## User-Facing Behaviour

- **My Games / All Games toggle** — filters to own games (default) or shows all public games
- **History / Live toggle** — shows completed games (default) or in-progress games only
- **Time Control dropdown** — filter by time control (e.g. Bullet 1+0), dynamically populated from game data
- **Player search** — combo box with datalist of all player names, filters by prefix
- **Advanced panel** — expandable section with Result, Player Type, Game Type, and ELO Range filters
- **Badge indicator** — green badge on the expand chevron shows count of active advanced filters
- **Clear All** — resets all filters to defaults (My Games + History active)
- Filters apply in real-time as the user changes them
- Pagination updates to reflect filtered results
- Replaces the old "My Games" / "Public" tabs

## Technical Details

### File: `js/browser.js`

| Method | Purpose |
|--------|---------|
| `_buildFilterBar()` | Creates the two-tier filter DOM: quick row + advanced panel |
| `_applyFilters()` | Applies all active filters to the game list and re-renders |
| `_populateDynamicFilters()` | Populates TC dropdown and player datalist from loaded game data |
| `_onFilterChange()` | Handler for any filter change — syncs state and applies |
| `_syncFilterDOM()` | Reads current DOM values into the `_filters` state object |
| `_updateToggleBtn()` | Updates toggle button text and active/inactive visual state |
| `_updateAdvancedToggle()` | Updates chevron direction and badge count |
| `_advancedFilterCount()` | Counts non-default advanced filter values |
| `_hasActiveFilters()` | Checks if any filter differs from defaults |
| `_resetFilters()` | Resets all filters to defaults and syncs DOM |

### Filter State

```javascript
_filters = {
  result: '',        // '' | 'white' | 'black' | 'draw' | 'abandoned'
  playerType: '',    // '' | 'hvh' | 'hvai' | 'aivai'
  timeControl: '',   // '' | specific TC string
  gameType: '',      // '' | 'standard' | 'chess960'
  me: true,          // true = My Games, false = All Games
  showLive: false,   // false = History (completed), true = Live (in-progress)
  eloMin: '',        // min ELO filter
  eloMax: '',        // max ELO filter
  playerSearch: ''   // player name prefix search
}
```

### File: `css/style.css`

Added `/* --- Browser Filters --- */` section (~200 lines) with:
- Shared base style for all quick-row controls matching `#new-game` button (`border-radius: 6px`, `background: #272522`, `border: 1px solid #4a4744`)
- Active toggle state: green background (`#4a9e5c`)
- Advanced panel: 2-column grid layout
- Custom SVG dropdown arrows
- Green badge for advanced filter count

## Screenshots

![Default state — My Games and History active](images/game-review-filters-default.png)

Default state: "My Games" and "History" toggles are both green (active). The old tabs are gone.

![All Games mode with game list](images/game-review-filters-all-games.png)

"All Games" mode showing all public completed games with pagination.

![Advanced filter panel expanded](images/game-review-filters-advanced.png)

Advanced panel expanded showing Result, Player Type, Game Type, and ELO Range filters.

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| My Games | Active (green) | Show only own games |
| History | Active (green) | Show completed games only |
| All other filters | Off / "All" | No filtering applied |

Filters reset when the Game History modal is closed and reopened.

## Integration

- **GameDatabase** (`js/database.js`) — uses `listAllGames()` to load all games, `isOwnGame()` to determine ownership
- **GameBrowser** (`js/browser.js`) — filters are part of the browser class, applied before pagination
- **Game History modal** — filters appear between the modal header and the game list

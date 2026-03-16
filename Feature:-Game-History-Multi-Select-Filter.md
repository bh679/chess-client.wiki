[[Home]] · [[Features]] · Game History Multi-Select Filter

# Feature: Game History Multi-Select Filter

**Status:** Implemented | **Module:** `js/profile.js`, `css/style.css` | **Category:** User Management

## Overview

The result filter in the game history section of the user profile is now a multi-select checkbox dropdown. Abandoned games are hidden by default, reducing noise in the game list. Users can opt in to seeing abandoned games by checking the "Abandoned" option.

## User-Facing Behaviour

- The "Result" filter is a button-triggered dropdown with checkboxes for each result type: Win, Loss, Draw, Abandoned, Ongoing
- **Default state:** Win, Loss, Draw, Ongoing are checked; Abandoned is unchecked
- Button label reflects the current selection:
  - All 5 checked → "All Results"
  - 1–2 checked → names listed (e.g. "Win, Loss")
  - Otherwise → "N of 5 Results" (e.g. "4 of 5 Results")
- Checking or unchecking an option immediately refreshes the game list
- The dropdown closes when clicking outside it
- The **Clear** button resets all filters to their defaults (abandoned hidden)

## Technical Details

### File: `js/profile.js`

| Method | Change |
|--------|--------|
| `constructor` / `show()` | Default `_filters.result` is now `['win', 'loss', 'draw', 'ongoing']` (array) |
| `_resultFilterLabel(selected)` | New helper — returns button label from selected array |
| `_buildFilters(container)` | Replaced `<select>` with custom multi-select dropdown (button + checkbox list); wires up toggle, outside-click close, checkbox change handler |
| `_loadGames()` | Converts selected array to comma-separated `result` param; omits param when all are selected |

### File: `chess-api/db.js`

`listGamesByUser` now accepts a comma-separated `result` query param (e.g. `result=win,loss,draw,ongoing`). It parses the values and builds an OR WHERE clause. Single-value params still work for backward compatibility.

## Screenshots

![Default state — 4 of 5 Results, no abandoned games](images/game-history-multiselect-default.png)

![Dropdown open — Win/Loss/Draw/Ongoing checked, Abandoned unchecked](images/game-history-multiselect-dropdown.png)

![After checking Abandoned — all 6 games visible, label shows "All Results"](images/game-history-multiselect-with-abandoned.png)

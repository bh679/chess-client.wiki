**Status:** Idea | **Priority:** Medium

UI for reviewing and displaying game analysis — move classifications, blunder highlighting, and best move suggestions integrated into the replay viewer.

## Workflow
1. Player opens the game review / replay viewer
2. Analysis data from [[Board Analysis]] is loaded
3. Each move in the move list shows its classification (color-coded)
4. Blunders and mistakes are visually highlighted
5. Clicking a move shows the best alternative and centipawn evaluation
6. Critical moments are marked for easy navigation

## Features
- **Move accuracy indicators** — color-coded classifications on the move list
- **Blunder/mistake highlighting** — visual markers for poor moves
- **Best move overlay** — show the engine's preferred move on the board
- **Critical moment navigation** — jump to turning points in the game

## Repos Affected
- `bh679/Chess` — integrate analysis display into the replay viewer UI

## Implementation Approach
- Extend the existing replay viewer in `browser.js` to display analysis data
- Add move classification colors and icons to the move list
- Add a panel or overlay showing evaluation details for the selected move
- Use data from [[Board Analysis]] — this feature is purely UI/display

## Dependencies
- [[Board Analysis]] — provides the analysis data (evaluations, classifications) | **Status:** Idea | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- `js/browser.js` — integrate analysis display into replay viewer
- `css/style.css` — move classification colors, analysis panel styling

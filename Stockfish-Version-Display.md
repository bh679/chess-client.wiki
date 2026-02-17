**Status:** Idea | **Priority:** Low

Display which version of Stockfish is being used in the UI, and allow selection between available versions.

## Features
- Show engine version (e.g. "Stockfish 17.1") in the AI player info area
- Version selector if multiple builds are available
- Display engine info in game metadata for saved/replayed games

## Implementation Notes
- Query Stockfish `uci` command for version string on init
- Store version in game metadata alongside AI ELO
- Related to [[AI Engine Selection]] — version display is a subset of engine selection

## Files Likely Affected
- `js/ai.js` — extract version string from UCI output
- `js/app.js` — display version in UI
- Game metadata — include engine version field
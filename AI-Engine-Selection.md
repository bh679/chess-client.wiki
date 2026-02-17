**Status:** Idea | **Priority:** Medium

Let users choose between different AI engines and versions when starting a game against the computer.

## Engines to Support
- **Stockfish 17.1** (current, WASM) — the existing engine
- **Torch 4** — newer neural-network-based engine

## Features
- Dropdown/selector in the new game dialog to pick AI engine
- Display engine name and version in game info
- Each engine may have different ELO ranges and play styles
- Remember last-used engine preference in localStorage

## Implementation Notes
- Abstract the AI interface so different engines can be swapped in
- Each engine needs its own WASM/JS worker setup
- Torch 4 may require different initialization (neural net weights download)
- Engine selection stored in game metadata for replay display

## Files Likely Affected
- `js/ai.js` — abstract engine interface, support multiple backends
- `js/app.js` — pass engine selection to AI initialization
- `js/ui.js` or game setup dialog — engine picker UI
- Game metadata schema — store which engine was used
[[Home]] · [[Features]] · Settings Controller

# Feature: Settings Controller

**Status:** Implemented | **Module:** `js/settings-controller.js` | **Category:** Architecture / Refactor

## Overview

All settings management logic was extracted from `app.js` into a dedicated `SettingsController` ES6 class. This removes ~450 lines from the main application file and encapsulates settings state, DOM interactions, persistence, and server sync in a single cohesive module.

## User-Facing Behaviour

- Settings panel open/close behaviour is unchanged
- All toggles (eval bar, premoves, animations, sound, chess960), art style picker, board tint slider, AI config, and engine/ELO selectors work identically
- Settings still persist to localStorage and sync to the server on change

## Technical Details

### File: `js/settings-controller.js`

| Method | Purpose |
|--------|---------|
| `constructor({ auth, board, sound })` | Initialises all DOM refs, event listeners, and auth settings sync |
| `getCurrentSettings()` | Returns `{ evalBar, premoves, pieceStyle, animations, chess960, boardTint }` |
| `getAIConfig()` | Returns `{ whiteEnabled, whiteElo, whiteEngineId, blackEnabled, blackElo, blackEngineId }` |
| `isEvalBarEnabled()` | Current eval bar toggle state |
| `isAnimationsEnabled()` | Current animations toggle state |
| `isChess960()` | Current chess960 toggle state |
| `getBoardTint()` | Current board tint slider value (0–100) |
| `isAIEnabled(side)` | Whether AI is enabled for `'w'` or `'b'` |
| `getEngineSelect(side)` | Engine `<select>` element for the given side |
| `getEloSlider(side)` | ELO slider element for the given side |
| `getEloValueEl(side)` | ELO display element for the given side |
| `getEvalBarToggle()` | Eval bar checkbox element (passed to AnalysisController) |
| `setEvalBarEnabled(val)` | Programmatically set eval bar state |
| `setAnimationsEnabled(val)` | Programmatically set animations and update board |
| `setChess960(val)` | Programmatically set chess960 toggle |
| `toggleAI(side)` | Toggle AI on/off and fire change event |
| `applyServerSettings(settings)` | Apply settings fetched from server (dispatches change events) |
| `applyWizardConfig(config)` | Apply new-game wizard config to all toggles/sliders |
| `populateEngineDropdowns()` | Fill engine `<select>` elements from the registry |
| `saveEngineSelection()` | Persist engine selections to localStorage |
| `loadEngineSelection()` | Restore engine selections from localStorage |
| `updateEloSliderRange(side)` | Update ELO slider min/max/step for the selected engine |
| `saveSettingsToServer()` | Debounced PUT to `/api/chess/settings` |
| `openSettings()` / `closeSettings()` | Settings panel visibility |
| `onSettingChanged` | Callback `(name, value)` fired on user-initiated changes; used by app.js for eval bar and board tint side effects |

### Integration with app.js

`app.js` instantiates `SettingsController` after `Router`:

```js
const settingsCtrl = new SettingsController({ auth, board, sound });
settingsCtrl.onSettingChanged = (name, value) => { /* eval bar / board tint side effects */ };
```

All direct DOM access for settings elements was replaced with `settingsCtrl.*` method calls throughout `app.js`.

## Configuration

| Setting | Storage | Default |
|---------|---------|---------|
| Eval bar | `localStorage['chess-eval-bar']` + server | `false` |
| Premoves | `localStorage['chess-premoves']` + server | `false` |
| Animations | `localStorage['chess-animations']` + server | `true` |
| Sound | `localStorage['chess-sound']` | `true` |
| Chess960 | `localStorage['chess-chess960']` | `false` |
| Piece style | server `settings.pieceStyle` | `'classic'` |
| Board tint | `localStorage['chess-board-tint']` + server | `75` |
| Engine selection | `localStorage['chess-engine-selection']` | Stockfish 17.1 |

## Integration

- **AnalysisController** — receives `evalBarToggle` element via `settingsCtrl.getEvalBarToggle()`
- **Board** — receives `setAnimationsEnabled()` calls from `SettingsController`
- **Sound** — receives toggle changes from `SettingsController`
- **Auth** — `SettingsController` registers an `onAuthChange` listener to apply server settings on login

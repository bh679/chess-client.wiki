[[Home]] · [[Features]] · Volume Controls

# Feature: Volume Controls

**Status:** Implemented | **Module:** `js/sound.js`, `js/settings-controller.js`, `js/video-ui.js` | **Category:** Settings / Audio

## Overview

Adds separate volume sliders for game sound effects and voice (opponent audio) to the Display section of the settings panel. Replaces the previous on/off Sound Effects toggle with a continuous 0–100% control per audio channel.

## User-Facing Behaviour

- **Game Sounds slider** — controls the volume of all in-game sound effects (move, capture, check, victory, game start). Drag to 0 to mute entirely.
- **Voice slider** — controls the volume of the opponent's audio stream during video chat.
- Both sliders are in the **Display** section of the Settings panel (⚙️ gear icon).
- Values persist to `localStorage` and restore on page reload.
- Default is 100% for both.

## Screenshots

![Settings panel showing Game Sounds and Voice volume sliders](images/volume-controls-settings.png)

Display section of the settings panel with Game Sounds at 50% and Voice at 100%.

## Technical Details

### File: `js/sound.js`

| Method | Description |
|--------|-------------|
| `setVolume(pct)` | Sets game sound volume (0–100), saves to localStorage, applies to all Audio elements |
| `getVolume()` | Returns current volume as a percentage |
| `_play(name)` | Returns early if `_gameVolume === 0` (muted) |

Volume is loaded from `localStorage.getItem('soundVolume')` on construction and applied to all `Audio` elements immediately.

### File: `js/video-ui.js`

| Method | Description |
|--------|-------------|
| `setRemoteVolume(pct)` | Sets `_remoteVideo.volume = pct/100`, saves to localStorage |
| `setRemoteStream(stream)` | Also applies `_remoteVolume` when the stream connects |

Volume is loaded from `localStorage.getItem('voiceVolume')` on construction.

### File: `js/settings-controller.js`

- `gameSoundSlider` / `gameSoundValue` — wired in `_initToggles()`, calls `this._sound.setVolume(val)` on input
- `voiceVolumeSlider` / `voiceVolumeValue` — wired in `_initToggles()`, calls `this._voiceUi?.setRemoteVolume(val)` on input
- `setVoiceUi(voiceUi)` — connects the `VideoUI` instance; called from `app.js` after both objects are constructed

## Configuration

| Setting | Default | Storage |
|---------|---------|---------|
| Game Sounds volume | 100% | `localStorage.soundVolume` |
| Voice volume | 100% | `localStorage.voiceVolume` |

## Integration

- **`Sound`** — receives `setVolume()` calls from `SettingsController`
- **`VideoUI`** — receives `setRemoteVolume()` calls from `SettingsController`; applies volume on remote stream connect
- **`app.js`** — calls `settingsCtrl.setVoiceUi(videoUI)` to wire the two together

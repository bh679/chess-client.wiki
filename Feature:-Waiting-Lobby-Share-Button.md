[[Home]] · [[Features]] · Waiting Lobby Share Button

# Feature: Waiting Lobby Share Button

**Status:** Implemented | **Module:** `js/multiplayer-ui.js`, `index.html`, `css/style.css` | **Category:** UI & Settings

## Overview

Replaces the separate room URL display + Copy Link button with a single full-width button that shows the room code prominently. Clicking the button copies the full share URL to the clipboard. The Cancel button was also removed from the waiting state.

## User-Facing Behaviour

- When a host creates a Friend game and enters the waiting state, a large button displays the room code (e.g. `W5YU5Z`) in monospace with "COPY LINK" as a subtitle
- Clicking the button copies the full share URL (`https://brennan.games/chess/?room=W5YU5Z`) to the clipboard
- The "COPY LINK" label briefly changes to "Copied!" while the room code stays visible
- "Waiting for opponent to join..." text appears below the button
- No Cancel button is shown in the waiting state

## Technical Details

### File: `js/multiplayer-ui.js`

| Change | Detail |
|--------|--------|
| `showWaiting()` | Stores full `shareUrl` as `this._shareUrl`; sets `waitingUrlDisplay.textContent = roomId` (code only) |
| Copy handler | Reads from `this._shareUrl`; updates only the `.lobby-waiting-copy-label` child span so the room code stays visible |
| Removed | `waitingCancelBtn` DOM reference and click listener |

### File: `index.html`

- `<span id="lobby-waiting-url">` and separate `<button id="lobby-waiting-copy">` replaced with a single `<button>` containing both as child spans
- `<button id="lobby-waiting-cancel">` removed

### File: `css/style.css`

- `.lobby-waiting-copy-btn` restyled as a full-width flex column button with a muted background border
- `.lobby-waiting-url` styled with monospace font, large weight, and letter spacing
- `.lobby-waiting-copy-label` styled as a small uppercase secondary label
- Cancel button styles removed

## Screenshots

![Waiting lobby showing room code button](images/waiting-lobby-share-button.png)

Room code shown as a tappable button with "COPY LINK" subtitle. "Waiting for opponent to join..." appears below.

## Configuration

No configuration. The room code is generated server-side on room creation.

## Integration

- `multiplayer-ui.js` → `showWaiting(roomId, ...)` populates both the display and the stored share URL
- Copy handler uses the Clipboard API (`navigator.clipboard.writeText`)

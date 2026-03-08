[[Home]] · [[Features]] · Safari CSS Fix

# Feature: Safari CSS Fix

**Status:** Implemented | **Module:** `css/style.css` | **Category:** UI & Settings

## Overview

Fixes a cross-browser CSS layout issue where Safari rendered the chess board cut off (white pieces not visible) and displayed multiplayer controls, video chat elements, and other content below the board. The root cause was `position: fixed` on the `<body>` element, which Safari handles differently from Chrome.

## User-Facing Behaviour

- Full 8x8 chess board visible in Safari (previously only top ranks shown)
- No stray UI elements appearing below the board in Safari
- No change to Chrome behaviour — layout remains identical

## Technical Details

### File: `css/style.css`

| Change | Before | After |
|--------|--------|-------|
| `html, body` rule | Combined rule with `position: fixed` | Split into separate `html` and `body` rules |
| `html` | — | `height: 100%; overflow: hidden;` |
| `body` | `position: fixed; width: 100%;` | `height: 100%; height: 100dvh; overflow: hidden; width: 100%;` |

Safari's rendering engine handles `position: fixed` on `<body>` differently from Chrome — it creates a new stacking context that breaks the viewport height calculation chain, causing flex layout collapse and content overflow.

## Screenshots

![Chrome — full board renders correctly](images/safari-css-fix-chrome.png)

Chrome layout after fix (no regression).

![WebKit (Safari) — full board now renders correctly](images/safari-css-fix-webkit.png)

WebKit/Safari layout after fix — board fully visible with no elements below.

## Integration

This fix affects the base layout of the entire application. All features that depend on viewport height calculations (board sizing, settings panel, modals) benefit from the corrected height chain.

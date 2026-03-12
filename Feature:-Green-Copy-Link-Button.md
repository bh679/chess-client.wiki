[[Home]] · [[Features]] · Green Copy Link Button

# Feature: Green Copy Link Button

**Status:** Implemented | **Module:** `css/style.css` | **Category:** Multiplayer / UI

## Overview

The copy link button in the multiplayer waiting room is styled green to make it visually prominent and draw attention to the primary sharing action when waiting for an opponent to join.

## User-Facing Behaviour

- When a room is created and the host is waiting for an opponent, the copy link button displays with a green background and white text
- The room code is shown in large monospace text above a "COPY LINK" label
- Hover state shifts to a slightly lighter green
- Clicking the button copies the join link to clipboard

## Technical Details

### File: `css/style.css`

| Selector | Change |
|---|---|
| `.lobby-waiting-copy-btn` | `background: #2e7d32`, `border: 1px solid #43a047`, `color: #fff` |
| `.lobby-waiting-copy-btn:hover` | `background: #388e3c` |
| `.lobby-waiting-copy-label` | `color: #fff` |

## Screenshots

![Green copy link button in waiting room](images/green-copy-link-waiting.png)

The waiting room with the green copy link button displaying the room code and "COPY LINK" label in white text.

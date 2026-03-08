[[Home]] · [[Features]] · Review Analysis Bug Fix

# Feature: Review Analysis Bug Fix

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Bug Fix

## Overview

Fixed an error dialog ("Unknown message type: review_analysis") that appeared when entering multiplayer shared post-game review. The dialog was caused by the client's error handler showing alerts during review mode when the game was no longer active.

## User-Facing Behaviour

- Error dialog no longer appears when entering shared game review after a multiplayer match
- Analysis sharing between players in shared review works without interruption
- Non-review multiplayer errors (connection failures, join errors) still show alerts as expected

## Technical Details

### File: `js/app.js`

The `mp.onError` handler previously showed `alert()` dialogs for any server error when `mp.isActive()` returned false. After a game ends, `active` is always false, so errors during shared post-game review triggered intrusive dialogs and reset `multiplayerActive = false`.

**Fix:** Added `&& !sharedReviewActive` to the condition so errors during review are logged to console only.

| Before | After |
|--------|-------|
| `if (!mp.isActive())` | `if (!mp.isActive() && !sharedReviewActive)` |

## Related

- [[Feature: Post-Game Shared Review]]
- [[Feature: Board Analysis]]
- PR: [#81](https://github.com/bh679/chess-client/pull/81)

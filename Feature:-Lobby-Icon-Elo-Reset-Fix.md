[[Home]] · [[Features]] · Lobby Icon Elo Reset Fix

# Feature: Lobby Icon Elo Reset Fix

**Status:** Implemented | **Module:** `js/app.js` | **Category:** Game Modes / Player Management

## Overview

After playing an AI game against Stockfish, the fish icon (🐟) and elo rating bar from the AI game persisted on the player bars when entering a multiplayer lobby. Additionally, switching colours in the lobby caused the "You" / opponent name labels to swap incorrectly.

## User-Facing Behaviour

- Entering the multiplayer waiting room or lobby after an AI game shows 🌐 icons and no elo bars on both player bars — never the AI's 🐟 icon or elo rating
- Clicking the colour-swap button in the lobby always keeps "You" on your side — the label does not drift to the opponent's bar

## Technical Details

### File: `js/app.js`

Three handlers were patched:

| Handler | Fix |
|---------|-----|
| `onRoomCreated` | Resets `playerIconWhite/Black` to `🌐` and adds `hidden` to `playerEloWhite/Black` for the creator's waiting state |
| `onLobbyJoined` | Same icon/elo reset, applied when both players are in the lobby |
| `onSettingChanged` | Captures opponent name before `mp.color` is updated; rewrites both `playerNameWhite/Black` and `multiplayer-opponent` CSS classes after the colour change |

### Root causes

- `playerIconWhite/Black` and `playerEloWhite/Black` are set by the AI game initialisation path (`startNewGame`) and were never cleared on multiplayer lobby entry
- `onSettingChanged` updated `mp.color` (and flipped the board) but did not re-derive which name label belongs to which side

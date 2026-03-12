[[Home]] · [[Features]] · Odds Default Time

# Feature: Odds Default Time

**Status:** Implemented | **Module:** `index.html` | **Category:** Time Controls

## Overview

When the "Different time per player" toggle is enabled in the Custom Time Control modal, the default values now pre-fill as 2 minutes (you) and 5 minutes (opponent), reflecting a typical chess odds setup where the stronger player accepts a time disadvantage.

## User-Facing Behaviour

- Opening the Custom time control modal and checking "Different time per player" pre-fills white at 2 minutes and black at 5 minutes
- Black minutes default (5) is unchanged from before
- Values remain fully editable

## Technical Details

### File: `index.html`

| Element | Change |
|---------|--------|
| `#custom-white-minutes` | Default `value` changed from `10` to `2` |
| `#custom-black-minutes` | Unchanged at `5` |

## Configuration

| Setting | Default |
|---------|---------|
| White (you) minutes | 2 |
| Black (opponent) minutes | 5 |
| Increment | 0 |

[[Home]] · [[Roadmap]] · Game Review Filters

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Add filter controls to the Game Browser (Game History modal) so users can narrow down the game list by completion status, winner, player type, and other criteria.

## Workflow
1. User opens the Game History modal
2. A filter bar appears above the game list (below the My Games / Public tabs)
3. User selects one or more filters (e.g. "Completed", "White wins", "Human vs AI")
4. The game list updates in real-time to show only matching games
5. Filters persist while the modal is open but reset when closed
6. Pagination updates to reflect the filtered count

## Filters

### Requested
- **Completion status** — Completed, In Progress, Abandoned
- **Winner** — White wins, Black wins, Draw
- **Human involved** — Human vs Human, Human vs AI, AI vs AI

### Suggested (for approval)
- [ ] **Time control** — filter by time control type (e.g., none, 5+0, 10+0)
- [ ] **Move count range** — short games (<20 moves), medium (20-40), long (40+)
- [ ] **Date range** — today, this week, this month, all time
- [ ] **Player name search** — text search across white/black player names

## Repos Affected
- `bh679/Chess` — client UI filter controls and client-side filtering logic

## Implementation Approach
- Add a filter bar DOM section in `GameBrowser._buildDOM()` using dropdown selects or toggle buttons
- Filtering is done **client-side** — the browser already fetches all games and filters by `MIN_DISPLAY_MOVES`. Add additional filter predicates on the same array before slicing for pagination.
- No API changes needed — all required data (result, white/black isAI, timeControl, moveCount, startTime) is already returned by the `list` and `list-all` endpoints.
- Filter state stored as properties on the `GameBrowser` instance, reset in `open()`

## Dependencies
- None — the Game Browser and API already exist and return all needed data

## Files Likely Affected

### Chess (client)
- `js/browser.js` — add filter bar DOM, filter state, predicate logic in `_loadPage()`
- `css/browser.css` (or inline styles) — styling for filter controls

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-17
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (client-side filtering, no API changes)
- [ ] Filter list — confirm which suggested filters to include
- [ ] Files affected
- [ ] Priority is appropriate

### Notes
_The suggested filters (time control, move count range, date range, player name search) need user approval. Check the boxes for filters you want included._

[[Home]] · [[Roadmap]] · Wiki Feature Audit

**Status:** Idea | **Priority:** Medium
**Roadmap:** [[Roadmap]] | **Parent:** —

Audit both wikis to ensure every implemented feature has a documented wiki page, every README feature bullet maps to a wiki page, and the Features index pages are complete.

## Problem

The READMEs describe features that don't all have corresponding wiki pages. Before linking READMEs to the wiki (see [[Update READMEs with Wiki Links]]), we need to ensure the wiki is complete.

## Workflow

1. Compare README feature bullets to existing wiki feature pages
2. Identify gaps — features described in READMEs but missing wiki pages
3. Create missing feature pages using the Feature Documentation Template
4. Update the Features index pages in both wikis
5. Verify all links resolve

## Repos Affected
- `bh679/Chess` (wiki) — create missing feature pages, update Features.md index
- `bh679/chess-api` (wiki) — verify completeness, update Features.md index if needed

## Current Gaps

### Chess wiki — missing pages
| README feature | Suggested wiki page | Notes |
|---|---|---|
| Animation toggle | [[Feature: Combat Animations]] | Add as a section to existing page |
| Captured pieces display | Feature: Captured Pieces | New page needed |

### Chess wiki — coverage summary
- 19 feature pages exist
- 2 gaps identified
- All other README bullets map to existing pages

### chess-api wiki — coverage summary
- 8 feature pages exist
- No gaps identified — all API endpoints and database features are documented

## Dependencies
- None

## Files Likely Affected

### Chess wiki
- `Feature:-Captured-Pieces.md` — new page
- `Feature:-Combat-Animations.md` — add animation toggle section
- `Features.md` — add Captured Pieces to index

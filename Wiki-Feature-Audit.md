[[Home]] · [[Roadmap]] · Wiki Feature Audit

**Status:** Planned | **Priority:** Medium
**Roadmap:** [[Roadmap]] | **Parent:** —

Audit both wikis to ensure every implemented feature has a documented wiki page, every README feature bullet maps to a wiki page, and the Features index pages are complete. Includes scanning the full codebase and commit history to catch features not mentioned in the READMEs.

## Problem

The READMEs describe features that don't all have corresponding wiki pages. Additionally, some features may exist in the codebase but aren't mentioned in the READMEs at all. Before linking READMEs to the wiki (see [[Update READMEs with Wiki Links]]), we need to ensure the wiki is complete.

## Workflow

1. Compare README feature bullets to existing wiki feature pages
2. Scan the full codebase for implemented features not mentioned in the READMEs
3. Scan git commit history for feature merges that may have been missed
4. Identify all gaps — features without wiki pages
5. Create missing feature pages using the Feature Documentation Template
6. Update the Features index pages in both wikis
7. Verify all links resolve

## Repos Affected
- `bh679/Chess` (wiki) — create missing feature pages, update Features.md index
- `bh679/chess-api` (wiki) — verify completeness, update Features.md index if needed

## Implementation Approach

### Phase 1: README → Wiki comparison
Compare each README bullet point against existing wiki Feature pages. Already completed — see Current Gaps below.

### Phase 2: Codebase scan
Scan the source code for features not captured in the README:
- `bh679/Chess` — review all JS files for major functionality, UI components, and user-facing features not listed in README
- `bh679/chess-api` — review all routes, middleware, and database features not listed in README

### Phase 3: Commit history scan
Review git log for feature commits (`feat:` type) that may not have corresponding wiki pages:
```bash
git log --oneline --grep="feat" main
```

### Phase 4: Create missing pages
Use the Feature Documentation Template for each missing page. Each page should document:
- What the feature does (user-facing behaviour)
- Key files and technical details
- Configuration and integration points

### Phase 5: Update indexes
Ensure both `Features.md` index pages list every feature page with correct links.

## Current Gaps

### Chess wiki — from README comparison
| README feature | Suggested wiki page | Notes |
|---|---|---|
| Animation toggle | [[Feature: Combat Animations]] | Add as a section to existing page |
| Captured pieces display | Feature: Captured Pieces | New page needed |

### Chess wiki — coverage summary
- 19 feature pages exist
- 2 gaps identified from README comparison
- Additional gaps may be found during codebase/commit scan

### chess-api wiki — coverage summary
- 8 feature pages exist
- No gaps identified from README comparison
- Additional gaps may be found during codebase/commit scan

## Dependencies
- None

## Files Likely Affected

### Chess wiki
- `Feature:-Captured-Pieces.md` — new page
- `Feature:-Combat-Animations.md` — add animation toggle section
- `Features.md` — add new features to index
- Additional new `Feature:-*.md` pages as discovered during codebase/commit scan

### chess-api wiki
- `Features.md` — update if new features discovered
- Additional new `Feature:-*.md` pages if gaps found

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** —
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach — README comparison + codebase scan + commit history scan
- [ ] Known gaps are correct
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_The README comparison found only 2 gaps, but the codebase and commit history may reveal features that were never added to the README. This audit ensures the wiki is comprehensive before we link everything together._

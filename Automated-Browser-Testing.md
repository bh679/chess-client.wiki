[[Home]] · [[Roadmap]] · Automated Browser Testing

**Status:** Idea | **Priority:** Low
**Roadmap:** [[Roadmap]] | **Parent:** [[Dev Agent]]

Add Playwright-based automated browser testing to the Chess client CI pipeline so the Dev Agent can verify changes in a headless browser before opening PRs.

## Workflow
1. Dev Agent makes code changes
2. CI runs Playwright tests against `index.html` in a headless Chromium
3. Tests verify: page loads, no console errors, core interactions work
4. Test results included in PR

## Repos Affected
- `bh679/Chess` — add Playwright config, test files, CI step in `claude.yml`

## Dependencies
- [[Dev Agent]] — must be operational first | **Status:** In Development | **Page exists:** Yes

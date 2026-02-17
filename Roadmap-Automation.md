**Status:** Idea | **Priority:** High

Set up CI/CD automation that scans the roadmap, prioritizes the next item, and starts working on it in a new dev branch and dev folder.

## Concept
- A scheduled GitHub Action (or manual trigger) reads the Wiki roadmap
- Identifies the highest-priority unstarted item
- Creates a new branch (e.g. `dev/feature-name`)
- Optionally scaffolds a dev workspace folder
- Opens a PR or issue linking to the roadmap item

## Implementation Approach
- **GitHub Action workflow** that:
  1. Clones the wiki repo
  2. Parses the Home page for roadmap items and priorities
  3. Finds the next "Planned" or highest-priority "Idea" item
  4. Creates a feature branch from `main`
  5. Optionally triggers a Claude Code CLI session to begin implementation
- Could use `claude` CLI as a step in the Action

## Considerations
- Need structured roadmap format (parseable status/priority fields)
- Branch naming convention: `dev/<feature-slug>`
- How much automation vs human-in-the-loop?
- Cost of running Claude CLI in CI

## Files Likely Affected
- `.github/workflows/roadmap-scanner.yml` — new workflow
- Wiki Home page — may need structured format for parsing
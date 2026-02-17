**Status:** Idea | **Priority:** High

_Previously "Roadmap Automation"_

An automated CI/CD system that takes approved features from the roadmap and implements them — creating dev branches, running Claude Code CLI, and opening PRs.

## Workflow
1. **User suggests a feature** (via GitHub Issue or wiki)
2. **Claude creates a plan** (wiki page with design, files affected, implementation steps)
3. **User approves the plan** (marks it as approved/planned)
4. **Feature Builder picks it up** — scans the roadmap for approved items, prioritizes, creates a dev branch, and starts implementation via Claude Code CLI
5. **PR opened for review** — human reviews and merges

## How It Works
- A **GitHub Action** (scheduled or manually triggered) that:
  1. Clones the wiki repo
  2. Parses the Home page for roadmap items with "Planned" status
  3. Picks the highest-priority approved item
  4. Creates a feature branch `dev/<feature-slug>`
  5. Runs `claude` CLI with the wiki plan page as context
  6. Claude implements the feature, commits to the branch
  7. Opens a PR linking back to the wiki page
- Integrates with [[Issue-Triggered Claude CLI]] for issue-based triggers

## Considerations
- **Prioritization logic** — structured status/priority fields in wiki pages
- **Branch naming** — `dev/<feature-slug>` convention
- **Cost management** — token/time limits on Claude CLI runs
- **Human-in-the-loop** — auto-PRs still need human review before merge
- **Scope limits** — some features too large for a single session, may need breakdown

## Files Likely Affected
- `.github/workflows/feature-builder.yml` — new workflow
- Wiki pages — need structured format (Status/Priority fields) for parsing
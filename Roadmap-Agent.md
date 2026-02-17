**Status:** Idea | **Priority:** High

_Full name: Roadmap Management Agent. Previously "AI Roadmap Manager"._

An AI instance and system that manages building and prioritizing the roadmap — orchestrating the full lifecycle from feature suggestion to implementation.

**Setup:** [[Roadmap Agent Setup]]

## Workflow
1. **User suggests a feature** — via GitHub Issue, wiki page, or chat
2. **Agent creates a plan** — designs the implementation, writes a wiki page with status, priority, files affected, and implementation steps
3. **Agent submits for approval** — sets `Approved: No` on the metadata line, adds an `## Approval` section with checkboxes
4. **User approves the plan** — reviews the page, checks the boxes, changes `Approved: No` → `Approved: Yes`
5. **Agent detects approval** — sees `Approved: Yes`, updates Status to `Approved`, prioritizes among other approved items
6. **[[Dev Agent]] picks it up** — builds the feature on `dev/<feature-slug>` branch, deploys to dev site for testing
7. **Dev Agent opens a PR** — `dev/<feature-slug>` → `main`, links to wiki page and dev site URL
8. **User tests and merges** — reviews the dev site, merges the PR into main if satisfied

## Responsibilities
- **Intake** — monitor for new feature suggestions (issues, wiki edits)
- **Planning** — generate implementation plans for new suggestions, including which repos are affected (`bh679/Chess`, `bh679/chess-api`, or both)
- **Repo scoping** — every feature plan must include a `## Repos Affected` section so the Dev Agent knows which repos to branch and deploy
- **Estimation** — for each feature, set Time Estimate (1-2 hours / 3-5 hours / 1 day / 2-3 days / 1 week+), Difficulty (Trivial / Easy / Medium / Hard / Complex), and Dependencies on the GitHub Project board
- **Prioritization** — rank approved items by priority, dependencies, effort, and difficulty
- **Delegation** — hand off prioritized work to the [[Dev Agent]]
- **Approval checking** — check for `Approved: Yes` before delegating any feature for implementation
- **Tracking** — update wiki page statuses as work progresses (Idea → Planned → Approved → In Progress → Done)

## How It Differs from Dev Agent
| | Roadmap Agent | Dev Agent |
|---|---|---|
| **Role** | Strategist — decides *what* to build and *when* | Builder — *implements* the feature |
| **Trigger** | Monitors roadmap continuously | Triggered per-feature by the manager |
| **Output** | Prioritized queue, updated statuses, repo scoping | Code changes, linked PRs across repos |

## Technical Approach
- GitHub Action or long-running service that:
  1. Reads wiki pages for status/priority metadata
  2. Builds a dependency graph from `[[wiki links]]`
  3. Scores items by priority + dependency readiness
  4. Triggers [[Dev Agent]] for the top item
  5. Updates wiki page status fields as work progresses

## Known Issues
- **Approval tracking isn't smooth** — the current wiki-based approval system (editing `Approved: No` → `Approved: Yes` in markdown) is clunky. Consider migrating to GitHub Projects custom fields or GitHub Issue labels for structured approval workflows.

## Dependencies
- [[Dev Agent]] — the execution layer (via Claude Code GitHub Action on issues)
- Structured wiki pages with parseable Status/Priority fields

## Files Likely Affected
- `.github/workflows/roadmap-manager.yml` — new workflow
- Wiki pages — standardized metadata format for parsing

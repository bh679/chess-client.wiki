**Status:** Idea | **Priority:** High

_Previously "AI Roadmap Manager"_

An AI instance and system that manages building and prioritizing the roadmap — orchestrating the full lifecycle from feature suggestion to implementation.

**Setup:** [[Roadmap Management Agent Setup]]

## Workflow
1. **User suggests a feature** — via GitHub Issue, wiki page, or chat
2. **Claude creates a plan** — designs the implementation, writes a wiki page with status, priority, files affected, and implementation steps
3. **User approves the plan** — reviews and marks it as "Planned" / approved
4. **Roadmap Management Agent prioritizes** — evaluates approved items based on dependencies, priority, and complexity
5. **[[Feature Builder Agent]] picks it up** — takes the highest-priority approved item and starts building it in a dev branch via Claude Code CLI
6. **PR opened for review** — human reviews, provides feedback, merges

## Responsibilities
- **Intake** — monitor for new feature suggestions (issues, wiki edits)
- **Planning** — generate implementation plans for new suggestions
- **Prioritization** — rank approved items by priority, dependencies, and effort
- **Delegation** — hand off prioritized work to [[Feature Builder Agent]] and [[Issue-Triggered Claude CLI]]
- **Tracking** — update wiki page statuses as work progresses (Idea → Planned → In Progress → Done)

## How It Differs from Feature Builder Agent
| | Roadmap Management Agent | Feature Builder Agent |
|---|---|---|
| **Role** | Strategist — decides *what* to build and *when* | Builder — *implements* the feature |
| **Trigger** | Monitors roadmap continuously | Triggered per-feature by the manager |
| **Output** | Prioritized queue, updated statuses | Code changes, PRs |

## Technical Approach
- GitHub Action or long-running service that:
  1. Reads wiki pages for status/priority metadata
  2. Builds a dependency graph from `[[wiki links]]`
  3. Scores items by priority + dependency readiness
  4. Triggers [[Feature Builder Agent]] for the top item
  5. Updates wiki page status fields as work progresses

## Dependencies
- [[Feature Builder Agent]] — the execution layer
- [[Issue-Triggered Claude CLI]] — alternative trigger path
- Structured wiki pages with parseable Status/Priority fields

## Files Likely Affected
- `.github/workflows/roadmap-manager.yml` — new workflow
- Wiki pages — standardized metadata format for parsing
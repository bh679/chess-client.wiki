**Status:** Idea | **Priority:** High

_Full name: Roadmap Management Agent. Previously "AI Roadmap Manager"._

An AI instance and system that manages building and prioritizing the roadmap — orchestrating the full lifecycle from feature suggestion to implementation.

**Setup:** [[Roadmap Agent Setup]]

## Workflow
1. **User suggests a feature** — directly to the Roadmap Agent in conversation
2. **Agent creates a plan** — designs the implementation, writes a wiki page with status, priority, files affected, and implementation steps
3. **Agent submits for approval** — sets `Approved: No` on the metadata line, adds an `## Approval` section with checkboxes
4. **User approves the plan** — reviews the page, checks the boxes, changes `Approved: No` → `Approved: Yes`
5. **Agent detects approval** — sees `Approved: Yes`, updates Status to `Approved`, prioritizes among other approved items
6. **[[Dev Agent]] picks it up** — builds the feature on `dev/<feature-slug>` branch, deploys to dev site for testing
7. **Dev Agent opens a PR** — `dev/<feature-slug>` → `main`, links to wiki page and dev site URL
8. **User tests and merges** — reviews the dev site, merges the PR into main if satisfied

## Responsibilities
- **Intake** — process features suggested directly by the user in conversation (see [[Roadmap Agent v2]] for future automated monitoring)
- **Planning** — generate implementation plans for new suggestions, including which repos are affected (`bh679/Chess`, `bh679/chess-api`, or both)
- **Repo scoping** — every feature plan must include a `## Repos Affected` section so the Dev Agent knows which repos to branch and deploy
- **Estimation** — for each feature, set Time Estimate, Difficulty, and Dependencies on the GitHub Project board. The **Score** field is auto-calculated by a GitHub Action (see [[Roadmap Agent Setup#Scoring]])
- **Prioritization** — rank approved items by **Score** (highest first), with dependencies as a secondary filter
- **Delegation** — hand off prioritized work to the [[Dev Agent]]
- **Approval checking** — check for `Approved: Yes` before delegating any feature for implementation
- **Tracking** — update wiki page statuses as work progresses (Idea → Planned → Approved → In Progress → Done)

## How It Differs from Dev Agent
| | Roadmap Agent | Dev Agent |
|---|---|---|
| **Role** | Strategist — decides *what* to build and *when* | Builder — *implements* the feature |
| **Trigger** | User-driven — responds to feature suggestions in conversation | Triggered per-feature by the manager |
| **Output** | Prioritized queue, updated statuses, repo scoping | Code changes, linked PRs across repos |

## Technical Approach
- Interactive Claude Code session where the user:
  1. Suggests features directly in conversation
  2. Agent creates wiki pages, updates the project board
  3. Agent builds dependency graphs from `[[wiki links]]`
  4. Agent scores items by priority + dependency readiness
  5. Agent triggers [[Dev Agent]] for the top approved item
  6. Agent updates wiki page status fields as work progresses

> **Future:** See [[Roadmap Agent v2]] for a planned automated version that monitors GitHub Issues and wiki edits without needing direct user prompts.

## Known Issues
- **Approval tracking isn't smooth** — the current wiki-based approval system (editing `Approved: No` → `Approved: Yes` in markdown) is clunky. Consider migrating to GitHub Projects custom fields or GitHub Issue labels for structured approval workflows.

## Dependencies
- [[Dev Agent]] — the execution layer (via Claude Code GitHub Action on issues)
- Structured wiki pages with parseable Status/Priority fields

## Files Likely Affected
- Wiki pages — standardized metadata format for parsing
- `CLAUDE.md` — agent instructions for Claude Code sessions

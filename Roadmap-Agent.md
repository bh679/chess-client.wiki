**Status:** Idea | **Priority:** High

_Full name: Roadmap Management Agent. Previously "AI Roadmap Manager"._

An AI instance and system that manages building and prioritizing the roadmap — orchestrating the full lifecycle from feature suggestion to implementation.

**Setup:** [[Roadmap Agent Setup]]

## Workflow
1. **User suggests a feature** — directly to the Roadmap Agent in conversation
2. **Roadmap Agent creates a project item** — adds a draft item to the GitHub Project board, creates a wiki page, and writes an implementation plan with status, priority, files affected, and implementation steps
3. **Roadmap Agent submits for approval** — sets `Approved: No` on the metadata line, adds an `## Approval` section with checkboxes
4. **User reviews the plan** — may approve, ask clarifying questions, or request changes. The Roadmap Agent iterates on the plan until the user is satisfied.
5. **User approves the plan** — checks the boxes, changes `Approved: No` → `Approved: Yes`
6. **Roadmap Agent detects approval** — sees `Approved: Yes`, updates Status to `Approved`, converts the draft to a GitHub Issue and assigns it to the [[Dev Agent]]
7. **[[Dev Agent]] picks it up** — builds the feature on `dev/<feature-slug>` branch
8. **Dev Agent deploys to dev site** — deploys for testing, Roadmap Agent reassigns user for review
9. **User tests and approves** — approves the PR or signals completion
10. **Dev Agent merges the PR** — merges `dev/<feature-slug>` → `main`
11. **Roadmap Agent marks feature as Done** — updates Status to `Done` in both the wiki and the project board

## Responsibilities

### Intake
Process features suggested directly by the user in conversation. When the user describes a feature:
1. Create a wiki page using the standard template
2. Add it to the [[Roadmap]]
3. Add a draft item to the GitHub Project board with Status set to `Idea`
4. Perform an initial **estimation** (Time Estimate, Complexity, Dependencies — see Estimation below)

> See [[Roadmap Agent v2]] for a future automated version that monitors GitHub Issues and wiki edits.

### Planning
Generate implementation plans for each feature. The plan is written directly into the feature's wiki page and includes:
- A clear description of what the feature does
- Workflow steps
- **Repos Affected** — which repos need changes (`bh679/Chess`, `bh679/chess-api`, or both)
- Implementation approach with specific steps
- Files likely affected (organized by repo if multi-repo)
- Dependencies with their current statuses

When the plan is complete, the agent:
1. Sets the wiki page status to `Planned` and adds an `## Approval` section
2. Refines the **estimation** (Time Estimate, Complexity, Dependencies) based on the detailed plan
3. Assigns the user to the project item so they know it needs approval (see Assignee Workflow below)
4. The plan then **waits for user approval** — the agent must not proceed until the user sets `Approved: Yes`

### Estimation
For each feature on the project board, set:
- **Time Estimate** — 1-2 hours / 3-5 hours / 1 day / 2-3 days / 1 week+
- **Complexity** — Trivial / Easy / Medium / Hard / Complex
- **Dependencies** — which other features must be done first

The **Score** field is auto-calculated by a GitHub Action: `Score = (Priority × 2) + Time + Complexity + Status Bonus + Dependency Bonus`. Items with Status "Done" get Score = 0. See [[Scoring]] for the full formula.

### Prioritization
Rank items by **Score** (highest first). Dependencies are factored into the Score via the dependency bonus, but still check that an item's dependencies are actually done before building it. Keep the [[Roadmap]] page ordered with highest-score items first in each section.

### Approval Checking
Before any feature can be built, verify that `Approved: Yes` is set on the wiki page's first line. Only the **user** can set this — the agent must never approve plans. When the agent detects approval:
1. Update Status to `Approved` in both the wiki and the project board
2. Remove the user as assignee (see Assignee Workflow below)

### Delegation
Hand off approved features to the [[Dev Agent]] for implementation:
1. Convert the draft project item to a **GitHub Issue** (so it can trigger the Dev Agent)
2. Set the issue's project fields (Status: Approved, Priority, Categories, etc.)
3. Remove the old draft item to avoid duplicates
4. The Dev Agent (powered by `claude-code-action`) picks up the issue automatically

The highest-score approved item with all dependencies met should be delegated first.

#### Assignee Workflow
Project items are assigned to the user **only** when action is needed from them:
- **Assign the user** when a plan is complete and Status moves to `Planned` — this signals that the feature is awaiting their approval
- **Remove the user as assignee** once they have approved the plan (`Approved: Yes`) — approval is complete and the item moves to implementation

The agent must never leave the user assigned after approval is granted. This keeps the user's assignment list clean and actionable.

### Tracking
Update wiki page statuses as work progresses through the lifecycle:
- **Idea** → **Planned** → **Approved** → **In Progress** → **Done**

After updating any wiki page, commit and push. Also update the corresponding GitHub Project item to keep both systems in sync.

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

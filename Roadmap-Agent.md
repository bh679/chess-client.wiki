[[Home]] · [[Agents]] · Roadmap Agent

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
- Implementation approach with specific numbered steps (included in the project draft item's description alongside the plan summary)
- Files likely affected (organized by repo if multi-repo)
- Dependencies with their current statuses

When the plan is complete, the Roadmap Agent:
1. Updates the wiki page status to `Planned` and adds an `## Approval` section
2. Updates the project draft item's description with a summary of the plan and numbered implementation steps
3. Refines the **estimation** (Time Estimate, Complexity, Dependencies) based on the detailed plan
4. Updates the project board item's Status to `Planned` and sets `Approved: No`
5. Assigns the user to the project item so they know it needs approval (see Assignee Workflow below)
6. Triggers score recalculation
7. **Waits for user approval** — the Roadmap Agent must not proceed until the user sets `Approved: Yes`

#### Sub-Task Design Rules
Sub-tasks are listed in the parent draft's description and later converted to sub-issues. See [[CLAUDE]] for the full rules. Key principles:
- Each sub-task targets exactly **one repo** (`bh679/Chess` or `bh679/chess-api`)
- **Backend first** — server changes before client changes for cross-repo features
- Each sub-task includes **acceptance criteria** and **testing requirements**
- Sub-tasks are ordered by dependency and linked to their parent via `addSubIssue`
- Each sub-task is scoped to a single PR — small enough to review, large enough to be independently useful

### Estimation
For each feature on the project board, set:
- **Time Estimate** — 1-2 hours / 3-5 hours / 1 day / 2-3 days / 1 week+
- **Complexity** — Trivial / Easy / Medium / Hard / Complex
- **Dependencies** — which other features must be done first

The **Score** field is auto-calculated by a GitHub Action: `Score = (Priority × 2) + Time + Complexity + Status Bonus + Dependency Bonus`. Items with Status "Done" get Score = 0. See [[Scoring]] for the full formula.

### Prioritization
Rank items by **Score** (highest first). Dependencies are factored into the Score via the dependency bonus, but still check that an item's dependencies are actually done before building it. Keep the [[Roadmap]] page ordered with highest-score items first in each section.

### Approval Checking
Before any feature can be built, verify that the `Approved` field is set to `Yes` on the project board. Only the **user** can set this — the Roadmap Agent must never approve plans. When the Roadmap Agent detects approval:
1. Update Status to `Approved` in both the project board and the wiki page
2. Remove the user as assignee (see Assignee Workflow below)
3. Trigger score recalculation

If the user sets `Approved` back to `No`:
1. Revert Status to `Planned` in both the project board and the wiki page
2. If a GitHub Issue was created, unassign `claude[bot]` and add an `on-hold` label to pause Dev Agent work
3. Reassign the user to the project item for re-review

### Delegation
Hand off approved features to the [[Dev Agent]] for implementation:
1. Convert the draft item to a GitHub Issue using the GraphQL `convertProjectV2DraftIssueItemToIssue` mutation
2. Assign `claude[bot]` to the issue to trigger the Dev Agent

If the issue has sub-issues, assign `claude[bot]` to only one sub-issue at a time. Work through them sequentially — use the defined order if one exists, otherwise determine a reasonable order based on dependencies and complexity.

The highest-score approved item with all dependencies met should be delegated first.

#### Assignee Workflow
Project items are assigned to the user **only** when action is needed from them:
- **Assign the user** when a plan is complete and Status moves to `Planned` — this signals that the feature is awaiting their approval
- **Remove the user as assignee** once they have approved the plan (`Approved: Yes`) — approval is complete and the item moves to implementation
- **Reassign the user** when the Dev Agent has deployed to the dev site and the feature is ready for testing/review
- **Remove the user as assignee** after they approve the PR and the feature is merged

The Roadmap Agent must never leave the user assigned when no action is needed from them.

### Tracking
Update project board statuses as work progresses through the lifecycle:
- **Idea** → **Planned** → **Approved** → **In Development** → **Testing** → **Merge Approved** → **Done**

The project board is the primary tracking system. Update wiki pages when features reach stable milestones (Planned, Done).

When a feature reaches **Done**:
1. Close the GitHub Issue (verify it was auto-closed by the PR merge; if not, close manually)
2. Set project board Status to `Done`
3. Update wiki page status to `Done`
4. Trigger score recalculation

After updating any wiki page, commit and push.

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

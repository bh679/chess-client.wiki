[[Home]] · [[Agents]] · Roadmap Agent v2

**Status:** Idea | **Priority:** Low

_Future version of the [[Roadmap Agent]] that runs autonomously — monitoring GitHub Issues and wiki edits without needing direct user prompts._

The current Roadmap Agent (v1) is interactive: the user suggests features directly in conversation with Claude Code. This page plans a v2 that automates the intake step and enables issue-based collaboration.

## Key Design Decisions

### 1. All Planned Items Are Open Issues

Instead of keeping features as draft project items, **every feature with a plan becomes a GitHub Issue immediately**. This means:

- The user can **comment directly on any feature** to give feedback, ask questions, or request changes
- Each feature has a **discussion thread** rather than requiring wiki markdown edits
- The issue body contains the plan summary and links to the wiki page for full detail
- Labels and project board fields track status, not wiki metadata

**Current flow (v1):**
```
Draft item on project board → user edits wiki to approve → agent checks wiki
```

**Proposed flow (v2):**
```
GitHub Issue created with plan → user comments to give feedback → agent processes feedback
```

### 2. @roadmap-agent Triggers Feedback Processing

Mentioning the Roadmap Agent (e.g. `@claude` or a custom trigger) in an issue comment triggers it to:

- **Process feedback** — read the user's comment and revise the plan accordingly
- **Answer questions** — respond to clarifying questions about the plan
- **Detect approval** — when the user comments "Approved" (or sets the project board field), the agent proceeds with delegation
- **Update the wiki** — sync any changes back to the wiki page

This makes the Roadmap Agent behave like a **conversational collaborator on each issue**, not just a batch processor.

## What Changes in v2

| Capability | v1 (current) | v2 (planned) |
|---|---|---|
| **Intake** | User suggests features in conversation | Agent monitors GitHub Issues + wiki edits automatically |
| **Trigger** | User starts a Claude Code session | GitHub Action runs on issue events or `@claude` mention |
| **Planning** | Same | Same, but plan posted as issue body + wiki page |
| **Feedback** | User talks to agent in Claude Code session | User comments on the issue, `@roadmap-agent` processes it |
| **Approval** | User edits wiki or project board field | User comments "Approved" on the issue or sets project board field |
| **Delegation** | Same | Same |

## Workflow

```
User opens GitHub Issue (labeled feature-request)
        ↓
  GitHub Action triggers Roadmap Agent
        ↓
  Agent creates wiki page, adds to project board, writes plan
        ↓
  Agent comments on issue: "Plan ready for review" + plan summary
        ↓
  User comments on issue with feedback
        ↓
  User mentions @claude → Agent processes feedback, updates plan
        ↓
  User approves (comment or project board field)
        ↓
  Agent detects approval, converts to implementation issue for Dev Agent
```

### Continuous Monitoring

A scheduled run (e.g. daily or weekly) that:
- Scans all open issues for unprocessed comments mentioning the agent
- Checks for newly approved features on the project board
- Re-prioritizes the roadmap based on current dependency states
- Reports a summary of changes to the user (via issue comment or wiki page)

## Technical Approach

### GitHub Action Workflow

```yaml
name: Roadmap Agent v2
on:
  issues:
    types: [opened, labeled]
  issue_comment:
    types: [created]
  schedule:
    - cron: '0 9 * * 1'  # Weekly on Monday at 9am UTC
  workflow_dispatch:       # Manual trigger

jobs:
  roadmap:
    if: |
      github.event_name == 'schedule' ||
      github.event_name == 'workflow_dispatch' ||
      (github.event_name == 'issues' && contains(github.event.issue.labels.*.name, 'feature-request')) ||
      (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude'))
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Clone wiki
        run: git clone https://github.com/bh679/Chess.wiki.git Wiki
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          claude_args: "--max-turns 20"
          prompt: |
            You are the Roadmap Agent. Read the triggering event context.
            If a new feature-request issue: create wiki page, write plan, comment summary.
            If a comment mentioning @claude: process the feedback, update plan, respond.
            If scheduled: scan for unprocessed items, check approvals, update roadmap.
```

### Challenges to Solve

- **Wiki write access from Actions** — GitHub Actions can't push to wiki repos by default. Need a deploy key or PAT with wiki scope.
- **Rate limiting** — if many issues come in at once, the agent needs to batch them rather than running per-issue.
- **Conflict resolution** — if the user and the agent both edit a wiki page at the same time, git conflicts could arise. Need a pull-before-push strategy with retry.
- **Cost control** — each run uses API credits. Scheduled runs should check if there's actually work to do before invoking Claude.
- **Comment vs project board approval** — need a clear canonical approval signal. Recommendation: project board `Approved: Yes` field is the source of truth; comment-based approval is a convenience that sets the field.

## Dependencies
- [[Roadmap Agent]] — the current v1 must be stable and proven first
- [[Dev Agent]] — the execution layer must be working end-to-end
- GitHub Actions wiki push access (deploy key or PAT)
- `ANTHROPIC_API_KEY` secret configured

## Open Questions
- Should v2 fully replace v1, or should both modes coexist (interactive + automated)?
- What label(s) should trigger auto-triage? `feature-request`? `roadmap`?
- Should the agent auto-plan features or just triage them (create wiki page as Idea, leave planning to the user)?
- How often should the scheduled scan run? Daily? Weekly?
- Should `@claude` be the trigger or a dedicated `@roadmap-agent` bot account?

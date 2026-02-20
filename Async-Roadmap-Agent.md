> **OBSOLETE:** This page describes the Async Roadmap Agent concept, which has been superseded by the **Product Engineer** workflow. See [[Workflow-Redesign]] for the new design.

[[Home]] · [[Roadmap]] · Async Roadmap Agent

**Status:** Obsolete | **Priority:** Low
**Roadmap:** [[Roadmap]] | **Parent:** [[Roadmap Agent]]

Async version of the [[Roadmap Agent]] that works through GitHub Issues and Actions instead of requiring a live Claude Code session. The user collaborates via issue comments and @mentions rather than direct conversation.

## Key Design Decisions

### 1. All Planned Items Are Open Issues

Instead of keeping features as draft project items, **every feature with a plan becomes a GitHub Issue immediately**. This means:

- The user can **comment directly on any feature** to give feedback, ask questions, or request changes
- Each feature has a **discussion thread** rather than requiring wiki markdown edits
- The issue body contains the plan summary and links to the wiki page for full detail
- Labels and project board fields track status, not wiki metadata

**Current flow (sync):**
```
Draft item on project board → user edits wiki to approve → agent checks wiki
```

**Proposed flow (async):**
```
GitHub Issue created with plan → user comments to give feedback → agent processes feedback
```

#### Impact of Issues During Planning

Converting items to issues earlier (during planning, not just after approval) has trade-offs:

**Benefits:**
- Comment threads for direct discussion on each feature
- GitHub notifications keep the user informed
- @mention triggers enable async feedback processing
- Issues show up in repo activity, making the project visible
- Cross-linking with other issues/PRs via `#number`

**Risks and mitigations:**
- **Issue count inflation** — 25+ open issues could look noisy. _Mitigation: use labels (`status:idea`, `status:planned`, `status:approved`) to filter views_
- **Dev Agent confusion** — Dev Agent triggers on `claude[bot]` assignment. _Mitigation: add `type:feature-plan` label; Dev Agent only picks up `type:implementation` issues. The existing assignment trigger already prevents accidental pickup_
- **Premature commitment signal** — open issues imply "we intend to build this". _Mitigation: clear status labels distinguish ideas from approved work_
- **No take-backs** — issues leave a permanent trail even when closed. _This is arguably a feature: audit trail_
- **Status sync** — project board and issue labels could drift. _Mitigation: the agent updates both atomically; project board remains source of truth_

### 2. @mention Triggers Feedback Processing

Mentioning the Roadmap Agent (e.g. `@claude` or a custom trigger) in an issue comment triggers it to:

- **Process feedback** — read the user's comment and revise the plan accordingly
- **Answer questions** — respond to clarifying questions about the plan
- **Detect approval** — when the user comments "Approved" (or sets the project board field), the agent proceeds with delegation
- **Update the wiki** — sync any changes back to the wiki page

This makes the Roadmap Agent behave like a **conversational collaborator on each issue**, not just a batch processor.

## What Changes (Sync → Async)

| Capability | Sync (current) | Async (proposed) |
|---|---|---|
| **Intake** | User suggests features in conversation | Agent monitors GitHub Issues + wiki edits automatically |
| **Trigger** | User starts a Claude Code session | GitHub Action runs on issue events or `@claude` mention |
| **Planning** | Same | Same, but plan posted as issue body + wiki page |
| **Feedback** | User talks to agent in Claude Code session | User comments on the issue, agent processes it |
| **Approval** | User edits wiki or project board field | User comments "Approved" on the issue or sets project board field |
| **Delegation** | Same | Same |

## Workflow

```
User opens GitHub Issue (labeled feature-request)
        ↓
  GitHub Action triggers Async Roadmap Agent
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
  Agent detects approval, delegates to Dev Agent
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
name: Async Roadmap Agent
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

### Label Scheme

| Label | Purpose |
|---|---|
| `feature-request` | Triggers agent intake on new issues |
| `status:idea` | Feature suggested, not yet planned |
| `status:planned` | Plan written, awaiting approval |
| `status:approved` | User approved, ready for implementation |
| `type:feature-plan` | Roadmap Agent manages this issue (planning/feedback) |
| `type:implementation` | Dev Agent picks this up (code changes) |

### Challenges to Solve

- **Wiki write access from Actions** — GitHub Actions can't push to wiki repos by default. Need a deploy key or PAT with wiki scope.
- **Rate limiting** — if many issues come in at once, the agent needs to batch them rather than running per-issue.
- **Conflict resolution** — if the user and the agent both edit a wiki page at the same time, git conflicts could arise. Need a pull-before-push strategy with retry.
- **Cost control** — each run uses API credits. Scheduled runs should check if there's actually work to do before invoking Claude.
- **Comment vs project board approval** — need a clear canonical approval signal. Recommendation: project board `Approved: Yes` field is the source of truth; comment-based approval is a convenience that sets the field.

## Dependencies
- [[Roadmap Agent]] — the current sync version must be stable and proven first
- [[Dev Agent]] — the execution layer must be working end-to-end
- GitHub Actions wiki push access (deploy key or PAT)
- `ANTHROPIC_API_KEY` secret configured

## Open Questions
- Should the async version fully replace the sync version, or should both modes coexist?
- What label(s) should trigger auto-triage? `feature-request`? `roadmap`?
- Should the agent auto-plan features or just triage them (create wiki page as Idea, leave planning to the user)?
- How often should the scheduled scan run? Daily? Weekly?
- Should `@claude` be the trigger or a dedicated `@roadmap-agent` bot account?

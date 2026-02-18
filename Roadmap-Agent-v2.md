[[Home]] · [[Agents]] · Roadmap Agent v2

**Status:** Idea | **Priority:** Low

_Future version of the [[Roadmap Agent]] that runs autonomously — monitoring GitHub Issues and wiki edits without needing direct user prompts._

The current Roadmap Agent (v1) is interactive: the user suggests features directly in conversation with Claude Code. This page plans a v2 that automates the intake step.

## What Changes in v2

| Capability | v1 (current) | v2 (planned) |
|---|---|---|
| **Intake** | User suggests features in conversation | Agent monitors GitHub Issues + wiki edits automatically |
| **Trigger** | User starts a Claude Code session | GitHub Action runs on schedule or on issue/wiki events |
| **Planning** | Same | Same |
| **Approval** | Same | Same |
| **Delegation** | Same | Same |

## How It Would Work

### Automated Intake via GitHub Action

A scheduled or event-triggered GitHub Action that:

1. **Monitors new GitHub Issues** — when an issue is labeled `feature-request` (or similar), the agent picks it up
2. **Monitors wiki edits** — detects new wiki pages or pages with `Status: Idea` that don't yet have a plan
3. **Auto-triages** — creates wiki pages for new issues, sets initial Status/Priority, adds to the project board
4. **Notifies the user** — comments on the issue or creates a summary PR listing what was triaged

### Workflow

```
New GitHub Issue (labeled feature-request)
        |
        v
GitHub Action triggers Roadmap Agent v2
        |
        v
Agent creates wiki page, adds to project board
        |
        v
Agent writes implementation plan (Status: Planned)
        |
        v
Agent comments on issue: "Plan ready for review: <wiki link>"
        |
        v
User reviews and approves (Approved: Yes)
        |
        v
Agent converts to implementation issue, Dev Agent picks it up
```

### Continuous Monitoring

A scheduled run (e.g. daily or weekly) that:
- Scans all wiki pages for status changes
- Checks for newly approved features
- Re-prioritizes the roadmap based on current dependency states
- Reports a summary of changes to the user (via issue comment or wiki page)

## Technical Approach

### GitHub Action Workflow

```yaml
name: Roadmap Agent v2
on:
  issues:
    types: [opened, labeled]
  schedule:
    - cron: '0 9 * * 1'  # Weekly on Monday at 9am UTC
  workflow_dispatch:       # Manual trigger

jobs:
  triage:
    if: |
      github.event_name == 'schedule' ||
      github.event_name == 'workflow_dispatch' ||
      (github.event_name == 'issues' && contains(github.event.issue.labels.*.name, 'feature-request'))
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
            You are the Roadmap Agent. Check for new feature requests
            and untriaged wiki pages. For each one, create a wiki page
            (if missing), write an implementation plan, and update the
            project board. Summarize what you did.
```

### Challenges to Solve

- **Wiki write access from Actions** — GitHub Actions can't push to wiki repos by default. Need a deploy key or PAT with wiki scope.
- **Rate limiting** — if many issues come in at once, the agent needs to batch them rather than running per-issue.
- **Conflict resolution** — if the user and the agent both edit a wiki page at the same time, git conflicts could arise. Need a pull-before-push strategy with retry.
- **Cost control** — each run uses API credits. Scheduled runs should check if there's actually work to do before invoking Claude.
- **Notification design** — how to surface triage results to the user without being noisy. Options: weekly digest issue, wiki changelog page, or PR-based review.

## Dependencies
- [[Roadmap Agent]] — the current v1 must be stable and proven first
- [[Dev Agent]] — the execution layer must be working end-to-end
- GitHub Actions wiki push access (deploy key or PAT)

## Open Questions
- Should v2 fully replace v1, or should both modes coexist (interactive + automated)?
- What label(s) should trigger auto-triage? `feature-request`? `roadmap`?
- Should the agent auto-plan features or just triage them (create wiki page as Idea, leave planning to the user)?
- How often should the scheduled scan run? Daily? Weekly?

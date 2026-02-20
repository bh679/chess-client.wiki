> **OBSOLETE:** This page describes the old Dev Agent (claude-code-action), which has been merged into the **Product Engineer** workflow. See [[Workflow-Redesign]] for the new design.

[[Home]] · [[Agents]] · Dev Agent

**Status:** Obsolete | **Priority:** High

_Full name: Dev Agent. Previously "Feature Agent", "Feature Builder Agent", "Roadmap Automation"._

A Claude Code agent that implements features for the Chess project. It is powered by [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) (`anthropics/claude-code-action@v1`) and is triggered by **GitHub Issues** — it does not need direct access to the wiki or the GitHub Projects board.

**Setup Guide:** [[Dev Agent Setup]]

## How It Works

1. The [[Roadmap Agent]] approves a feature and converts it to a **GitHub Issue** (see Step 6 of [[Roadmap Agent Setup]])
2. The issue contains the feature description and a link to the wiki plan page
3. The Claude Code GitHub Action triggers automatically when:
   - An issue is assigned to `claude[bot]`
   - An issue or PR comment contains `@claude`
   - A new issue body contains `@claude`
4. Claude reads the issue, creates a branch, implements the feature, and opens a **Pull Request**
5. The user reviews, tests, and merges the PR

## What It Can Do

- Read the issue description and linked wiki page for context
- Create a dev branch (`dev/<feature-slug>`)
- Write code, run tests, commit changes
- Open a PR from `dev/<feature-slug>` → `main`
- Respond to PR review comments with code changes

## What It Cannot Do

- Deploy to the dev site on `brennan.games` (runs on GitHub-hosted runners, not the server)
- Update the wiki or GitHub Projects board (the Roadmap Agent handles that)
- Merge its own PRs (only the user merges after testing)

## Repositories

The agent works across these repos as needed per feature:

| Repo | Purpose |
|---|---|
| [`bh679/Chess`](https://github.com/bh679/Chess) | Client — static HTML/CSS/JS |
| [`bh679/chess-api`](https://github.com/bh679/chess-api) | Server — Express + SQLite REST API |

Each feature's GitHub Issue should specify which repo(s) need changes. The Roadmap Agent includes this from the wiki plan's `## Repos Affected` section.

## Workflow

```
Roadmap Agent creates GitHub Issue for approved feature
        ↓
  Issue assigned to claude[bot] or @claude mentioned
        ↓
  Claude Code GitHub Action triggers
        ↓
  Dev Agent reads issue, creates branch, implements feature
        ↓
  Dev Agent opens PR linking to the issue
        ↓
  User reviews PR, tests, and merges
        ↓
  Roadmap Agent updates wiki + project board to Done
```

## How It Differs from Roadmap Agent

| | Dev Agent | Roadmap Agent |
|---|---|---|
| **Role** | Builder — *implements* the feature | Strategist — decides *what* to build and *when* |
| **Trigger** | GitHub Issue events (via `claude-code-action`) | Manual or scheduled scan of wiki + project board |
| **Input** | GitHub Issues | Wiki pages, GitHub Projects board |
| **Output** | Code changes, PRs | Prioritized queue, updated statuses, GitHub Issues |
| **Scope** | One feature at a time, per repo | All features across the roadmap |

## Known Issues
- **Cross-repo features** — `claude-code-action` runs per-repo. For features spanning both client and server, separate issues may be needed in each repo, or the issue can instruct Claude to focus on one repo at a time.
- **No dev site deployment** — the GitHub Action runs on GitHub runners, not on `brennan.games`. Dev site deployment must be done manually or via a separate deploy action after PR merge.

## Dependencies
- [[Roadmap Agent]] — creates issues for approved features
- Claude Code GitHub Action (`anthropics/claude-code-action@v1`) installed on each repo
- [Claude GitHub App](https://github.com/apps/claude) installed
- `ANTHROPIC_API_KEY` repo secret configured
- `CLAUDE.md` in each repo with agent instructions (see [[Dev Agent Setup]])

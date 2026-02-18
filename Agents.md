[[Home]] · Agents

# Agents

AI agents that manage and build the Chess project. Each agent has a dedicated page describing its role and a setup/instructions page for configuring Claude Code.

## Agents

| Agent | Role | Instructions |
|---|---|---|
| [[Roadmap Agent]] | Strategist — manages the roadmap, triages features, creates plans, tracks statuses | [[Roadmap Agent Setup]] |
| [[Dev Agent]] | Builder — implements approved features via Claude Code GitHub Action, triggered by issues, opens PRs | [[Dev Agent Setup]] |

## How They Work Together

```
User suggests feature
        ↓
  Roadmap Agent creates a plan (wiki page + project board item)
        ↓
  User approves the plan (Approved: Yes)
        ↓
  Roadmap Agent updates wiki status to Approved, converts to GitHub Issue
        ↓
  Dev Agent (claude-code-action) picks it up, implements it, opens PR
        ↓
  User reviews PR, tests, and merges
        ↓
  Roadmap Agent documents feature in Features wiki, marks Done
```

## Repos

All agents can work across both project repos:

| Repo | Purpose |
|---|---|
| [`bh679/Chess`](https://github.com/bh679/Chess) | Client — static HTML/CSS/JS |
| [`bh679/chess-api`](https://github.com/bh679/chess-api) | Server — Express + SQLite REST API |

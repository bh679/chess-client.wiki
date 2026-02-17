# Agents

AI agents that manage and build the Chess project. Each agent has a dedicated page describing its role and a setup/instructions page for configuring Claude Code.

## Agents

| Agent | Role | Instructions |
|---|---|---|
| [[Roadmap Agent]] | Strategist — manages the roadmap, triages features, creates plans, tracks statuses | [[Roadmap Agent Setup]] |
| [[Feature Agent]] | Builder — implements approved features, deploys to dev sites, opens PRs | [[Feature Agent Setup]] |
| [[Issue-Triggered Claude CLI]] | Responder — GitHub Action triggers Claude on new issues to auto-implement | [[Issue-Triggered Claude CLI]] _(instructions on main page)_ |

## Shared Rules

- [[Dev Agent Prompts]] — standard rules all agents follow: versioning (V.MM.PPPP), commit message conventions, README updates on feature merges

## How They Work Together

```
User suggests feature
        ↓
  Roadmap Agent creates a plan (wiki page)
        ↓
  User approves the plan (Approved: Yes)
        ↓
  Feature Agent picks it up, builds it, deploys to dev site
        ↓
  Feature Agent opens PR(s), user tests and merges
```

## Repos

All agents can work across both project repos:

| Repo | Purpose |
|---|---|
| [`bh679/Chess`](https://github.com/bh679/Chess) | Client — static HTML/CSS/JS |
| [`bh679/chess-api`](https://github.com/bh679/chess-api) | Server — Express + SQLite REST API |
